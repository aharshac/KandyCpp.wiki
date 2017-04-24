## Write project source
Write the source **(*.cpp)** files in the `/src` folder.

&nbsp;

## Generate [**Makefile**](https://en.wikipedia.org/wiki/Makefile) from the **CMakeLists.txt**
This will generate a **Makefile** that contains all the OS-specific commands required to build 
a project.    
Open a terminal window in the project root directory and type the following command.    
`cmake -G "Unix Makefiles"`

&nbsp;

## Build project
This will build the source into executable files.    
Type the following command in a terminal window in the *project root* directory.    
`make`

&nbsp;

## Run executable(s)
Type the following command in a terminal window in the *project root* directory.    
**<EXEC_NAME>** is the name of a generated (built) file.    
`./bin/<EXEC_NAME>`    

