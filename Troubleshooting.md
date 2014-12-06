Common errors:
1. [**Can't connect to X server**](https://github.com/Bardo91/GLHL/wiki/Troubleshooting#cant-connect-to-x-server)




***
### **Can't connect to X server**:
Before any operation related with the graphic system, the process need to make a connection between the X server and itself. That's made using the function XOpenDisplay of Xlib. If the input argument ("Display") is NULL, the function will use the _enviromental variable_ **DISPLAY**. 
Type in the console `export DISPLAY=:0.0` and execute again the application. This will solve the trouble


### BLA BLA
