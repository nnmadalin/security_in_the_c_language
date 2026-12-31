# Security in the C Language

[Română](./README.md) | [English](./README.EN.md)

## Cuprins

- [M0. Fundamentals](#m0-fundamentals)
- [M1. Redirecting execution via the return address](#m1-redirectionarea-executiei-prin-adresa-de-revenire)
- [Laborator ret2win](#laborator-ret2win)
- [Rulare și instrumente](#rulare-si-instrumente)

## M0. Fundamentals

Capitolul introductiv prezintă fundamentele spațiului de adrese și ale formatului ELF.

| Topic | Română | English |
|---|---|---|
| Procesul și spațiul său de adrese | [process-adress-space.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.md) | [process-adress-space.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.en.md) |
| Fișiere ELF | [elf-files.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.md) | [elf-files.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.en.md) |

Subiectele acoperite includ:

- spațiul virtual de adrese al unui proces;
- segmentele text, data, BSS, heap și stack;
- Virtual Memory Areas (VMA);
- ASLR și PIE;
- structura fișierelor ELF;
- tabelele PLT și GOT;
- bibliotecile dinamice `.so`.

## M1. Redirecting execution via the return address

Acest modul explică cum sunt organizate stack frame-urile și cum instrucțiunile unui program folosesc registrele RBP și RIP pentru apelurile de funcții și revenirea din funcții.

| Topic | Română | English |
|---|---|---|
| Stack frame, RBP, RIP și stack canary | [stack-frame_saved-RBP_saved-RIP_stack-canary.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.md) | [stack-frame_saved-RBP_saved-RIP_stack-canary.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.en.md) |

Subiectele acoperite includ:

- apeluri de funcții și stack frames;
- adresele saved RBP și saved RIP;
- redirecționarea execuției;
- buffer overflows;
- stack canary;
- tehnicile ret2win, ret2libc și shellcode.

## Laborator ret2win

Laboratorul ret2win demonstrează suprascrierea saved RIP într-un program vulnerabil și apelarea unei funcții existente din binar.

| Versiune | Link |
|---|---|
| Română | [README.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.md) |
| English | [README.EN.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.EN.md) |

Fișierele laboratorului:

- [ret2win.c](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/ret2win.c) — programul C vulnerabil;
- [exploit_ret2win.py](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/exploit_ret2win.py) — scriptul de exploatare Pwntools;
- [requirements.txt](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/requirements.txt) — dependențele Python.

## Rulare și instrumente

Pentru a studia și reproduce laboratoarele, sunt necesare în mod obișnuit:

- compilatorul GCC;
- debugger-ul GDB;
- binutils și `checksec`;
- Python și un manager de pachete compatibil;
- Pwntools pentru laboratorul ret2win;
- Linux pe `x86_64` sau un container Docker configurat pentru această arhitectură.

## Structura depozitului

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
