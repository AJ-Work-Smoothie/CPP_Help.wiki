# 🧠 AVR C-String Cheat Sheet (`char[]`, `const char*`)

These functions come from `<string.h>` and `<stdlib.h>`, perfect for AVR platforms like the Arduino Uno, Nano, and Mega.

## 📋 Basic String Functions

| Function | Purpose | Example |
|----------|---------|---------|
| `strlen(s)` | Get length up to `\0` | `int len = strlen("Hello");` → `5` |
| `strcpy(dst, src)` | Copy string | `strcpy(buf, "Hi");` |
| `strncpy(dst, src, n)` | Copy up to `n` chars | `strncpy(buf, src, 5);` |
| `strcat(dst, src)` | Append `src` to `dst` | `strcat(buf, "World");` |
| `strncat(dst, src, n)` | Append `n` chars | Safer than `strcat` |
| `strcmp(a, b)` | Compare strings | `strcmp("a", "b") == 0` if equal |
| `strncmp(a, b, n)` | Compare first `n` chars | Use for prefixes |

## 🔎 Search & Scan

| Function | Purpose | Example |
|----------|---------|---------|
| `strchr(s, c)` | First occurrence of char `c` | `strchr("foo", 'o')` |
| `strrchr(s, c)` | Last occurrence of `c` | |
| `strstr(s, sub)` | Find substring | `strstr("beans", "an")` |

These functions return a pointer to the first match. See the following example to use as index:
```
const char* msg = "Hello World";
const char* ptr = strchr(msg, 'W');  // points to 'W' in "World"
int index = ptr - msg;  // Gives you the index of 'W' (which is 6)
```

## 🧪 Memory Helpers

| Function | Purpose | Example |
|----------|---------|---------|
| `memcpy(dst, src, n)` | Copy `n` bytes | `memcpy(buf, src, 10);` |
| `memcmp(a, b, n)` | Compare `n` bytes | `memcmp(a, b, 10);` |
| `memset(s, v, n)` | Fill memory | `memset(buf, 0, 10);` |

## 🧮 Conversions

| Function | Purpose | Example |
|----------|---------|---------|
| `atoi(s)` | Decimal string → int | `atoi("42")` → `42` |
| `strtol(s, nullptr, base)` | Convert string to long | `strtol("1A", nullptr, 16)` → `26` |
| `sprintf(buf, "...", ...)` | Format data into string | `sprintf(buf, "%d", x);` |

## ⚠️ Notes

- `strtok()` exists, but it **modifies** the input string and is not thread-safe.
- Use `strncpy` and `strncat` instead of `strcpy`/`strcat` for safer code.
- Always ensure buffers are null-terminated!

---

These functions are lightweight, fast, and perfect for memory-constrained AVR microcontrollers.

---

# 🔄 String ↔ Char Conversions Cheat Sheet (C++ & C-style)

These conversions are useful when switching between `std::string`, `char`, and `const char*`, especially when interfacing between C++ and C libraries or microcontroller code.

## 🔄 Conversion Table with Examples

| Task | Code | Example |
|------|------|---------|
| `char` to `std::string` | `std::string(1, c);` | `char c = 'A'; std::string s(1, c);  // s == "A"` |
| `std::string` to `char` (first character) | `char c = s[0];` | `std::string s = "Hi"; char c = s[0];  // c == 'H'` |
| `const char*` to `std::string` | `std::string(s);` | `const char* raw = "Hello"; std::string s(raw);` |
| `std::string` to `const char*` | `s.c_str();` | `std::string s = "USB"; const char* c = s.c_str();` |

## ⚠️ Notes

- `std::string(1, c)` creates a one-character string from any `char`
- `s[0]` accesses the first character — always make sure the string isn’t empty!
- `c_str()` returns a **read-only C-style string** — don't modify it
- To get a **modifiable** `char*`, use `strdup(s.c_str())`, but remember to `free()` it

---

These conversions are super common when writing C++ code for microcontrollers or low-level serial protocols.
