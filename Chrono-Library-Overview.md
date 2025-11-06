# 🕒 C++ `<chrono>` Timer Library Overview

Let’s learn everything about the `<chrono>` library now, so we don’t have to dig for it later. This is a rock-solid idea.

The `<chrono>` library is built around **three core concepts**:

- **Durations** — represent a span of time (e.g. seconds, milliseconds)  
- **Clocks** — sources that provide current time  
- **Time points** — specific instants in time retrieved from clocks  

---

## ⏱️ Durations

A **duration** represents a quantity of time — like seconds, milliseconds, or hours.

- You can use **duration literals** to make code more readable:  
  ```cpp
  using namespace std::chrono_literals;
  auto t = 5s;  // same as std::chrono::seconds(5)
  ```
- Durations can be **converted** between units — but only from *coarser* to *finer* precision automatically:  
  ```cpp
  auto day = 24h;
  auto my_seconds = std::chrono::seconds(day);  // OK: hours → seconds
  day = my_seconds;  // ❌ NOT ALLOWED: seconds → hours
  ```
- To convert from finer to coarser precision, use `std::chrono::duration_cast`:  
  ```cpp
  day = std::chrono::duration_cast<std::chrono::hours>(my_seconds);
  ```

---

## 🧭 Clocks

`<chrono>` provides several **clock types** — each with different purposes:

| Clock Type | Description | Typical Use |
|-------------|--------------|--------------|
| `steady_clock` | Monotonic, never goes backward | Timing, benchmarking |
| `system_clock` | Represents real-world time (can change if system time changes) | Logging, timestamps |
| `high_resolution_clock` | Alias to the clock with the smallest tick period | High-precision timing (may alias steady/system) |

Example:
```cpp
auto now = std::chrono::steady_clock::now();
```

---

## 📍 Time Points

A **time point** represents a specific moment returned by a clock.

- You usually get it via `.now()`:
  ```cpp
  auto start = std::chrono::steady_clock::now();
  ```
- The exact type is long and verbose, so `auto` is preferred.

---

## 🧮 Basic Timer Example

Subtracting two time points gives you a **duration**:

```cpp
using namespace std::chrono;

auto start = steady_clock::now();
// ... do some work ...
auto dur = steady_clock::now() - start;

std::cout << dur.count() << std::endl;  // prints in default tick units
```

### Cast to Readable Units
To print in specific units (like seconds):
```cpp
std::cout << duration_cast<seconds>(dur).count() << "s\n";
```

> 💡 Note: `dur` is an object, not a raw number — always use `.count()` to access its numeric value.

---

✅ **Summary**
- **Durations** store elapsed time (e.g. 5s, 10ms).  
- **Clocks** give you time points.  
- **Subtracting** time points gives a duration.  
- **Use `duration_cast`** for unit conversion.  
- **Use `.count()`** to print numeric values.

---
