## Summary of common useful utilities
* [GDB](https://github.com/Bardo91/GLHL/wiki/Utilities#GDB): gcc debugger
* x11vnc: remote desktop


### GDB
GDB is the GNU project Debugger. It's very useful to get information about application's executions. To use GDB just type:

     gdb [appname] -args [arg1] ... [argn]

Once inside GDB there are several [commands](http://www.yolinux.com/TUTORIALS/GDB-Commands.html). These are the basics:
* **run**: start program execution
* **break**: this command is used to add breakpoints to the application. Template: `break [filename]:[linenumber]` Example: `break main.cpp:23`

### x11vnc

666 TODO