# Security in the C Language

[Română](./README.md) | [English](./README.EN.md)

Acest depozit este o resursă educațională despre exploatarea și protejarea memoriei în programele C/Linux. Materialele sunt organizate în module, cu explicații teoretice, diagrame și laboratoare practice.

## Cuprins și structura depozitului

```text
.
├── README.md
│   └── Cuprinsul general al depozitului în română
├── README.EN.md
│   └── Cuprinsul general al depozitului în engleză
└── Advanced Exploitation and Protection of Memory in Linux Systems:
    Heap, Control-Flow Hijacking, and Compiler Optimizations/
    │
    ├── M0. Fundamentals/
    │   ├── elf-files.md
    │   │   └── Fișiere ELF: header, secțiuni, segmente, PLT, GOT și `.so`
    │   ├── elf-files.en.md
    │   │   └── ELF: headers, sections, segments, PLT, GOT and `.so`
    │   ├── process-adress-space.md
    │   │   └── Spațiu de adrese: text, data, BSS, heap, stack, VMA, ASLR și PIE
    │   └── process-adress-space.en.md
    │       └── Address space: text, data, BSS, heap, stack, VMA, ASLR and PIE
    │
    └── M1. Redirecting execution via the return address/
        ├── stack-frame_saved-RBP_saved-RIP_stack-canary.md
        │   └── Stack frame, saved RBP, saved RIP și stack canary — română
        ├── stack-frame_saved-RBP_saved-RIP_stack-canary.en.md
        │   └── Stack frame, saved RBP, saved RIP and stack canary — English
        └── labs/
            └── ret2win/
                ├── README.md
                │   └── Configurare, GDB, compilare și exploit — română
                ├── README.EN.md
                │   └── Setup, GDB, compilation and exploit — English
                ├── ret2win.c
                │   └── Program C vulnerabil la buffer overflow
                ├── exploit_ret2win.py
                │   └── Payload Pwntools și apelarea funcției `ret2win`
                └── requirements.txt
                    └── Dependențele Python necesare laboratorului
```

## Detalii despre conținut

### M0. Fundamentals

Prezentarea spațiului de adrese al unui proces și a structurii fișierelor ELF.

- [process-adress-space.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.md) — segmentele text, data, BSS, heap și stack, Virtual Memory Areas, ASLR și PIE.
- [process-adress-space.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/process-adress-space.en.md) — process memory segments, VMAs, ASLR and PIE.
- [elf-files.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.md) — structura ELF, biblioteci `.so`, tabelul PLT și tabelul GOT.
- [elf-files.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M0.%20Fundamentals/elf-files.en.md) — ELF structure, shared `.so` libraries, PLT and GOT.

### M1. Redirecting execution via the return address

Explicația stack frame-urilor, adreselor saved RBP și saved RIP, buffer overflow-urilor și stack canary-ului.

- [stack-frame_saved-RBP_saved-RIP_stack-canary.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.md) — apeluri de funcții, redirecționarea execuției și protecția stack canary.
- [stack-frame_saved-RBP_saved-RIP_stack-canary.en.md](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/stack-frame_saved-RBP_saved-RIP_stack-canary.en.md) — function calls, execution redirection and stack canary protection.

### Laboratorul ret2win

Un laborator practic în care un buffer overflow pe stack suprascrie saved RIP și redirecționează execuția către funcția `ret2win()`.

- [README laborator — română](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.md) — instalare, compilare, GDB, checksec și rulare.
- [Lab README — English](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/README.EN.md) — setup, compilation, GDB, checksec and execution.
- [ret2win.c](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/ret2win.c) — sursa C vulnerabilă și comentarii.
- [exploit_ret2win.py](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/exploit_ret2win.py) — construirea payload-ului și lansarea procesului.
- [requirements.txt](./Advanced%20Exploitation%20and%20Protection%20of%20Memory%20in%20Linux%20Systems:%20Heap,%20Control-Flow%20Hijacking,%20and%20Compiler%20Optimizations/M1.%20Redirecting%20execution%20via%20the%20return%20address/labs/ret2win/requirements.txt) — dependențele scriptului Python.
