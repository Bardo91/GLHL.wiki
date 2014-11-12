Sometimes you don't need to display what you want to render, however yo want to process something and store it everywhere. For that reason framebuffers exists. They are usually used for creating new textures on real time, or other advanced Technics in videogames. In our case we use them to process images without been displayed for example in devices without screen. So OpenGl make a difference between window-system-provider framebuffers and application-created framebuffers

There are several ways of using framebuffers. Here we focus in using them with [textures]() to process or save them afterwards. As every OpenGl object there are a compound of functions to use them (with the typical gramma as glGen... glBind... etc...).

* 