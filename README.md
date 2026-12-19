# MrioKrtWorl_DS-Project-1-2

Minimal **C++** starting module (`Act_01.cpp`) for a Data Structures course project, defining a 2D coordinate `node` class with validated input reading into a pre-reserved `std::vector`.

ماژول اولیه به زبان **C++** (`Act_01.cpp`) برای پروژه درس ساختمان داده، شامل کلاس `node` برای مختصات دوبعدی، اعتبارسنجی ورودی و ذخیره‌سازی در `std::vector`.

![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![Type](https://img.shields.io/badge/Type-Coursework-4A5568)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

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

<a id="persian"></a>
<div dir="rtl">

## معرفی پروژه

مخزن **`MrioKrtWorl_DS-Project-1-2`** شامل گام اولیه (`Act_01.cpp`) برای یک پروژه درس **ساختمان داده** (`DS-Project-1-2`) است که ساختار گره‌های دوبعدی و خواندن اعتبارسنجی‌شده ورودی را به زبان **C++** پیاده‌سازی می‌کند.

## عملکرد `Act_01.cpp`

- تعریف کلاس `node` با فیلدهای خصوصی `int x, y`، سازنده با لیست مقداردهی اولیه و متدهای `const` برای دسترسی (`getX()` و `getY()`).
- خواندن عدد `n` از ورودی استاندارد (`stdin`) و بررسی صحیح و نامنفی بودن آن.
- رزرو حافظه اولیه با `std::vector<node>::reserve(n)`.
- خواندن `n` جفت مختصات `(x, y)` و ساخت مستقیم عناصر با `emplace_back(x, y)`.
- چاپ تعداد گره‌ها و لیست شماره‌گذاری‌شده آن‌ها در قالب `i: (x, y)`.

## ساختار پروژه

<div dir="ltr">

```text
MrioKrtWorl_DS-Project-1-2/
├── Act_01.cpp            # C++ node class & validated stdin/stdout driver
├── Act_01.exe            # Precompiled Windows executable
└── .vscode/
    └── settings.json
```

</div>

## کامپایل و اجرا

<div dir="ltr">

```bash
g++ -std=c++17 -O2 -Wall -Wextra Act_01.cpp -o Act_01
./Act_01
```

</div>

### نمونه ورودی و خروجی

ورودی:

<div dir="ltr">

```text
3
1 2
4 5
-3 7
```

</div>

خروجی:

<div dir="ltr">

```text
Read 3 nodes:
1: (1, 2)
2: (4, 5)
3: (-3, 7)
```

</div>

## مجوز (License)

فایل مجوزی در این مخزن قرار داده نشده است.

</div>

---

<p align="center">Maintained by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a></p>
