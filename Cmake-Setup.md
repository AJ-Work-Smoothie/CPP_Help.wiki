### Setting up Cmmake doesn't have to be hard!

In the folder that houses your (main) test.cpp, create a file called `CMakeLists.txt` and copy the following into it: 
```
cmake_minimum_required(VERSION 3.10)
project(test)

set(CMAKE_CXX_STANDARD 17)

# Define a source root
set(SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../src)

# Include headers
include_directories(${SRC_DIR})

# Add the executable
add_executable(test
    test.cpp
    ${SRC_DIR}/serial/readTerminal.cpp
    ${SRC_DIR}/serial/usbserial.cpp
)

# Link system libs and static archive
target_link_libraries(test
    modbus
    pthread
    ${SRC_DIR}/synergy/libsynergy.a
)

```
### Let's get a description of those things:
- `project(test)` – Names the project
- `set(CMAKE_CXX_STANDARD 17)` – Forces compilation to use C++17
- `add_executable(test test.cpp)` – Compiles test.cpp into a binary also named test
- `include_directories(...)` – Adds directories to the compiler’s header search path so #includes  work.
  - To add a folder that's withing the cmake source directory, use `include_directories(${CMAKE_SOURCE_DIR}/yourfolder)` 
  - If your .cpps are in another location, use a path instead like this: `include_directories(path_to_folder)`
- `add_executable(test ...)` – Builds a binary named test from test.cpp and other .cpp sources.
- `target_link_libraries(...)` – Links against system libraries (modbus, pthread) and a static library archive (libsynergy.a).

### To build and run:

Bash `mkdir -p build` first if you don't have a build folder yet, and cd into it with `cd build`
```
cmake ..
make
./test
```
