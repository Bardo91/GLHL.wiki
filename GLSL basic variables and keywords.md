# Variables in GLSL
There are several keywords related to variable's types in Shading Language. Here is one of possible classifications:
* Shader "Communication" variables: These variable types are used to pass information from OpenGL to shaders
    * **uniform**: an uniform variable is a value that is unique per primitive (It's value cant be change between _glBegin_ and _glEnd_ ). These variables can be read but not written in both shaders (vertex and fragment)
    * **attributes**: these variables contains vertex data and can be updated at anytime. Attributes only can be read (but not written) in vertex shader.
    * **varying**: these variables store interpolations between vertex data and can be access in the fragment shader. Hence it's a kind of communication between vertex and fragment shaders. These variables must be declarated in both vertex and fragment shader.

* Data types: GLSL has come c-like variable types
    * **float**, **int**, **bool**.
    * **vectors** (vec2, vec3, vec4, bvec2, ivec2...): These variables has c-like calls and [moreover language helps](http://www.lighthouse3d.com/tutorials/glsl-tutorial/data-types-and-variables).
    * **matrixes** (mat2, mat3 & mat4): similar to vector but with matrix types (Which are heavely used in OpenGL)
    * **samplers** (sampler1D, sampler2D, sampler3D, samplerCube...): Samplers are buffer arrays that are commonly used to store textures. However, in OpenGL GLSL only exists sampler2D and samplerCube.

* **Built-in variables**: there are several built-in that can be found in the [OpenGL Shading Language Specifications](https://www.opengl.org/registry/doc/GLSLangSpec.Full.1.20.8.pdf) (And are sumarized in the [OpenGL Wiki](https://www.opengl.org/wiki/Built-in_Variable_(GLSL))

* **structures**: It's also possible to declare structs using **struct** keyword and the behave as _c structures_

### Accessing attributes and uniforms with OpenGL
As mentioned previously attributes and uniforms are input variables from OpenGL to shaders. OpenGL provide a set of functions that allows the user to set the value of these variables.

**Accessing uniforms**: There are several ways of accessing uniform variables depend of it's type: To get the location of an uniform variable we need to call this function: _GLint glGetUniformLocation(GLuint program, const char *name);_ it returns an integer which represents that variable (Warning! If the variable is declared but not used neither have repercussions to an output, the compiler will ignore it and glGetUniformLocation will fail). Once we've got the location of the variable, it can be written using functions like:

* void glUniform1f(GLint location, GLfloat v0);
* void glUniform2f(GLint location, GLfloat v0, GLfloat v1);
* void glUniform3f(GLint location, GLfloat v0, GLfloat v1, GLfloat v2);
* void glUniform4f(GLint location, GLfloat v0, GLfloat v1, GLfloat v2, GLfloat v3);
* GLint glUniform{1,2,3,4}fv(GLint location, GLsizei count, GLfloat *v);
* GLint glUniformMatrix{2,3,4}fv(GLint location, GLsizei count, GLboolean transpose, GLfloat *v);

**Accessing attributes**: Attributes works similarly that uniforms. Firstly we need to get the location of the variable using: _GLint glGetAttribLocation(GLuint program,char *name);_ . Afterwards, it's possible to write into the variable using functions like:
* void glVertexAttrib1f(GLint location, GLfloat v0);
* void glVertexAttrib2f(GLint location, GLfloat v0, GLfloat v1);
* void glVertexAttrib3f(GLint location, GLfloat v0, GLfloat v1,GLfloat v2);
* void glVertexAttrib4f(GLint location, GLfloat v0, GLfloat v1,,GLfloat v2, GLfloat v3);
* GLint glVertexAttrib{1,2,3,4}fv(GLint location, GLfloat *v);

# Statements and Functions
* Statemens: GLSL has c-like statments as **if()...else**, **for(;;)**, **while()** & **do...while()** statements
* Functions: Functions in GLSL has also c-like structure. Functions can return any type but arrays using _return_ statement. Also, arguments can be inputs or outputs using **in** and **out** keyword or both using **inout** (By default are inputs if it's not specified).