As stated earlier, [**git**](https://en.wikipedia.org/wiki/Git) will be used for version control.    
[**CMake**](https://en.wikipedia.org/wiki/CMake) will be used for build automation.

&nbsp;

## Project directory structure
Create a new directory for your project. We will call this directory as **project root**.   
Make the following subdirectories.

| Directory  | Description               |
|------------|---------------------------|
| /          | project root              |
| /bin       | output                    |
| /lib       | *library dependencies*    |
| /src       | project source            |

&nbsp;

## Initialize project
Open a new terminal window in the *project root* directory and type the following commands.
1. Create a git repository.    
   `git init`

2. Initialize **Kandy C++ SMS library** as a git *submodule* at `/lib/kandy`.      
  `git submodule add https://github.com/aharshac/KandyCpp.git lib/kandy`

&nbsp;

## Create **CMakeLists.txt** file.   
   This is the config file input to the CMake build system for building software packages.

1. Add project info and file paths.    
   Replace **<PROJECT_NAME>** with your project's name.
```
cmake_minimum_required(VERSION 2.8)
set(CURL_MIN_VERSION "7.28.0")

#	Setting up project
project(<PROJECT_NAME>)
 
#	set c++ flags
set(CMAKE_CXX_FLAGS "-g -Wall -std=c++11")

#	set output directory
file(MAKE_DIRECTORY bin)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY bin)
```

2. Add depedency to **Kandy C++ SMS library**
```
add_subdirectory(lib/kandy)   
kandy_include_dependencies()
```
3. Add executables and link them with the library.    
   Do this for each source **(*.cpp)** file.   
   **<FILE_NAME>** is the name of a source **(*.cpp)** file, without file extension.
```
add_executable(<FILE_NAME> src/<FILE_NAME>.cpp)
target_link_libraries(<FILE_NAME> kandy)
```    

&nbsp;

## Updating **Kandy C++ SMS library** to the latest commit (version).
Type the following command in a terminal window in the *project root* directory.    
`git submodule update --recursive --remote`