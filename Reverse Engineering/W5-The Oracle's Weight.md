---
event: POCTF 2026
category: Reverse Engineering
wave: 5
points: 140
status: solved
date: 2026-11-14
tags:
  - ctf/poctf
  - rev/onnx
  - rev/neural-network
  - technique/gradient-ascent
  - technique/model-inversion
---

# 🔮 The Oracle's Weight

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 5 · 140 pts (Prestige)
> A trained neural network in ONNX takes 8 floats in [0,1] and outputs a scalar. It scores near 1 only for your team's 8-byte key (each byte / 255). Find an input that scores above 0.75 and submit it as 16 hex characters.

*Challenge page*

![Challenge page|700](W5-the%20oracle's%20weight_1.png)

<br>

> [!quote] Given
> `oracle.onnx`. The page says reading the weights directly, random guessing (2^64) and random forward passes won't work.

---

## 1 · Read the model

```python
import onnx
from onnx import numpy_helper
m = onnx.load('oracle.onnx')
for n in m.graph.node:
    print(n.op_type, list(n.input), list(n.output))
W = {t.name: numpy_helper.to_array(t) for t in m.graph.initializer}
```

```
MatMul    input, W0 -> mm0      W0 (8, 64)
Add       mm0, b0   -> z0       b0 (64,)
LeakyRelu z0        -> a0       alpha = 0.1
MatMul    a0, W1    -> mm1      W1 (64, 64)
Add       mm1, b1   -> z1       b1 (64,)
LeakyRelu z1        -> a1       alpha = 0.1
MatMul    a1, W2    -> mm2      W2 (64, 1)
Add       mm2, b2   -> output   b2 (1,)
```

A plain 8 → 64 → 64 → 1 network. No sigmoid at the end, so the output can go above 1.

> [!warning] Common mistake
> Looking for the key inside `W0` or the biases. Training spreads it across all the weights. You have to ask the network what input it likes, not read it.

---

## 2 · Gradient ascent on the input

Normal training changes the weights to fit the input. Here the weights stay fixed and the **input** moves uphill until the output is as high as possible.

Rebuilt in NumPy, with the backward pass written by hand:

```python
lr  = lambda z: np.where(z > 0, z, 0.1 * z)
dlr = lambda z: np.where(z > 0, 1.0, 0.1)

def f(x):
    z0 = x @ W0 + b0; a0 = lr(z0)
    z1 = a0 @ W1 + b1; a1 = lr(z1)
    return (a1 @ W2 + b2)[:, 0], (z0, z1)

def grad(x):
    y, (z0, z1) = f(x)
    g1 = W2[:, 0] * dlr(z1)          # dy/dz1
    g0 = (g1 @ W1.T) * dlr(z0)       # dy/dz0
    return y, g0 @ W0.T              # dy/dx
```

Run 4096 random starting points at once, 3000 steps each, clipped to [0, 1]:

```python
x = np.random.default_rng(0).random((4096, 8))
for step in range(3000):
    y, g = grad(x)
    x = np.clip(x + 0.01 * g, 0, 1)
```

> [!success] Result of this step
> All starting points end up at the same peak, with a score of about **1.063**.

---

## 3 · Snap to bytes

The answer has to be whole bytes, so multiply by 255 and round. Then try nudging each byte by ±1 to ±3 and keep any change that raises the score:

```python
k = np.round(x[best] * 255).astype(int)
improved = True
while improved:
    improved = False
    for j in range(8):
        for d in (-3, -2, -1, 1, 2, 3):
            t = k.copy(); t[j] = np.clip(t[j] + d, 0, 255)
            if score(t) > score(k):
                k, improved = t, True
print(bytes(k.astype(np.uint8)).hex())
```

Check with the official ONNX runtime:

```python
from onnx.reference import ReferenceEvaluator
s = ReferenceEvaluator('oracle.onnx')
x = (np.frombuffer(bytes.fromhex('d5fff59ad600e7c1'), np.uint8) / 255).astype(np.float32)[None]
print(s.run(None, {'input': x})[0])   # [[1.0627078]]
```

Random inputs score between −0.77 and −0.42 for comparison.

---

## 🚩 Flag

> [!check] Solved
> `d5fff59ad600e7c1`
>
> Oracle score 1.063 (needs > 0.75).

---

## 💡 Lessons

> [!tip]- Click to expand
> - A neural network is just matrix multiplies and simple functions. You can rebuild a small one in NumPy and write its gradients by hand.
> - Model inversion: freeze the weights, optimise the input. The same idea is behind adversarial examples.
> - Run many random starts at once (a batch). If they all reach the same peak, you can trust it.
> - Continuous answer → discrete answer: round, then do a small local search to make sure rounding didn't lose score.
> - Verify with the real runtime (`onnx.reference`), not just your own reimplementation.
