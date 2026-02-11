# 🕒 C++ `<chrono>` Timer Library Overview (Updated)

This document includes **correct casting rules for comparisons**, which
are critical when building timers.

The `<chrono>` library is built around three core concepts:

-   **Durations** --- represent a span of time\
-   **Clocks** --- provide current time\
-   **Time points** --- specific instants from clocks

------------------------------------------------------------------------

# ⏱️ Durations

A duration represents:

    number × period (in seconds)

Template definition:

    template<class Rep, class Period>
    class duration;

-   `Rep` = numeric storage type (`int`, `double`, etc.)
-   `Period` = tick size (`std::milli`, `std::micro`, etc.)

Example:

``` cpp
using namespace std::chrono_literals;

auto a = 5s;      // duration<int, ratio<1>>
auto b = 500ms;   // duration<int, milli>
```

------------------------------------------------------------------------

## 🔁 Conversions

### Coarser → Finer (automatic)

``` cpp
auto s = 2s;
auto ms = std::chrono::milliseconds(s); // OK
```

### Finer → Coarser (requires cast)

``` cpp
auto ms = 1500ms;
auto s = std::chrono::duration_cast<std::chrono::seconds>(ms);
```

------------------------------------------------------------------------

# ⚠️ CRITICAL: Comparing Durations (New Section)

## ❌ This is NOT safe practice:

``` cpp
if (elapsed >= timeout)
```

Even though it *may* compile, it compares:

-   `steady_clock::duration`
-   `duration<Rep, Period>`

Those are not guaranteed to be the same type.

Different clocks, platforms, or `Rep` types can cause: - silent
truncation - narrowing - ambiguous overloads - platform-dependent
failures

------------------------------------------------------------------------

## ✅ ALWAYS normalize before comparison

Correct pattern:

``` cpp
auto elapsed = clock::now() - startTime;
auto wait = std::chrono::duration_cast<clock::duration>(timeout);

if (elapsed >= wait)
{
    ...
}
```

### Why?

Because now you're comparing:

    clock::duration  vs  clock::duration

Same type. Safe. Portable. Deterministic.

------------------------------------------------------------------------

## 🧠 Rule To Remember

> If two durations meet in a comparison, cast one explicitly.

Normalize at the boundary of your function.

------------------------------------------------------------------------

# 🧭 Clocks

  Clock                     Purpose
  ------------------------- ------------------------------
  `steady_clock`            Monotonic, best for timers
  `system_clock`            Wall clock time
  `high_resolution_clock`   Alias to smallest tick clock

Use `steady_clock` for timers:

``` cpp
auto now = std::chrono::steady_clock::now();
```

------------------------------------------------------------------------

# 📍 Time Points

Time points come from clocks:

``` cpp
auto start = std::chrono::steady_clock::now();
```

Subtracting time points gives a duration:

``` cpp
auto elapsed = std::chrono::steady_clock::now() - start;
```

------------------------------------------------------------------------

# 🧮 Timer Pattern (Correct Version)

``` cpp
using clock = std::chrono::steady_clock;

clock::time_point start = clock::now();

template<class Rep, class Period>
bool check(std::chrono::duration<Rep, Period> timeout)
{
    auto elapsed = clock::now() - start;
    auto wait = std::chrono::duration_cast<clock::duration>(timeout);

    if (elapsed >= wait)
    {
        start = clock::now();
        return true;
    }
    return false;
}
```

------------------------------------------------------------------------

# 🚫 Clock Mixing Rule

You cannot subtract time points from different clocks.

This is illegal:

``` cpp
steady_clock::now() - system_clock::now(); // ❌
```

Clock types must match.

------------------------------------------------------------------------

# 🧠 Practical Embedded Rule (Rotary Table / Pi Code)

-   Always compare `clock::duration` to `clock::duration`
-   Always use `steady_clock` for timing
-   Normalize durations at function boundaries
-   Never rely on implicit conversions

------------------------------------------------------------------------

# ✅ Final Summary

✔ Duration = number × period\
✔ Subtract time_points → duration\
✔ Use `.count()` only when extracting raw number\
✔ Use `duration_cast` for unit conversion\
✔ **Always cast before comparing durations of different types**\
✔ Never mix clocks

------------------------------------------------------------------------

You now have correct, portable, production-safe chrono timer rules.
