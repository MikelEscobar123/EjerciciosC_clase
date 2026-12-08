# C and C++ Programming Exercises

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)

Exercises and lab assignments from the programming courses of my degree in **Industrial Electronics and Automation Engineering** at the University of Deusto. They cover the fundamentals I later use for embedded C on microcontrollers.

> Code comments and console messages are in Spanish.

## Contents

| Folder | Topic | Examples |
|---|---|---|
| `PrimerProyecto`, `Clase3` | First programs: input/output, operators, basic arithmetic | Date formatting, calculator |
| `Tema3.2` | Expressions and type conversions | Unit conversion, change calculation |
| `Tema4.1` | Conditionals (`if`, `switch`) | Discounts, geometry by menu |
| `Tema4.2` | Loops (`for`, `while`, `do-while`) | Averages, random number games |
| `Tema5.1` | Arrays, searching and sorting | Bubble sort, statistics on arrays |
| `Tema5.2` | Strings | ATM simulator, text processing |
| `Tema5.3` | Structs | Records of Tour de France cyclists |
| `Tema6.1`, `Tema6.2` | Functions and pointers | Multiplication by successive sums, sin(x) by Taylor series |
| `T7-*.c` | File I/O | Updating student records stored in a file |
| `T1-T5` | Review problems | Hangman, Caesar cipher, password generator, word counting |
| `PracticaDebug` | Debugging practice | — |

## Build

Each exercise is a single source file:

```bash
gcc Tema5.1/Ejercicio1.c -o ejercicio1      # C
g++ T1-T5/Ahorcado.cpp -o ahorcado           # C++
```

They were originally written with Dev-C++ on Windows; any standard GCC/Clang toolchain works.
