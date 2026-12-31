# Security in the C Language

[Romanian](./README.md) | [English](./README.EN.md)

## Table of Contents

- [M0. Fundamentals](#m0-fundamentals)
- [M1. Redirecting Execution via the Return Address](#m1-redirectionarea-executiei-prin-adresa-de-revenire)
- [ret2win Lab](#ret2win-lab)
- [Running and Tools](#running-and-tools)

## M0. Fundamentals

The introductory chapter presents the fundamentals of address spaces and the ELF format.

| Topic | Romanian | English |
|---|---|---|
| Process address space | [process-adress-space.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.md) | [process-adress-space.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.en.md) |
| ELF files | [elf-files.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.md) | [elf-files.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.en.md) |

Topics covered include:

- the virtual address space of a process;
- text, data, BSS, heap, and stack segments;
- Virtual Memory Areas (VMA);
- ASLR and PIE;
- ELF file structure;
- PLT and GOT tables;
- `.so` shared libraries.

## M1. Redirecting Execution via the Return Address

This module explains how stack frames are organized and how a program uses the RBP and RIP registers for function calls and function returns.

| Topic | Romanian | English |
|---|---|---|
| Stack frame, RBP, RIP, and stack canary | [stack-frame_saved-RBP_saved-RIP_stack-canary.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.md) | [stack-frame_saved-RBP_saved-RIP_stack-canary.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.en.md) |

Topics covered include:

- function calls and stack frames;
- saved RBP and saved RIP addresses;
- execution redirection;
- buffer overflows;
- stack canaries;
- ret2win, ret2libc, and shellcode techniques.

## ret2win Lab

The ret2win lab demonstrates overwriting saved RIP in a vulnerable program and calling an existing function from the binary.

| Version | Link |
|---|---|
| Romanian | [README.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.md) |
| English | [README.EN.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.EN.md) |

Lab files:

- [ret2win.c](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/ret2win.c) — vulnerable C program;
- [exploit_ret2win.py](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/exploit_ret2win.py) — Pwntools exploit script;
- [requirements.txt](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/requirements.txt) — Python dependencies.

## Running and Tools

To study and reproduce the labs, you will generally need:

- the GCC compiler;
- the GDB debugger;
- binutils and `checksec`;
- Python and a compatible package manager;
- Pwntools for the ret2win lab;
- Linux on `x86_64` or a Docker container configured for this architecture.

## Repository Structure

```text
.
├── README.md
├── README.EN.md
└── Advanced Exploitation and Protection of Memory in Linux Systems:
    Heap, Control-Flow Hijacking, and Compiler Optimizations/
    ├── M0. Fundamentals/
    │   ├── elf-files.md
    │   ├── elf-files.en.md
    │   ├── process-adress-space.md
    │   └── process-adress-space.en.md
    └── M1. Redirecting execution via the return address/
        ├── stack-frame_saved-RBP_saved-RIP_stack-canary.md
        ├── stack-frame_saved-RBP_saved-RIP_stack-canary.en.md
        └── labs/
            └── ret2win/
                ├── README.md
                ├── README.EN.md
                ├── ret2win.c
                ├── exploit_ret2win.py
                └── requirements.txt
```
