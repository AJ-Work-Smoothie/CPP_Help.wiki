# C++ `std::vector` Cheat Sheet

> Quick reference for **modern C++ (C++11+)** `std::vector`.  
> Focused on the stuff you actually use all the time.

---

## 1. Declaring & Initializing

```cpp
#include <vector>
#include <string>

// Empty
std::vector<int> v1;

// With size (default-initialized)
std::vector<int> v2(10);          // 10 ints, value-initialized (0)

// With size & default value
std::vector<int> v3(10, 42);      // 10 ints, all 42

// From initializer list
std::vector<int> v4 = {1, 2, 3};
std::vector<std::string> vs = {"Volvo", "BMW", "Ford"};

// From another container / range
int arr[] = {1, 2, 3, 4};
std::vector<int> v5(std::begin(arr), std::end(arr));

// Using auto (common)
auto v = std::vector<int>{1, 2, 3};
```

### Typedef / alias

```cpp
using IntVec = std::vector<int>;
IntVec nums = {1, 2, 3};
```

---

## 2. Basic Properties

```cpp
std::vector<int> v = {1, 2, 3};

v.size();        // number of elements       (size_t)
v.empty();       // true if size() == 0
v.max_size();    // theoretical max elements
v.capacity();    // allocated storage size
```

**Reserve capacity (avoid reallocations):**

```cpp
std::vector<int> v;
v.reserve(1000); // allocate space for at least 1000 ints
```

**Shrink capacity:**

```cpp
v.shrink_to_fit(); // non-binding request to reduce capacity to size
```

---

## 3. Element Access

```cpp
std::vector<int> v = {10, 20, 30};

v[0];            // no bounds check (UB if out-of-range)
v.at(0);         // bounds checked, throws std::out_of_range if bad

v.front();       // first element (undefined if empty)
v.back();        // last element (undefined if empty)

int* raw = v.data();  // pointer to first element (contiguous)
```

Use `at()` when you **aren’t sure** the index is valid.

---

## 4. Iterating

### Range-based for

```cpp
std::vector<std::string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

// 1) Copy each element (makes a copy)
for (std::string car : cars) {
    std::cout << car << '\n';
}

// 2) Read-only reference (NO copy, can't modify element)
for (const auto& car : cars) {
    std::cout << car << '\n';
}

// 3) Modifiable reference (NO copy, can change element)
for (auto& car : cars) {
    car += "!!!";
}

// 4) Auto by value (copy)
for (auto car : cars) {
    // `car` is a copy
}
```

### Iterator-style

```cpp
for (auto it = v.begin(); it != v.end(); ++it) {
    std::cout << *it << '\n';
}

// Reverse
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    std::cout << *it << '\n';
}
```

Useful member functions:

```cpp
v.begin();   v.end();
v.cbegin();  v.cend();
v.rbegin();  v.rend();
v.crbegin(); v.crend();
```

---

## 5. Modifying Contents

Assume:
```cpp
std::vector<int> v = {1, 2, 3};
```

### Push / Pop

```cpp
v.push_back(4);          // {1,2,3,4}
v.emplace_back(5);       // constructs in place (useful for objects)

v.pop_back();            // removes last element
```

### Insert

```cpp
// Insert single element
v.insert(v.begin(), 0);          // {0,1,2,3}

// Insert multiple copies
v.insert(v.begin() + 1, 3, 99);  // insert 3 copies of 99 at index 1

// Insert range
std::vector<int> other = {7, 8};
v.insert(v.end(), other.begin(), other.end());

// emplace (construct in-place)
struct Point { int x; int y; };
std::vector<Point> pts;
pts.emplace_back(10, 20);  // better than push_back(Point{10,20});
```

### Erase

```cpp
std::vector<int> v = {0, 1, 2, 3, 4};

// Erase single element at position i
v.erase(v.begin() + 2);      // removes value 2

// Erase range [first, last)
v.erase(v.begin() + 1, v.begin() + 3); // removes elements at index 1 and 2
```

### Clear / Resize / Assign

```cpp
v.clear();        // size -> 0 (capacity unchanged)

v.resize(10);     // grow with default-initialized elements or truncate
v.resize(10, 42); // grow with value 42

v.assign(5, 100); // v = {100,100,100,100,100};

std::vector<int> src = {1,2,3};
v.assign(src.begin(), src.end()); // copy range
```

### Swap

```cpp
std::vector<int> a = {1, 2};
std::vector<int> b = {3, 4, 5};

a.swap(b);       // exchange contents
// or: std::swap(a, b);
```

---

## 6. Common Patterns & Recipes

### Erase-remove idiom (remove all elements equal to a value)

```cpp
#include <algorithm>

std::vector<int> v = {1, 2, 3, 2, 4};

v.erase(
    std::remove(v.begin(), v.end(), 2),
    v.end()
);   // v = {1, 3, 4}
```

### Remove if (condition)

```cpp
v.erase(
    std::remove_if(v.begin(), v.end(),
                   [](int x) { return x % 2 == 0; }),  // remove evens
    v.end()
);
```

### Find element

```cpp
auto it = std::find(v.begin(), v.end(), 42);
if (it != v.end()) {
    std::cout << "Found at index " << std::distance(v.begin(), it) << '\n';
}
```

### Sort

```cpp
std::sort(v.begin(), v.end());                  // ascending
std::sort(v.begin(), v.end(), std::greater<>());// descending
```

### Check if contains

```cpp
bool contains = std::find(v.begin(), v.end(), 42) != v.end();
```

---

## 7. Performance Notes & Gotchas

### 7.1. When are iterators/pointers/references invalidated?

Assume you keep a pointer/iterator/reference to an element. It gets **invalid** when:

- You **insert** or **erase** elements **anywhere** and the vector has to reallocate (grow).
- You **insert/erase** before the element (shifts elements).

Safe operations (for existing elements):

- `push_back` / `emplace_back` **without** reallocation: existing references/iterators/pointers stay valid, except `end()`.
- `pop_back`: only invalidates references/iterators/pointers to the removed element.

Rule of thumb:

> If capacity changes, **everything** becomes invalid.  
> If you erase, anything after the erase point may move.

### 7.2. Inserting/Erasing in the middle is expensive

Vectors are great for:

- Many reads
- Push/pop at the **end**
- Contiguous memory (cache friendly, works with C APIs)

But they’re **bad** at:

- Inserting/removing at the **front** or **middle** a lot
  (elements must be moved). Use `std::deque` or `std::list` if that dominates.

### 7.3. `vector<bool>` is weird

`std::vector<bool>` is a bit-packed specialization:

- Elements are not real `bool&` references.
- Can behave strangely with pointers/references.

If you need a real array of bools, prefer:

```cpp
std::vector<char> flags;    // or uint8_t
```

---

## 8. Comparing Vectors

```cpp
std::vector<int> a = {1, 2, 3};
std::vector<int> b = {1, 2, 3};

bool same = (a == b);       // true if same size and all elements equal
bool diff = (a != b);
```

Lexicographical comparisons (`<`, `>`, etc.) compare like strings.

---

## 9. Vectors of Objects, Pointers, Smart Pointers

### Objects

```cpp
struct Thing { int id; };

std::vector<Thing> things;
things.push_back(Thing{1});
things.emplace_back(2);
```

### Raw pointers (usually avoid, but you’ll see it)

```cpp
std::vector<MyClass*> ptrs;
ptrs.push_back(new MyClass{});
// remember to delete later (or better: use smart pointers)
```

### Smart pointers (recommended)

```cpp
#include <memory>

std::vector<std::unique_ptr<MyClass>> vec;
vec.push_back(std::make_unique<MyClass>());
```

---

## 10. Quick Reference Table

| Category        | Common Functions / Patterns                                        |
|----------------|---------------------------------------------------------------------|
| Creation       | `vector<T> v;` `vector<T> v(n);` `vector<T> v(n, value);` `{...}`   |
| Size/Capacity  | `size()` `empty()` `capacity()` `reserve()` `shrink_to_fit()`      |
| Access         | `operator[]` `at()` `front()` `back()` `data()`                    |
| Iterators      | `begin()` `end()` `rbegin()` `rend()` `cbegin()` `cend()`          |
| Modifying      | `push_back()` `emplace_back()` `insert()` `erase()` `pop_back()`   |
| Other          | `clear()` `resize()` `assign()` `swap()`                           |
| Algorithms     | `std::sort` `std::find` `std::remove(_if)` `std::for_each`         |

---

## 11. Minimal Example

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<std::string> cars = {"Volvo", "BMW", "Ford", "Mazda"};

    // Print without copying
    for (const auto& car : cars) {
        std::cout << car << '\n';
    }

    // Add another
    cars.push_back("Honda");

    // Change one
    cars[1] = "Tesla";

    // Remove all equal to "Ford"
    cars.erase(
        std::remove(cars.begin(), cars.end(), "Ford"),
        cars.end()
    );

    std::cout << "Size now: " << cars.size() << '\n';
}
```

---

**Tip:** Most of the time you need only:

- `push_back` / `emplace_back`
- `operator[]` / `at`
- Range-based `for (auto& x : v)`
- `erase-remove` pattern
- `reserve` before big pushes

The rest is just nice-to-have.
