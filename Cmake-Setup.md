### Setting up Cmmake doesn't have to be hard!

In the folder that houses your (main) test.cpp, create a file called `CMakeLists.txt` and copy the following into it: 
```
cmake_minimum_required(VERSION 3.10)
project(test)

set(CMAKE_CXX_STANDARD 17)

# Include the headers
include_directories(${CMAKE_SOURCE_DIR}/src/serial)

# Add the executable and all needed .cpp files
add_executable(test
    test.cpp
    ${CMAKE_SOURCE_DIR}/src/serial/readTerminal.cpp
    ${CMAKE_SOURCE_DIR}/src/serial/usbserial.cpp
)

target_link_libraries(test
    modbus
    pthread
    ${CMAKE_SOURCE_DIR}/src/synergy/libsynergy.a
)
```
### Let's get a description of those things:
- `project(test)` – Names the project
- `set(CMAKE_CXX_STANDARD 17)` – Forces compilation to use C++17
- `add_executable(test test.cpp)` – Compiles test.cpp into a binary also named test
- `include_directories(...)` – Adds src/serial/ to the compiler’s header search path so #include "usbserial.h" works
- `add_executable(test ...)` – Builds a binary named test from test.cpp and other .cpp sources.
- `target_link_libraries(...)` – Links against system libraries (modbus, pthread) and a static library archive (libsynergy.a).

### To build and run:

Bash `mkdir -p build` first if you don't have a build folder yet, then:
```

cmake ..
make
./test
```
