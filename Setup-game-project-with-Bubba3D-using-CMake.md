Prerequisites
-------------
* Git with support for submodules

Steps
-----
Create a git-repository for the game.

```bash
mkdir awesome-bubba-game
cd awesome-bubba-game
git init
```

Import Bubba-3D into the repository.
```bash
git submodule add git@github.com:Bubbers/Bubba-3D
git submodule init
git submodule update
```

Specify the version of Bubba-3D you want to use (not necessary if you want the latest version from commit).
```bash
cd Bubba-3D
git checkout <desired commit/branch from the Bubba-3D repository>
make install
cd ..
```

Create the project structure.
```bash
mkdir src
touch src/main.cpp
echo "int main( int argc, char *argv[] ) { return 0 }" >> src/main.cpp
```

Create a CMakeLists.txt file for the game with the following.
```CMake
cmake_minimum_required(<cmake version>)
PROJECT(<awesome-bubba-game>)
set(LIBRARY_OUTPUT_PATH "${PROJECT_SOURCE_DIR}/build")
set(OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/build")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${PROJECT_SOURCE_DIR}/build")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -DGLEW_STATIC")

add_subdirectory(Bubba-3D)

set(GAME_SOURCE_FILES src/main.cpp)
set(EXECUTABLE_NAME AwesomeBubbaGame)
add_executable(${EXECUTABLE_NAME} ${GAME_SOURCE_FILES})

target_link_libraries(${EXECUTABLE_NAME} LINK_PUBLIC Bubba3D)
```

Make the setup commit.

```bash
git add -p
git commit -m "Setup of my totally awesome Bubba-3D game!"
```