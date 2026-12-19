# MrioKrtWorl_DS-Project-1-2

Minimal **C++** starting module (`Act_01.cpp`) for a Data Structures course project, defining a 2D coordinate `node` class with validated input reading into a pre-reserved `std::vector`.

![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Type](https://img.shields.io/badge/Type-Coursework-4A5568)

---

## Overview

`MrioKrtWorl_DS-Project-1-2` contains the initial scaffolding activity (`Act_01.cpp`) for a **Data Structures** course project (`DS-Project-1-2`). It models 2D integer nodes and handles validated standard input parsing and formatted output.

## What `Act_01.cpp` Does

- Defines a `node` class with private `int x, y` fields, a constructor initializer list, and `const` getters (`getX()`, `getY()`).
- Reads `n` from `stdin` and validates that it is a valid non-negative integer.
- Pre-allocates storage with `std::vector<node>::reserve(n)`.
- Reads `n` coordinate pairs `(x, y)` and constructs objects in place using `emplace_back(x, y)`.
- Prints `Read <n> nodes:` followed by 1-indexed coordinates (`i: (x, y)`).

## Project Structure

```text
MrioKrtWorl_DS-Project-1-2/
├── Act_01.cpp            # C++ node class & validated stdin/stdout driver
├── Act_01.exe            # Precompiled Windows executable
└── .vscode/
    └── settings.json
```

## Build & Run

```bash
g++ -std=c++17 -O2 -Wall -Wextra Act_01.cpp -o Act_01
./Act_01
```

### Example Input / Output

Input:

```text
3
1 2
4 5
-3 7
```

Output:

```text
Read 3 nodes:
1: (1, 2)
2: (4, 5)
3: (-3, 7)
```

## License

No license file is included in this repository.

---

<p align="center">Maintained by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a></p>
