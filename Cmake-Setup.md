### Setting up Cmmake doesn't have to be hard!

1. In the folder that houses your (main) test.cpp, create a file called `CMakeLists.txt`
2. Copy the following into CMakeLists.txt
    ```
    cmake_minimum_required(VERSION 3.10)
    project(test)

    set(CMAKE_CXX_STANDARD 17)

    add_executable(test test.cpp)

    target_link_libraries(test
        modbus
        pthread
        ${CMAKE_SOURCE_DIR}/src/synergy/libsynergy.a
    )
    ```
3. Let's get a description of those things:
