# NOTICE

`python_pickle` (`Blood-Libs/python-pickle`) is an independent, clean-room pure Blood
implementation of a safe stack-based virtual machine and serializer for the Python Pickle
binary format (Protocols v0, v1, v2, v3, v4, and v5).

## Upstream Reference Studied

- **Project:** `serde-pickle` (`birkenfeld/serde-pickle`)
- **Repository:** <https://github.com/birkenfeld/serde-pickle>
- **Version & Commit SHA studied:** `1.2.0` (`af29620a9a4dca003a9d34a4054d6c92c49ad338`, "chore: Release serde-pickle version 1.2.0")
- **Original Author & Contributors:** Georg Brandl (`georg@python.org`) and `serde-pickle` contributors
- **Original License:** Dual-licensed under MIT License / Apache License, Version 2.0

## Specifications Implemented

- **Python Pickle Protocol Specifications (Protocols 0 through 5):**
  - Protocol 0 (ASCII), Protocol 1 (legacy binary), Protocol 2 (PEP 307),
    Protocol 3 (Python 3 explicit `bytes`), Protocol 4 (PEP 3154: `FRAME`, `MEMOIZE`,
    `SHORT_BINUNICODE`, `BINUNICODE8`, `BINBYTES8`, `EMPTY_SET`, `ADDITEMS`, `FROZENSET`,
    `STACK_GLOBAL`), and Protocol 5 (PEP 574: `BYTEARRAY8`).
  - <https://docs.python.org/3/library/pickle.html>
  - <https://peps.python.org/pep-0307/>
  - <https://peps.python.org/pep-3154/>
  - <https://peps.python.org/pep-0574/>

This repository contains no code copied verbatim from `serde-pickle` or CPython; all Blood
source files are original implementations written to conform byte-for-byte with the Python
Pickle wire specifications and are licensed under the MIT License (see `LICENSE`).
