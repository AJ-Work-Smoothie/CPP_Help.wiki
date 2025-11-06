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
- Duration is an object. So you can't do `int x = duration`. You must use `duration.count()`. This will return the duration count (type is determined how the duration was calculated). If your duration is in ms, you can do `if (duration.count() > 5000)` to check ms. However, if you want to compare two different durations, there's no need to use `.count()`. In fact, chrono will deduce the duration types and do the math accordingly. So if durS = 2s and durmS = 3000, you can do `if (durS > durmS);`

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

# Pass-anything `<chrono>` arguments (durations, clocks, time points)

## 0) TL;DR prototypes

```cpp
// Any duration (C++17)
template<class Rep, class Period>
void f(std::chrono::duration<Rep, Period> d);

// Any duration (C++20 abbreviated)
void f(std::chrono::duration auto d);

// Any time point from a specific clock (C++17)
template<class Clock, class Dur>
void g(std::chrono::time_point<Clock, Dur> tp);

// Same, C++20 abbreviated
template<class Clock>
void g(std::chrono::time_point<Clock, auto> tp);

// “Clock policy” parameter: pick which clock to use (default steady)
template<class Clock = std::chrono::steady_clock>
typename Clock::duration tic_toc(auto &&callable);

// Take a clock type token (runtime parameter not needed)
template<class Clock>
std::chrono::time_point<Clock> now_of() { return Clock::now(); }
```

---

## 1) Durations — accept *any* unit/rep

```cpp
// C++17: generic duration
template<class Rep, class Period>
void use_duration(std::chrono::duration<Rep, Period> d) {
    using namespace std::chrono;
    // Normalize to something you like:
    auto ms  = duration_cast<milliseconds>(d);
    auto sec = duration_cast<duration<double>>(d); // seconds as double
    // ...
}

// C++20+: abbreviated template
void use_duration(std::chrono::duration auto d) {
    auto us = std::chrono::duration_cast<std::chrono::microseconds>(d);
}
```

**Notes**
- `Rep` = underlying number type (`int`, `double`, …).  
- `Period` = tick ratio (`std::milli`, `std::micro`, `std::ratio<60>`, …).  
- Use `duration_cast` when converting *finer → coarser* (e.g., `ns → ms`).

Common helpers (C++17+):
```cpp
using namespace std::chrono_literals;
use_duration(150ms);
use_duration(2s);
use_duration(std::chrono::duration<double>(0.5)); // 0.5s
```

---

## 2) Time points — accept *any* precision (same clock)

You can accept any `time_point` **of a given clock**, regardless of its internal duration:

```cpp
// C++17
template<class Clock, class Dur>
void at_time(std::chrono::time_point<Clock, Dur> tp) {
    // Re-express with a specific granularity if desired:
    auto tp_ms = std::chrono::time_point_cast<std::chrono::milliseconds>(tp);
    // ...
}

// C++20 abbreviated
template<class Clock>
void at_time(std::chrono::time_point<Clock, auto> tp) { /* ... */ }
```

**Key rule:** you can’t mix clocks in arithmetic. `steady_clock::time_point` and `system_clock::time_point` are different types. Cast **duration**, not **clock**. (There is no general cross‑clock cast.)

Getting a duration by subtraction (same clock only):
```cpp
auto dt = tp2 - tp1; // type: Clock::duration
```

---

## 3) Clocks — make the clock itself configurable

Two patterns:

### A) **Clock policy** via template parameter
Pick which clock a function uses at compile time:
```cpp
template<class Clock = std::chrono::steady_clock>
typename Clock::duration tic_toc(auto &&callable) {
    auto t0 = Clock::now();
    std::forward<decltype(callable)>(callable)();
    return Clock::now() - t0; // returns Clock::duration
}

// Usage:
auto d1 = tic_toc<std::chrono::steady_clock>([] { /* work */ });
auto d2 = tic_toc<std::chrono::system_clock>([] { /* work */ });
auto d3 = tic_toc([] { /* default steady */ });
```

### B) Accept a time point from *whatever clock* the caller used
Push the responsibility to the parameter:
```cpp
template<class Clock, class Dur>
auto elapsed_since(std::chrono::time_point<Clock, Dur> start) {
    return Clock::now() - start; // returns Clock::duration
}
```

---

## 4) Casting cheat‑sheet

```cpp
using namespace std::chrono;

// Durations
auto ms  = duration_cast<milliseconds>(2s);     // 2000ms
auto sec = duration_cast<duration<double>>(16ms); // 0.016 seconds as double

// Time points (same clock)
auto tp  = steady_clock::now();
auto tp_us = time_point_cast<microseconds>(tp);

// Rounding helpers (C++17):
auto whole_ms = floor<milliseconds>(2.9s); // 2000ms
auto up_ms    = ceil<milliseconds>(2.1s);  // 3000ms
auto rd_ms    = round<milliseconds>(2.6s); // 3000ms
```

---

## 5) Minimal, idiomatic “sleep for any duration”

```cpp
template<class Rep, class Period>
void sleep_any(std::chrono::duration<Rep, Period> d) {
    std::this_thread::sleep_for(d);
}
```

Usage:
```cpp
using namespace std::chrono_literals;
sleep_any(75ms);
sleep_any(1s);
sleep_any(std::chrono::duration<double>(0.25));
```

---

## 6) Quick pitfalls to remember

- You cannot subtract `time_point`s of **different clocks**. Convert *how you obtain them*, not later.  
- CTAD does **not** apply to function parameters — use the full template type in the prototype (`duration<Rep,Period>`, `time_point<Clock,Dur>`).  
- Prefer `steady_clock` for timers; `system_clock` can jump if the OS time changes.  
- Printing: durations/time points are objects — use `.count()` (or format with `<format>` in C++20).

```cpp
auto d = 123ms;
std::cout << d.count() << " ms\n";
```

---

## 7) Handy aliases you’ll actually use

```cpp
using ns  = std::chrono::nanoseconds;
using us  = std::chrono::microseconds;
using ms  = std::chrono::milliseconds;
using sec = std::chrono::duration<double>;      // seconds as double
using steady = std::chrono::steady_clock;
using system = std::chrono::system_clock;
```

---

### Done. You can now take **any** duration, **any** time point (per clock), and make the **clock** a policy.

