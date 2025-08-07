# 🕒 C++ `<chrono>` Survival Guide

## 🧠 What `<chrono>` Gives You

- Clocks (for now/timing): `system_clock`, `steady_clock`, `high_resolution_clock`
- Durations: `seconds`, `milliseconds`, `nanoseconds`, etc.
- Time points: "Snapshots" of time (like `now()`)

---

## 🕰️ Clock Types

| Clock | Use Case | Can go backwards? | Resolution |
|-------|----------|------------------|------------|
| `std::chrono::system_clock` | Calendar time (e.g. Unix epoch) | ✅ Yes (NTP, system time changes) | milliseconds-ish |
| `std::chrono::steady_clock` | Measuring time intervals | ❌ No | good |
| `std::chrono::high_resolution_clock` | Highest available resolution | Depends on implementation | best available |

✅ **Use `steady_clock` for elapsed time.**  
✅ **Use `system_clock` if you need a real-world timestamp.**

---

## 🔧 Shorthand with `using`

```cpp
using Clock = std::chrono::steady_clock;
using TimePoint = std::chrono::time_point<Clock>;
using ms = std::chrono::milliseconds;
using ns = std::chrono::nanoseconds;
using sec = std::chrono::seconds;
```

---

## 🚀 Getting the Current Time

```cpp
auto now = Clock::now();
```

---

## ⏱️ Measuring Duration

```cpp
auto start = Clock::now();
// do something...
auto end = Clock::now();
auto duration = std::chrono::duration_cast<ms>(end - start);
std::cout << "Elapsed: " << duration.count() << " ms\n";
```

Or with macro:
```cpp
#define MS(x) std::chrono::duration_cast<ms>(x).count()
std::cout << "Elapsed: " << MS(end - start) << " ms\n";
```

---

## 🖨️ Printing Durations

```cpp
std::chrono::nanoseconds ns = end - start;
std::chrono::microseconds us = std::chrono::duration_cast<std::chrono::microseconds>(ns);
std::chrono::milliseconds ms = std::chrono::duration_cast<std::chrono::milliseconds>(ns);
std::chrono::seconds sec = std::chrono::duration_cast<std::chrono::seconds>(ns);
std::chrono::minutes min = std::chrono::duration_cast<std::chrono::minutes>(ns);
std::chrono::hours hr = std::chrono::duration_cast<std::chrono::hours>(ns);

std::cout << "ns: " << ns.count() << "\n";
std::cout << "us: " << us.count() << "\n";
std::cout << "ms: " << ms.count() << "\n";
std::cout << "s:  " << sec.count() << "\n";
std::cout << "m:  " << min.count() << "\n";
std::cout << "h:  " << hr.count() << "\n";
```

---

## 📅 Converting to Human Time

```cpp
auto now = std::chrono::system_clock::now();
std::time_t timeNow = std::chrono::system_clock::to_time_t(now);
std::cout << "Current time: " << std::ctime(&timeNow);
```

---

## 🧪 Comparing Time

```cpp
if (std::chrono::duration_cast<ms>(Clock::now() - start).count() > 50) {
    std::cout << "50ms passed!\n";
}
```

---

## 🔁 Loop Timer

```cpp
auto last = Clock::now();
while (true) {
    if (std::chrono::duration_cast<ms>(Clock::now() - last).count() >= 1000) {
        std::cout << "1 second tick\n";
        last = Clock::now();
    }
}
```

---

## 🧼 Clean Timer Class (Optional)

```cpp
class Timer {
    Clock::time_point start_;
public:
    Timer() { reset(); }
    void reset() { start_ = Clock::now(); }
    int64_t elapsedMs() const {
        return std::chrono::duration_cast<ms>(Clock::now() - start_).count();
    }
};
```

---

## 💡 Pro Tips

- Use `steady_clock` unless you need wall clock time.
- Use `duration_cast<unit>` to change precision.
- `.count()` gets the raw number from a duration.
- Don't use raw `long long` timestamps unless you’re punishing yourself.