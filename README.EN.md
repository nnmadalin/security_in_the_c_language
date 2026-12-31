# Security in the C Language

[Romanian](./README.md) | [English](./README.EN.md)

This repository is an educational resource about memory exploitation and protection in C/Linux programs. The materials are organized into modules with theoretical explanations, diagrams, and practical labs.

## Table of Contents and Repository Structure

```text
.
├── README.md
│   └── General Romanian table of contents
├── README.EN.md
│   └── General English table of contents
└── Advanced Exploitation and Protection of Memory in Linux Systems:
    Heap, Control-Flow Hijacking, and Compiler Optimizations/
    │
    ├── M0. Fundamentals/
    │   ├── elf-files.md
    │   │   └── ELF files: headers, sections, segments, PLT, GOT and `.so`
    │   ├── elf-files.en.md
    │   │   └── ELF files: headers, sections, segments, PLT, GOT and `.so`
    │   ├── process-adress-space.md
    │   │   └── Address space: text, data, BSS, heap, stack, VMA, ASLR and PIE
    │   └── process-adress-space.en.md
    │       └── Address space: text, data, BSS, heap, stack, VMA, ASLR and PIE
    │
    └── M1. Redirecting execution via the return address/
        ├── stack-frame_saved-RBP_saved-RIP_stack-canary.md
        │   └── Stack frame, saved RBP, saved RIP and stack canary — Romanian
        ├── stack-frame_saved-RBP_saved-RIP_stack-canary.en.md
        │   └── Stack frame, saved RBP, saved RIP and stack canary — English
        └── labs/
            └── ret2win/
                ├── README.md
                │   └── Setup, GDB, compilation and exploit — Romanian
                ├── README.EN.md
                │   └── Setup, GDB, compilation and exploit — English
                ├── ret2win.c
                │   └── C program vulnerable to buffer overflow
                ├── exploit_ret2win.py
                │   └── Pwntools payload and call to `ret2win`
                └── requirements.txt
                    └── Python dependencies required by the lab
```

## Content Details

### M0. Fundamentals

Introduction to process address spaces and ELF executable structure.

- [process-adress-space.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.md) — text, data, BSS, heap and stack segments, Virtual Memory Areas, ASLR and PIE.
- [process-adress-space.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.en.md) — process memory segments, VMAs, ASLR and PIE.
- [elf-files.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.md) — ELF structure, `.so` libraries, PLT table and GOT table.
- [elf-files.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.en.md) — ELF structure, shared `.so` libraries, PLT and GOT.

### M1. Redirecting Execution via the Return Address

Explanation of stack frames, saved RBP and saved RIP addresses, buffer overflows and stack canary protection.

- [stack-frame_saved-RBP_saved-RIP_stack-canary.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.md) — function calls, execution redirection and stack canary protection in Romanian.
- [stack-frame_saved-RBP_saved-RIP_stack-canary.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.en.md) — function calls, execution redirection and stack canary protection in English.

### ret2win Lab

A practical lab where a stack buffer overflow overwrites saved RIP and redirects execution to the existing `ret2win()` function.

- [Lab README — Romanian](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.md) — setup, compilation, GDB, checksec and execution.
- [Lab README — English](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.EN.md) — setup, compilation, GDB, checksec and execution.
- [ret2win.c](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/ret2win.c) — vulnerable C source and comments.
- [exploit_ret2win.py](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/exploit_ret2win.py) — payload construction and process launch.
- [requirements.txt](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/requirements.txt) — Python script dependencies.
