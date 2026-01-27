# Code Organization Guide: From Arduino to Modern C++

## Table of Contents
1. [The Problem](#the-problem)
2. [Modern C++ Organization Principles](#modern-c-organization-principles)
3. [Refactoring Strategies](#refactoring-strategies)
4. [Examples from Your Codebase](#examples-from-your-codebase)
5. [Best Practices](#best-practices)
6. [Migration Checklist](#migration-checklist)

---

## The Problem

### What's Wrong with Everything in Main?

In your old Arduino project (`Rotary_Table_V1.ino`), you had **1,444 lines** of code in a single file, with functions like:
- `testingSequence()` - 200+ lines
- `unload()` - 140+ lines  
- `startupProcedure()` - 80+ lines
- `fixtureCalibration()` - 85+ lines
- `selfEval()` - 200+ lines
- `rotateTable()`, `homeTable()`, `resetStats()`, `clearArray()`, etc.

**Problems this creates:**
1. **Hard to navigate** - Finding specific functionality requires scrolling through hundreds of lines
2. **Hard to test** - Functions are tightly coupled to global state
3. **Hard to reuse** - Functions depend on global variables scattered throughout the file
4. **Hard to maintain** - Changes in one function can break others unexpectedly
5. **No encapsulation** - Everything is accessible everywhere, leading to bugs
6. **Poor separation of concerns** - Business logic, hardware control, and state management are all mixed together

---

## Modern C++ Organization Principles

### 1. **Classes for Related Functionality**

Group related functions and data together into classes. Each class should have a **single responsibility**.

**Example from your old code:**
```cpp
// OLD: Everything in main file
bool rotateTable() { /* ... */ }
bool homeTable() { /* ... */ }
void updateArray() { /* ... */ }
void clearArray() { /* ... */ }
byte arr[ROWS][COLUMNS];  // global array
int rotaryIndexes = 0;    // global variable
```

**Modern C++ approach:**
```cpp
// NEW: Create a RotaryTable class
class RotaryTable {
public:
    bool rotate();
    bool home();
    void updateArray();
    void clearArray();
    
private:
    byte arr_[ROWS][COLUMNS];
    int rotaryIndexes_ = 0;
};
```

### 2. **Namespaces for Utility Functions**

Use namespaces for functions that don't need state but are logically grouped together.

**Example from your new codebase:**
```cpp
// From Perif.h
namespace Perif {
    void init();
    bool checkAirPressure();
    void contactValve(std::initializer_list<Mod_Dout> valves, bool engage);
}
```

**Why namespaces?**
- No need to create an object instance
- Clear grouping of related functions
- Avoids polluting the global namespace
- Can be used like: `Perif::init()` or `using namespace Perif;`

### 3. **Singleton Pattern for Global Services**

For services that should only exist once (like error logging, communication managers):

**Example from your codebase:**
```cpp
// ErrorManager.h - Singleton pattern
class ErrorManager {
public:
    static ErrorManager& getInstance();  // Only one instance exists
    void log(const std::string &msg);
    
private:
    ErrorManager() {}  // Private constructor prevents multiple instances
    std::vector<ErrorEntry> _errors;
};

// Usage:
ErrorManager::getInstance().log("Something went wrong");
// Or with macro:
LogError("Something went wrong");
```

### 4. **Minimal Main Function**

Your `main.cpp` should be **thin** - just initialization and coordination:

```cpp
int main() {
    // Initialize systems
    Perif::init();
    motor.init();
    jbus.init();
    
    // Main loop - just coordinate
    while (true) {
        runServer();
        ErrorManager::getInstance().printQ();
        if (quit) break;
    }
    
    // Cleanup
    motor.close();
    return 0;
}
```

---

## Refactoring Strategies

### Strategy 1: Extract State Machines into Classes

**Old approach:**
```cpp
// In main file
enum master_state_machine { MSM_WAITING, MSM_LOAD_SETUP, ... };
int MSM_currentState = MSM_WAITING;

void loop() {
    switch(MSM_currentState) {
        case MSM_WAITING: /* ... */ break;
        case MSM_LOAD_SETUP: /* ... */ break;
    }
}
```

**New approach:**
```cpp
// StateMachine.h
class MasterStateMachine {
public:
    enum State { WAITING, LOAD_SETUP, LOAD_CMD, START_TEST, ... };
    
    void update();  // Called from main loop
    State getCurrentState() const { return currentState_; }
    
private:
    State currentState_ = WAITING;
    void handleWaiting();
    void handleLoadSetup();
    // ... other handlers
};

// main.cpp
MasterStateMachine msm;
while (true) {
    msm.update();
    // ...
}
```

### Strategy 2: Group Hardware Control into Classes

**Old approach:**
```cpp
// Scattered throughout main file
void rotateTable() {
    perif.retractAll();
    P1.writeDiscrete(HIGH, MOD_OUTPUTS, _motor_cmd);
    // ... more code
}

bool homeTable() {
    if (P1.readDiscrete(MOD_COMBO2, _homeSensor)) return true;
    // ... more code
}
```

**New approach:**
```cpp
// RotaryTable.h
class RotaryTable {
public:
    bool rotate();
    bool home();
    
private:
    RotaryPerif& perif_;  // Reference to peripheral controller
    void waitForRotationComplete();
    bool checkHomeSensor();
};
```

### Strategy 3: Extract Test Sequences into Classes

**Old approach:**
```cpp
// 200+ line function in main file
bool testingSequence() {
    static bool ts_res = false, ts_vl = false, ...;
    switch (TSM_currentState) {
        case TSM_START_TEST: /* ... */ break;
        case TSM_TESTING_LOOP: /* ... */ break;
    }
}
```

**New approach:**
```cpp
// TestingSequence.h
class TestingSequence {
public:
    enum Result { IN_PROGRESS, COMPLETE, ERROR };
    
    Result update();  // Returns status each loop iteration
    void reset();     // Reset for new test
    
private:
    enum State { START_TEST, TESTING_LOOP, END_TEST };
    State currentState_ = START_TEST;
    
    bool ts_res_ = false;
    bool ts_vl_ = false;
    bool ts_vh_ = false;
    bool ts_hipot_ = false;
    
    void handleStartTest();
    void handleTestingLoop();
    void handleEndTest();
};
```

### Strategy 4: Use Composition for Complex Systems

**Old approach:**
```cpp
// Everything accesses everything directly
void unload() {
    // Accesses: hmi, sorter, perif, mem, RT_stats, arr
    hmi.tableStatus = RTS_UNLOAD;
    sorter.chuteTo(arr[0][MINDEX_SORT_RESULT]);
    mem.saveArraytoCSV(arr, ...);
    // ...
}
```

**New approach:**
```cpp
// UnloadManager.h
class UnloadManager {
public:
    UnloadManager(HMI& hmi, Sorter& sorter, Memory& mem, 
                  TestDataArray& arr, Stats& stats)
        : hmi_(hmi), sorter_(sorter), mem_(mem), 
          arr_(arr), stats_(stats) {}
    
    bool execute();  // Returns true when complete
    
private:
    HMI& hmi_;
    Sorter& sorter_;
    Memory& mem_;
    TestDataArray& arr_;
    Stats& stats_;
    
    void determineSortResult();
    void updateStats();
    void saveToMemory();
};
```

---

## Examples from Your Codebase

### Good Example: AZD_KREN Class

Your `AZD_KREN` class is well-organized:

```cpp
class AZD_KREN {
public:
    // Public interface - what users of this class need
    bool init();
    bool home();
    int rotate();
    bool checkReady();
    
private:
    // Implementation details hidden
    Modbus_Client Motor;
    bool MEH(bool function, const std::string &purpose);
    int currentOpDataNumber = 0;
    // ... constants and helper functions
};
```

**Why this is good:**
- Clear public interface
- Implementation details hidden in `private`
- Related functionality grouped together
- Can be tested independently

### Good Example: Perif Namespace

```cpp
namespace Perif {
    void init();
    bool checkAirPressure();
    void contactValve(std::initializer_list<Mod_Dout> valves, bool engage);
}
```

**Why this is good:**
- No state needed, so namespace is appropriate
- Functions are logically grouped
- Easy to use: `Perif::init()`

### Good Example: Minimal Main

Your current `main.cpp` is already well-structured:

```cpp
int main() {
    // Setup
    Perif::init();
    srv.start();
    motor.init();
    
    // Main loop - thin coordination
    while (true) {
        runServer();
        ErrorManager::getInstance().printQ();
        if (quit) break;
    }
    
    // Cleanup
    motor.close();
    return 0;
}
```

**Why this is good:**
- Main is just coordination
- Business logic is in classes
- Easy to understand the program flow

---

## Best Practices

### 1. **Single Responsibility Principle**

Each class should do **one thing** well.

**Bad:**
```cpp
class RotaryTable {
    bool rotate();
    bool home();
    void testSequence();      // Testing doesn't belong here!
    void saveToSD();          // File I/O doesn't belong here!
    void updateHMI();          // UI doesn't belong here!
};
```

**Good:**
```cpp
class RotaryTable {
    bool rotate();
    bool home();
};

class TestingSequence {
    void execute();
};

class DataLogger {
    void saveToSD();
};

class HMI {
    void update();
};
```

### 2. **Dependency Injection**

Pass dependencies through constructors, don't use global variables.

**Bad:**
```cpp
class TestingSequence {
public:
    void execute() {
        dmm.getResistance();  // dmm is global - bad!
        hmi.update();          // hmi is global - bad!
    }
};
```

**Good:**
```cpp
class TestingSequence {
public:
    TestingSequence(DMM& dmm, HMI& hmi) : dmm_(dmm), hmi_(hmi) {}
    
    void execute() {
        dmm_.getResistance();  // Uses injected dependency
        hmi_.update();
    }
    
private:
    DMM& dmm_;
    HMI& hmi_;
};
```

#### Understanding References and Dependency Injection

If you're coming from Arduino/C where you're used to pointers, references can be confusing. Let's break it down:

**References vs Pointers:**

```cpp
// POINTERS (what you might be familiar with)
Perif *perifPtr;  // Just a pointer variable - doesn't create a Perif object
perifPtr = &somePerifObject;  // Now it points to an existing object
perifPtr->someMethod();  // Use -> to access members
if (perifPtr != nullptr) { /* check if valid */ }

// REFERENCES (what we're using)
Perif& perif_;  // This is a reference - MUST refer to an existing object
// You CANNOT do: Perif& perif_; perif_ = someObject;  // WRONG!
// References MUST be initialized when created
```

**Key Point: References DON'T Create Objects!**

When you see this:
```cpp
TestingSequence::TestingSequence(DMM& dmm, ASA& asa, Perif& perif, HMI& hmi)
    : dmm_(dmm), asa_(asa), perif_(perif), hmi_(hmi) {}
```

What's happening:
- `dmm`, `asa`, `perif`, `hmi` are **references** to objects that **already exist** (passed in from `main()`)
- `dmm_`, `asa_`, `perif_`, `hmi_` are **member references** that refer to those same objects
- **No new objects are created** - these are just aliases to existing objects

**Visual Example:**

```cpp
// In main.cpp - the objects are created HERE
int main() {
    DMM dmm;           // ← Object created HERE
    ASA asa;           // ← Object created HERE  
    Perif perif;        // ← Object created HERE
    HMI hmi;            // ← Object created HERE
    
    // Pass references to the constructor
    TestingSequence testSeq(dmm, asa, perif, hmi);
    //                          ↑    ↑    ↑    ↑
    //                    These are REFERENCES to the objects above
    //                    NOT copies, NOT new objects!
    
    return 0;
}

// In TestingSequence constructor
TestingSequence::TestingSequence(DMM& dmm, ASA& asa, Perif& perif, HMI& hmi)
    : dmm_(dmm), asa_(asa), perif_(perif), hmi_(hmi) {}
    //  ↑         ↑          ↑              ↑
    //  These member variables now REFER to the same objects
    //  that were created in main()
}
```

**Real Example from Your Codebase:**

Look at your `Grippa` class:

```cpp
// Grippa.h
class Grippa {
private:
    Jbus& coms;  // ← Reference member variable
};

// Grippa.cpp
Grippa::Grippa() : coms(Jbus::getInstance()) { }
//                   ↑
//                   This gets a reference to the existing Jbus singleton
//                   It does NOT create a new Jbus object!
```

`Jbus::getInstance()` returns a reference to an existing singleton object. `coms` refers to that same object.

**What is Dependency Injection?**

Dependency Injection means **passing dependencies** (objects a class needs) **into** the class, rather than creating them inside the class.

**Bad Way (No Dependency Injection):**
```cpp
class TestingSequence {
private:
    DMM dmm_;      // Creates its own DMM object
    ASA asa_;      // Creates its own ASA object
    Perif perif_;  // Creates its own Perif object
};
```

**Problems:**
- Can't share the same `Perif` instance with other classes
- Hard to test (can't swap in a mock/test version)
- Tight coupling

**Good Way (With Dependency Injection):**
```cpp
class TestingSequence {
public:
    TestingSequence(DMM& dmm, ASA& asa, Perif& perif, HMI& hmi)
        : dmm_(dmm), asa_(asa), perif_(perif), hmi_(hmi) {}
    //   ↑ Pass in dependencies from outside
    
private:
    DMM& dmm_;      // Reference to the DMM passed in
    ASA& asa_;      // Reference to the ASA passed in
    Perif& perif_;  // Reference to the Perif passed in
    HMI& hmi_;      // Reference to the HMI passed in
};
```

**Benefits:**
- Share the same objects across multiple classes
- Easy to test (can pass in mock objects)
- Loose coupling (class doesn't create its dependencies)

**Comparison: Pointers vs References:**

```cpp
// Using POINTERS (what you're familiar with)
class TestingSequence {
public:
    TestingSequence(DMM* dmm, Perif* perif) 
        : dmmPtr_(dmm), perifPtr_(perif) {}
    
    void doSomething() {
        if (dmmPtr_ != nullptr) {  // ← Must check!
            dmmPtr_->getResistance();  // ← Use ->
        }
    }
    
private:
    DMM* dmmPtr_;      // Can be nullptr
    Perif* perifPtr_;   // Can be nullptr
};

// Using REFERENCES (what we're doing)
class TestingSequence {
public:
    TestingSequence(DMM& dmm, Perif& perif) 
        : dmm_(dmm), perif_(perif) {}
    //   ↑ References MUST refer to valid objects
    
    void doSomething() {
        dmm_.getResistance();  // ← Use . (no need to check!)
        // No nullptr check needed - reference is guaranteed valid
    }
    
private:
    DMM& dmm_;      // Cannot be nullptr - always valid
    Perif& perif_;   // Cannot be nullptr - always valid
};
```

**Why Use References?**

1. **Cannot be null** - safer (no nullptr crashes)
2. **Cleaner syntax** - use `.` instead of `->`
3. **Clear intent** - "this class needs these objects"
4. **No need for null checks** - compiler guarantees validity

**Think of it this way:** A reference is like a nickname - it doesn't create a new person, it just gives you another way to refer to the same person!

### 3. **Use References, Not Pointers (When Possible)**

**Prefer:**
```cpp
class TestingSequence {
public:
    TestingSequence(DMM& dmm) : dmm_(dmm) {}  // Reference - must exist
private:
    DMM& dmm_;
};
```

**Over:**
```cpp
class TestingSequence {
public:
    TestingSequence(DMM* dmm) : dmm_(dmm) {}  // Pointer - could be null
private:
    DMM* dmm_;  // Need to check for nullptr everywhere
};
```

### 4. **Organize Files by Feature, Not Type**

**Bad structure:**
```
src/
  all_headers.h
  all_classes.cpp
  all_functions.cpp
```

**Good structure:**
```
src/
  RotaryTable/
    RotaryTable.h
    RotaryTable.cpp
  TestingSequence/
    TestingSequence.h
    TestingSequence.cpp
  Peripherals/
    Perif.h
    Perif.cpp
    Grippa.h
    Grippa.cpp
```

### 5. **Use `const` Correctly**

Mark methods that don't modify state as `const`:

```cpp
class RotaryTable {
public:
    int getCurrentIndex() const { return rotaryIndexes_; }  // const - doesn't modify
    bool rotate();  // Not const - modifies state
};
```

### 6. **Prefer Initialization Lists**

**Good:**
```cpp
class TestingSequence {
public:
    TestingSequence(DMM& dmm, HMI& hmi) 
        : dmm_(dmm), hmi_(hmi), currentState_(START_TEST) {}
};
```

**Bad:**
```cpp
class TestingSequence {
public:
    TestingSequence(DMM& dmm, HMI& hmi) {
        dmm_ = dmm;           // Assignment, not initialization
        hmi_ = hmi;
        currentState_ = START_TEST;
    }
};
```

---

## Migration Checklist

When refactoring your old Arduino code:

### Step 1: Identify Functional Groups
- [ ] List all functions in your main file
- [ ] Group them by responsibility (hardware control, testing, data management, etc.)
- [ ] Identify shared state (global variables)

### Step 2: Create Classes/Namespaces
- [ ] Create a class for each functional group
- [ ] Move related functions into the class
- [ ] Move related global variables into the class as private members
- [ ] Use namespaces for stateless utility functions

### Step 3: Refactor Dependencies
- [ ] Identify what each class needs (dependencies)
- [ ] Pass dependencies through constructors (dependency injection)
- [ ] Remove global variable access
- [ ] Use references instead of pointers where possible

### Step 4: Update Main
- [ ] Create instances of your classes in `main()`
- [ ] Pass dependencies to constructors
- [ ] Replace function calls with method calls
- [ ] Keep main loop thin - just coordination

### Step 5: Test and Refine
- [ ] Compile and fix errors
- [ ] Test each class independently if possible
- [ ] Refactor further if classes are too large (>300 lines)
- [ ] Split large classes into smaller ones

---

## Example: Refactoring `testingSequence()`

### Before (in main file):
```cpp
bool testingSequence() {
    static bool ts_res = false, ts_vl = false, ts_vh = false, ts_hipot = false;
    static int VL_testCounter = 0, VH_testCounter = 0;
    
    switch (TSM_currentState) {
        case TSM_START_TEST:
            // 50+ lines of code
            break;
        case TSM_TESTING_LOOP:
            // 80+ lines of code
            break;
        case TSM_END_TEST:
            // 10+ lines of code
            break;
    }
    return false;
}
```

### After (separate class):

**TestingSequence.h:**
```cpp
#pragma once
#include "DMM.h"
#include "ASA.h"
#include "Perif.h"
#include "HMI.h"

class TestingSequence {
public:
    enum Result { IN_PROGRESS, COMPLETE, ERROR };
    
    TestingSequence(DMM& dmm, ASA& asa, Perif& perif, HMI& hmi);
    
    Result update();  // Call this from main loop
    void reset();      // Reset for new test
    
private:
    enum State { START_TEST, TESTING_LOOP, END_TEST };
    
    DMM& dmm_;
    ASA& asa_;
    Perif& perif_;
    HMI& hmi_;
    
    State currentState_ = START_TEST;
    bool ts_res_ = false;
    bool ts_vl_ = false;
    bool ts_vh_ = false;
    bool ts_hipot_ = false;
    int VL_testCounter_ = 0;
    int VH_testCounter_ = 0;
    
    void handleStartTest();
    void handleTestingLoop();
    void handleEndTest();
};
```

**TestingSequence.cpp:**
```cpp
#include "TestingSequence.h"

TestingSequence::TestingSequence(DMM& dmm, ASA& asa, Perif& perif, HMI& hmi)
    : dmm_(dmm), asa_(asa), perif_(perif), hmi_(hmi) {}

TestingSequence::Result TestingSequence::update() {
    switch (currentState_) {
        case START_TEST:
            handleStartTest();
            break;
        case TESTING_LOOP:
            handleTestingLoop();
            break;
        case END_TEST:
            handleEndTest();
            return COMPLETE;
    }
    return IN_PROGRESS;
}

void TestingSequence::handleStartTest() {
    // Implementation moved from old function
    ts_res_ = ts_vl_ = ts_vh_ = ts_hipot_ = false;
    VL_testCounter_ = VH_testCounter_ = 0;
    // ... rest of start test logic
    currentState_ = TESTING_LOOP;
}

// ... other handlers
```

**main.cpp:**
```cpp
int main() {
    // Create dependencies
    DMM dmm;
    ASA asa;
    Perif perif;
    HMI hmi;
    
    // Create testing sequence with dependencies
    TestingSequence testSeq(dmm, asa, perif, hmi);
    
    while (true) {
        auto result = testSeq.update();
        if (result == TestingSequence::COMPLETE) {
            testSeq.reset();
        }
        // ... other main loop code
    }
}
```

---

## Summary

**Key Takeaways:**
1. **Classes** for related functionality with state
2. **Namespaces** for stateless utility functions  
3. **Singleton pattern** for global services (use sparingly)
4. **Minimal main** - just initialization and coordination
5. **Dependency injection** - pass dependencies through constructors
6. **Single responsibility** - each class does one thing well
7. **File organization** - group by feature, not type

**Your new C++ project already follows many of these principles!** Use this guide as a reference when refactoring code from your old Arduino project.
