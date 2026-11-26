<!---
{
  "id": "0075452c-39b1-45e3-9e01-2a7de3c027c9",
  "teaches": "CMake: Testing with CTest",
  "depends_on": [
    "3d0ad147-62b6-44c1-8263-ad4d8340422a",
    "a23aa456-d465-4860-b955-676181a511ba",
    "960cf9b4-6321-433d-a08d-9aacffccd4e2"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2026-11-26",
  "keywords": [
    "CMake",
    "CTest",
    "ctest",
    "add_test",
    "enable_testing",
    "BUILD_TESTING",
    "unit test",
    "exit code",
    "WILL_FAIL",
    "PASS_REGULAR_EXPRESSION",
    "TIMEOUT",
    "g++"
  ]
}
--->

# CMake: Testing with CTest

> In this exercise you register tests in a CMake project with `add_test`, run them with `ctest`, read the output of a failing test, check a program by its output and its exit code, select tests by name and by label, stop a test that hangs, and avoid the trap of running stale test binaries. No `sudo` is required.

## Introduction

**CTest** is the test driver that comes with CMake. It knows nothing about test frameworks: a test is a command, and the test **passes if the command exits with status 0**. Everything else (what is checked, which framework is used, or none at all) is up to the command. This makes CTest equally good for a unit test linked against your library and for a call of your finished program with some arguments.

Three things are needed. `enable_testing()` (or `include(CTest)`, which calls it and in addition defines the option `BUILD_TESTING`, default `ON`) switches the feature on. `add_test(NAME ... COMMAND ...)` registers a test; if the command is the name of an executable target, CMake substitutes the path of the built file. And `ctest`, started in the build directory, runs the registered tests. CTest only **runs**, it never builds: a test executable is an ordinary target and has to be compiled first.

You need `cmake`, `ctest`, `make` and `g++`. Look at the previous exercise on `make` as a test runner for the same idea implemented with a Makefile.

### 1.1) Further Readings and Other Sources

* [CMake documentation: ctest(1)](https://cmake.org/cmake/help/latest/manual/ctest.1.html)
* [CMake documentation: add_test](https://cmake.org/cmake/help/latest/command/add_test.html)
* [CMake documentation: Test properties](https://cmake.org/cmake/help/latest/manual/cmake-properties.7.html#properties-on-tests)
* [CMake documentation: CTest module](https://cmake.org/cmake/help/latest/module/CTest.html)
* [STEMgraph: GNU Make: Using make as a Test Runner](https://github.com/STEMgraph/960cf9b4-6321-433d-a08d-9aacffccd4e2)

## Tasks

### Task 1: A library, a program and two unit tests

```bash
mkdir -p ~/cmake-ctest && cd ~/cmake-ctest
mkdir -p src tests
```

```c++
// file: src/numbers.hpp
#pragma once

namespace numbers {

// Greatest common divisor of two non-negative numbers.
unsigned gcd(unsigned a, unsigned b);

// True if n is a prime number.
bool is_prime(unsigned n);

}  // namespace numbers
```

```c++
// file: src/numbers.cpp
#include "numbers.hpp"

namespace numbers {

unsigned gcd(unsigned a, unsigned b) {
    while (b != 0) {
        unsigned r = a % b;
        a = b;
        b = r;
    }
    return a;
}

bool is_prime(unsigned n) {
    if (n < 2) return false;
    for (unsigned d = 2; d * d <= n; ++d)
        if (n % d == 0) return false;
    return true;
}

}  // namespace numbers
```

```c++
// file: src/main.cpp
#include <cstdlib>
#include <iostream>

#include "numbers.hpp"

int main(int argc, char *argv[]) {
    if (argc != 3) {
        std::cerr << "usage: " << argv[0] << " A B" << std::endl;
        return 2;
    }
    unsigned a = std::strtoul(argv[1], nullptr, 10);
    unsigned b = std::strtoul(argv[2], nullptr, 10);
    std::cout << "gcd = " << numbers::gcd(a, b) << std::endl;
    return 0;
}
```

The tests need no framework. A small header counts the failed checks, and each test program returns `0` if there was none and `1` otherwise:

```c++
// file: tests/check.hpp
#pragma once

#include <iostream>

// A minimal test helper: report the failed condition and remember it.
static int failures = 0;

#define CHECK(cond)                                                   \
    do {                                                              \
        if (!(cond)) {                                                \
            std::cerr << __FILE__ << ":" << __LINE__                  \
                      << ": CHECK failed: " #cond << std::endl;       \
            ++failures;                                               \
        }                                                             \
    } while (0)
```

```c++
// file: tests/test_gcd.cpp
#include "check.hpp"
#include "numbers.hpp"

int main() {
    CHECK(numbers::gcd(12, 18) == 6);
    CHECK(numbers::gcd(7, 13) == 1);
    CHECK(numbers::gcd(0, 5) == 5);
    CHECK(numbers::gcd(5, 0) == 5);
    return failures == 0 ? 0 : 1;
}
```

```c++
// file: tests/test_prime.cpp
#include "check.hpp"
#include "numbers.hpp"

int main() {
    CHECK(!numbers::is_prime(0));
    CHECK(!numbers::is_prime(1));
    CHECK(numbers::is_prime(2));
    CHECK(numbers::is_prime(97));
    CHECK(!numbers::is_prime(91));
    return failures == 0 ? 0 : 1;
}
```

Now the build description. The tests are registered in their own directory:

```cmake
# file: tests/CMakeLists.txt
add_executable(test_gcd test_gcd.cpp)
target_link_libraries(test_gcd PRIVATE numbers)
add_test(NAME gcd COMMAND test_gcd)

add_executable(test_prime test_prime.cpp)
target_link_libraries(test_prime PRIVATE numbers)
add_test(NAME prime COMMAND test_prime)

# The command line program is a test subject as well.
add_test(NAME cli_result COMMAND app 12 18)
set_tests_properties(cli_result PROPERTIES PASS_REGULAR_EXPRESSION "gcd = 6")

add_test(NAME cli_without_arguments COMMAND app)
set_tests_properties(cli_without_arguments PROPERTIES WILL_FAIL TRUE)
```

```cmake
# file: CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(CTestDemo VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(numbers src/numbers.cpp)
target_include_directories(numbers PUBLIC src)

add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE numbers)

include(CTest)
if(BUILD_TESTING)
    add_subdirectory(tests)
endif()
```

Configure, build, and run the tests from the **build directory**:

```bash
cmake -S . -B build
cmake --build build
cd build
ctest
ls
cd ..
```

`ctest` lists four tests and reports `100% tests passed`. The configure step wrote the list of tests into `build/tests/CTestTestfile.cmake`, `ctest` reads these files. `ctest -N` shows the registered tests without running them.

Note the two tests of the program in `tests/CMakeLists.txt`. `PASS_REGULAR_EXPRESSION` replaces the exit-code rule: the test passes if the output matches the pattern. `WILL_FAIL` inverts the rule: the program called without arguments must fail (it returns `2`), so the test passes. What happens if you remove `WILL_FAIL` from the second test?

### Task 2: A failing test

Introduce a bug on purpose. In `src/numbers.cpp` change `if (n < 2) return false;` to `if (n < 1) return false;`, so that `is_prime(1)` becomes true. Rebuild and run the tests:

```bash
cmake --build build
cd build
ctest
ctest --output-on-failure
ctest -R prime -V
cd ..
```

Plain `ctest` only says `2 - prime (Failed)`. With `--output-on-failure` it prints what the failed test wrote, here the line `test_prime.cpp:6: CHECK failed: !numbers::is_prime(1)`. `-R` selects tests by a regular expression on the name, `-V` shows the complete command line and output of every selected test. The failed test can be repeated alone: `ctest --rerun-failed --output-on-failure`. Keep the bug in for the next task.

### Task 3: CTest does not build

Fix the bug in `src/numbers.cpp` again, and run the tests **without building**:

```bash
cd build
ctest
cd ..
```

The test still fails: `ctest` runs the old `test_prime` that is still in the build directory. In a project with many tests this is a classic source of confusion (a green test that was never rebuilt is just as bad). Build first, then test:

```bash
cmake --build build
(cd build && ctest)
```

Let the build system do the two steps in the right order: append a custom target to the `if(BUILD_TESTING)` block of the top-level `CMakeLists.txt`.

```cmake
    # "make check" builds everything first and then runs the tests.
    add_custom_target(check
        COMMAND ${CMAKE_CTEST_COMMAND} --output-on-failure
        DEPENDS app test_gcd test_prime)
```

The `if` block now reads: `add_subdirectory(tests)`, then the `add_custom_target(check ...)`, then `endif()`. Reconfigure and run `cmake --build build --target check`. Break the library once more and try again: this time the library and the tests are rebuilt before `ctest` runs. (The built-in target `test`, `make test`, does *not* do that.) Repair the library afterwards.

### Task 4: Labels, timeouts and parallel runs

Append these lines to `tests/CMakeLists.txt`:

```cmake
set_tests_properties(gcd prime PROPERTIES LABELS unit)
set_tests_properties(cli_result cli_without_arguments PROPERTIES LABELS cli)

add_test(NAME slow COMMAND sleep 3)
set_tests_properties(slow PROPERTIES TIMEOUT 1 LABELS slow)
```

```bash
cmake --build build
cd build
ctest -L unit
ctest -L cli
ctest -LE slow
ctest -j4
cd ..
```

`-L` selects tests by label, `-LE` excludes them. The test `slow` calls `sleep 3` but may run for one second: CTest stops it and reports `5 - slow (Timeout)`. A test that can hang must have a `TIMEOUT`, otherwise it blocks the whole run (and a continuous integration machine with it). With `-j4` independent tests run in parallel, the summary at the end shows how much time each label needed. Because of the timeout `ctest` exits with a non-zero status. Check with `echo $?` directly after a run, this is the value a script or a CI job sees. Then remove the three `slow` lines again.

### Task 5: Switching tests off

```bash
cmake -S . -B build-nt -DBUILD_TESTING=OFF
cmake --build build-nt
ls build-nt
```

`include(CTest)` created the option `BUILD_TESTING`. With `OFF` the `if(BUILD_TESTING)` block is skipped: no test is compiled, no `tests` directory appears in the build directory, and someone who only wants to install your library is not forced to build your tests. Clean up with `rm -r build build-nt`.

## Questions

* When does CTest consider a test passed, and what do `WILL_FAIL` and `PASS_REGULAR_EXPRESSION` change about that?
* In which directory do you start `ctest`, and where does it find the list of tests?
* Why does `ctest` not notice a changed source file, and how does the target `check` solve this?
* What is the difference between `enable_testing()` and `include(CTest)`?
* How do you run only the tests whose name contains `cli`, only the tests with the label `unit`, and only the ones that failed last time?
* Why should every test that might hang have a `TIMEOUT`?
* What is the exit status of `ctest` if one test fails, and why is it important for automation?

## Advice

Keep tests small and independent, one executable or command per behavior, so that a failure names the problem. Let the test code return a clear exit status and print the failed condition to `stderr`, then `--output-on-failure` is all you need to read. Always give a test its own `TIMEOUT` if it waits for anything. Put the tests behind `BUILD_TESTING` and make your own `check` target, so that the habit "build, then test" is a single command. When you later add a framework such as Catch2 or GoogleTest, the connection to CTest stays the same: each test is still a command that returns an exit status.
