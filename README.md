# crackmes.one — Linux Reverse Engineering Write-ups

> Solutions, keygens, and technical write-ups for **Level 2** Linux (C/C++) challenges from [crackmes.one](https://crackmes.one).

![Platform](https://img.shields.io/badge/platform-Linux-lightgrey)
![Language](https://img.shields.io/badge/language-C%2FC%2B%2B-orange)
![Focus](https://img.shields.io/badge/focus-reverse%20engineering-blue)
![Level](https://img.shields.io/badge/level-2-brightgreen)
![Solved](https://img.shields.io/badge/solved-0-informational)

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Solved Challenges](#solved-challenges)
- [Skills Demonstrated](#skills-demonstrated)
- [Toolchain](#toolchain)
- [Methodology](#methodology)
- [Roadmap](#roadmap)
- [Sample Write-up](#sample-write-up)
- [Contact](#contact)

---

## Overview

This repository documents a structured approach to reverse engineering **Level 2** crackmes on Linux: small C/C++ binaries designed as reverse-engineering exercises. Each entry includes a complete write-up covering the analysis methodology, the protection mechanism identified, and the final solution — a keygen, binary patch, or recovered password.

The work reflects practical skills in static and dynamic binary analysis, applied in a controlled, educational context.

## Repository Structure

```
crackmes.one/
├── README.md
├── LICENSE
└── level2/
    ├── <challenge-name>/
    │   ├── README.md        # Write-up
    │   └── solution/        # Keygen, patch, scripts
    └── ...
```

Original challenge binaries are not redistributed; each write-up links to the official challenge page.

## Solved Challenges

| # | Challenge | Author | Language | Technique | Write-up |
|---|-----------|--------|----------|-----------|----------|


## Skills Demonstrated

| Area | Details |
|------|---------|
| Static analysis | Disassembly and decompilation of x86-64 ELF binaries, control-flow reconstruction, string and symbol analysis |
| Dynamic analysis | Debugging with GDB, breakpoints, memory and register inspection, syscall and library-call tracing |
| Binary internals | ELF format, sections, PLT/GOT, calling conventions (System V AMD64 ABI), stack layout |
| Anti-analysis techniques | `ptrace`-based anti-debug, stripped binaries, basic obfuscation |
| Cryptography in practice | Identifying standard and custom routines (hashing, checksums, encoding) in validation logic |
| Tooling & automation | Python-based keygen and solver development |
| Documentation | Clear, structured technical write-ups |

## Toolchain

- **Disassemblers / Decompilers:** Ghidra, radare2 / Cutter, objdump
- **Debuggers:** GDB (+ pwndbg / GEF)
- **Analysis utilities:** `file`, `strings`, `readelf`, `nm`, `ltrace`, `strace`, `checksec`
- **Scripting:** Python 3
- **Environment:** isolated Linux virtual machine

## Methodology

Each challenge follows a consistent workflow:

1. **Reconnaissance** — identify file type, architecture, compiler, and protections (`file`, `checksec`).
2. **Static analysis** — inspect strings, symbols, and the core validation routine in Ghidra.
3. **Dynamic analysis** — confirm assumptions in GDB and trace validation logic at runtime.
4. **Solution development** — implement a keygen, patch, or solver script.
5. **Verification** — validate the solution in a clean environment.
6. **Documentation** — record the process and key findings in a write-up.

## Roadmap

- [ ] Level 2 Linux challenges (C/C++) — *in progress*
- [ ] Level 3 Linux challenges (C/C++)
- [ ] Windows architecture fundamentals (PE format, Windows API, calling conventions)
- [ ] Windows crackmes with x64dbg and Ghidra

## Sample Write-up

**Challenge:** `<challenge-name>` | **Level:** 2 | **Platform:** Linux x86-64

**Summary:** The binary validates user input through a hash-based routine. After isolating the check in GDB and Ghidra, the algorithm was reimplemented in Python to generate a valid password for any given input.

```python
def keygen(username: str) -> str:
    # Example: simple hash-based serial generation
    h = 0
    for c in username:
        h = ((h << 5) ^ ord(c)) & 0xFFFFFFFF
    return f"{h:08X}"

if __name__ == "__main__":
    name = input("Username: ")
    print(f"Serial: {keygen(name)}")
```

Full write-ups are available in each challenge folder.

## Contact
- **Email:** sdeyirmenci2@gmail.com


---

If you find this repository useful, consider giving it a star. Feedback and corrections are welcome via issues or pull requests.
