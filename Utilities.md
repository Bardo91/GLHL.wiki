## Summary of common useful utilities
* [GDB](https://github.com/Bardo91/GLHL/wiki/Utilities#GDB): gcc debugger
* [x11vnc](https://github.com/Bardo91/GLHL/wiki/Utilities#x11vnc): remote desktop


### [GDB](http://www.gnu.org/software/gdb/)
GDB is the GNU project Debugger. It's very useful to get information about application's executions. To use GDB just type:

     gdb [appname] -args [arg1] ... [argn]

Once inside GDB there are several [commands](http://www.yolinux.com/TUTORIALS/GDB-Commands.html). These are the basic ones:
* **run**: start program execution
* **break**: this command is used to add breakpoints to the application. Template: `break [filename]:[linenumber]` Example: `break main.cpp:23`
* **quit**: Close gdb
* **info args**: List program command line arguments.
* **info locals**: List of local variables.
* **step** or **s**: Step to next line of code. Will step into a function.
* **next** or **n**: Execute next line of code. Will not enter functions.
* **where**: Shows current line number and which function you are in.

### [x11vnc](http://www.karlrunge.com/x11vnc/)

666 TODO