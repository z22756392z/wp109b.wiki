Window OpenGL header files only go up to OpenGL 1.1 which is kind of first version of OpenGL.

So since on Window, we need a way to get all of the OpenGL functions if we want to use any thing newer than OpenGL 1.1 function.

As mention before, OpenGL function is not something that we download.

It is in our graphics drivers the function is implemented in our GPU.

So we need to get into driver pull out the functions and call them.

What we basically need to do is get the function declarations and then link against the functions.

So we need to access the driver Dill files and just retrieve function pointers to the functions inside those librarys.

And the number of functions that pass OpenGl 1.1 are LOT of.

And if we do it manually there're some problem.

First of all, it would not be cross-platform. Like in order to pull out function from that we need to use some win32 API calls,  load library and load function points and all that.  It is going to be Window only. Secondly, if there are like thousand functions or something like that we need to go through all manually and write code for that. And that's an terrible idea.

So we gonna use another library.

what this library actually do is really straightforward.

Basically all it does is it provides the OpenGL API specification kind of function declarations and symbol declarations and  constants and that stuff for us in the header file and then the kind of behind-the-scenes file, the Cpp file, the actual implementation of the library identifies what graphics drivers we're using finds the appropriate DLL files and then loads all the function pointers.  They just access the function that are already on our computer in binary form.

And there are few libraries that can do this for us.

And the one going to use is glue

