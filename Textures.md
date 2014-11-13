Textures are a very common entity used in OpenGL. The can be loaded from the resource system but also can be created at runtime. We use both methods, the first one to load the input images and the second one to store the results of the image processing. 

At first case, we use SOIL library to load images from the file systems. Afterwards we send it to the GPu, treat it  and finally take it form the GPU to store it again into the file system.

Loading an image into a texture with soil is very simple (There are several methods and parameters provided by the library, but the simplest and more common way is the following):

* unsigned int **SOIL_load_OGL_texture** ( const char *filename, int force_channels, unsigned int reuse_texture_ID, unsigned int flags );

This is an example of it's use:

    `SOIL_load_OGL_texture( "blablaName.jpeg", SOIL_LOAD_AUTO, SOIL_CREATE_NEW_ID, SOIL_FLAG_MIPMAPS | SOIL_FLAG_INVERT_Y | SOIL_FLAG_NTSC_SAFE_RGB | SOIL_FLAG_COMPRESS_TO_DXT); `

