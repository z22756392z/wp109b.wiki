Window OpenGL header files only go up to OpenGL 1.1 which is kind of first version of OpenGL.

So since on Window, we need a way to get all of the OpenGL functions if we want to use any thing newer than OpenGL 1.1 function.

As mention before, OpenGL function is not something that we download.

It is in our graphics drivers the function is implemented in our GPU.

So we need to get into driver pull out the functions and call them.

What we basically need to do is get the function declarations and then link against the functions as well.

So we need to access the driver Dill files and just retrieve function pointers to the functions inside those librarys.

And there are lot of function we need to 