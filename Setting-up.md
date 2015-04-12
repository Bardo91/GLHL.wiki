There are a few examples inside test folder that shows how are project configured. But here is an extended description of the dependencies and the configuration in box linux and windows projects:

## Dependencies
In both, Windows and Linux, there are the sames dependencies; basically [GLEW](http://glew.sourceforge.net/) and [SOIL](http://www.lonesock.net/soil.html) libraries.
### Windows
**GLEW** Download it from http://glew.sourceforge.net/ and create a system variable called GLEW_DIR pointing to root folder (where sources are located)

**SOIL** in case of SOIL, firstly, you need to download the header and the binaries from the [official website](http://www.lonesock.net/soil.html). Afterwards, create a system variable called SOIL_DIR with the soil's directory path.

### Linux
**GLEW** need to be downloaded from the repositories if you don't have it. So the first step is to open a terminal an call:

`sudo apt-get install libglew-dev`

This line will download the proper headers and binaries to use it with GLHL.

**SOIL**, SOIL need to be downloaded also. To do that, type in a terminal:

`sudo apt-get install libsoil-dev`

Now the system is ready to use GLHL.

## Configure compilation
### Windows (Visual Studio)

### Linux (makefile)


