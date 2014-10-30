# Variables in GLSL
There are several keywords related to variable's types in Shading Language. Here is one of possible classifications:
* Shader "Communication" variables: These variable types are used to pass information from OpenGL to shaders
    * **uniform**: an uniform variable is a value that is unique per primitive (It's value cant be change between _glBegin _and _glEnd_). These variables can be read but not written in both shaders (vertex and fragment)
    * **attributes**: these variables contains vertex data and can be updated at anytime. Attributes only can be read (but not written) in vertex shader.
    * **varying**: these variables store interpolations between vertex data and can be access in the fragment shader. Hence it's a kind of communication between vertex and fragment shaders.