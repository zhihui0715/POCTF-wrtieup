The Disassembled Mind — reader kit
====================================

program.pyc is a compiled Python module. It prompts for a flag
and confirms whether the flag is correct.

Requirements: Python 3.11 or newer. The file will NOT run on
Python 3.10 or earlier (a magic-number mismatch will be reported
by the interpreter).

Usage:

    # interactive
    python3.11 program.pyc

    # command-line
    python3.11 program.pyc "POCTF{your-guess-here}"

You are not expected to guess. Your task is to reverse the module
and read the flag out of its constants.

A skeletal starting point:

    import marshal, dis
    data = open('program.pyc', 'rb').read()
    code = marshal.loads(data[16:])       # skip .pyc header
    dis.dis(code)                          # top-level disassembly
    for c in code.co_consts:
        if hasattr(c, 'co_code'):
            print("---", c.co_name)
            dis.dis(c)
            print("co_consts:", c.co_consts)

Good luck.
