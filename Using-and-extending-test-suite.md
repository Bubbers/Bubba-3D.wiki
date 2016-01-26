#Test-Suite
The test suite is built using the framework [Catch](https://github.com/philsquared/Catch).
For more information of how to write individual tests see their github page or check our current tests for inspiration.

Running test-suites
-------------------
The test is most easily run with the supplied makefile.
```bash
make tests
```
 
If you want a more verbose execution:
```bash
make testsX
```

Create a test-suite
-------------------
To create a new test-suite you need to change test/CMakeLists.txt.
Add the following anywhere before 'enable_testing()'

```CMake
set(YOUR_TEST_NAME   Your_Test_Executable_Name)

add_executable(${YOUR_TEST_NAME}   Your_Test.cpp)  #Creates an executable of your .cpp file
add_test(NAME Your_Test_Suite_Name   COMMAND ${YOUR_TEST_NAME}) #Marks the executable as a test-suite
target_include_directories (${YOUR_TEST_NAME} PUBLIC "${PROJECT_SOURCE_DIR}/lib") #Includes the catch framework into your .cpp
target_link_libraries(${YOUR_TEST_NAME} LINK_PUBLIC Bubba3D) #Links Bubba3D into your test executable
```

* YOUR_TEST_NAME - Only used internally by CMake
* Your_Test_Executable_Name - The name of the executable for running the test-suite
* Your_Test.cpp - The file defining all your tests
* Your_Test_Suite_Name - The name that will show up when running the catch framework

In Your_Test.cpp you must add 
```c++
#define CATCH_CONFIG_MAIN 
```
This will tell Catch to create an entry-point of the test-suite in that file. Only one is required per test-suite, so if you have several files in the suite only one of the can have that definition.


Extending a test-suite
----------------------
If you already have a test-suite and want to add more .cpp files with tests in them, you need to change test/CMakeLists.txt.

```CMake
add_executable(${YOUR_TEST_NAME}   Your_Test1.cpp Your_Test2.cpp) 
```
Note that only one of the .cpp files should have define CATCH_CONFIG_MAIN