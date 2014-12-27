## Summary of common useful utilities
* [GDB](https://github.com/Bardo91/GLHL/wiki/Utilities#GDB): gcc debugger
* [x11vnc](https://github.com/Bardo91/GLHL/wiki/Utilities#x11vnc): remote desktop
* [CodeXL](https://github.com/Bardo91/GLHL/wiki/Utilities#codexl): GPU debugger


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
* **print** [variable]: print variable information
* **set print pretty on**: set expanded print

### [x11vnc](http://www.karlrunge.com/x11vnc/)
x11vnc allows one to view remotely and interact with real X displays (i.e. a display corresponding to a physical monitor, keyboard, and mouse) with any VNC viewer. To use it simply type in the console:
     `x11vnc`

There are many parameters and configuration that can be changed to customize the behavior of this operation, however is not the issue.

**Notes:**
* x11vnc does not start the X display. X's default display must be created previously using any application that interface with it (X, Xorg, xinit, xstart, startx...).
* By default x11vnc start the vncserver with the :0 display.
* If you decide to change the default display from :0 to another, take care about the new display's characteristics (These one must be suited to your GL application characteristics).

666 TODO: continue

### [CodeXL](http://developer.amd.com/tools-and-sdks/opencl-zone/codexl/)
AMD CodeXL is a comprehensive tool suite that enables developers to harness the benefits of AMD CPUs, GPUs and APUs. It includes powerful GPU debugging, comprehensive GPU and CPU profiling, and static OpenCL™ kernel analysis capabilities, enhancing accessibility for software developers to enter the era of heterogeneous computing. AMD CodeXL is available both as a Visual Studio® extension and a standalone user interface application for Windows® and Linux®.

666 TODO: continue