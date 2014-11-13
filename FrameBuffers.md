Sometimes you don't need to display what you want to render, however yo want to process something and store it everywhere. For that reason framebuffers exists. They are usually used for creating new textures on real time, or other advanced Technics in videogames. In our case we use them to process images without been displayed for example in devices without screen. So OpenGl make a difference between window-system-provider framebuffers and application-created framebuffers. By default, OpenGL use the first one. This section describe how application-created framebuffers can be used.

There are several ways of using framebuffers (Henceforth FB). Here we focus in using them with [textures]() to process or save them afterwards. As every OpenGl object there are a compound of functions to use them (with the typical gramma as glGen... glBind... etc...).

* void **glGenFrameBuffer**(sizei n, GLuin *frameBuffers): this function is used to create framebuffers. _n_ parameters tells OpenGL the number of FB to be created, and _frameBuffers_ is an array of framebuffers.
* void **glDeleteFrameBuffer**(sizei n, GLuin *frameBuffers): this function is used to delete existing framebuffers. _n_ parameters tells OpenGL the number of FB to be deleted, and _frameBuffers_ is an array of framebuffers.
* void **glBindFrameBuffer**(enum _target_, GLuint _frameBuffer_): This function bind the FB, this make OpenGL to do operations on it. _target_ can be one of  GL_DRAW_FRAMEBUFFER, GL_READ_FRAMEBUFFER, or GL_FRAMEBUFFER (to make framebuffer writable, readable or both writable and readable). The second parameter _frameBuffer_ is the ID of the framebuffer to be used.

Once the buffer is created and bound to the OpenGL state it's possible to attach a texture to be written on it. There are many method, we focus on two:

* void **glFramebufferTexture**(GLenum _target_, GLenum _attachment_, GLuint _texture_, GLint _level_): 
* void **glFramebufferTexture2D**(GLenum _target_, GLenum _attachment_, GLenum _textarget_, GLuint texture, GLint _level_): 

_Parameters_:

    - target: GL_DRAW_FRAMEBUFFER, GL_READ_FRAMEBUFFER, or GL_FRAMEBUFFER. GL_FRAMEBUFFER is equivalent to GL_DRAW_FRAMEBUFFER;
    - attachment: GL_COLOR_ATTACHMENTi, GL_DEPTH_ATTACHMENT, GL_STENCIL_ATTACHMENT or GL_DEPTH_STENCIL_ATTACHMMENT;
    - textarget: the type of texture to attatch, can be the face of a cube map;
    - texture: the texture name. If zero then the previously attached texture is detached;
    - level: the selected mipmap level;
    - layer: the selected layer.


Finally we need to specify to GL the attachment where we want to render to:

* void **glDrawBuffers**(GLsizei n, const GLenum * bufs); with n the number of attachments and bufs the desired attachments.

