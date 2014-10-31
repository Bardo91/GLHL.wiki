* Using OpenGL GLSL 2.0, as is mentioned in the language specifications, the version of the shader must be 100
* Las keyword que existen ahora son (Revisar tutorial anterior):
**attribute const uniform varying
break continue do for while
if else
in out inout
float int void bool true false
lowp mediump highp precision invariant
discard return
mat2 mat3 mat4
vec2 vec3 vec4 ivec2 ivec3 ivec4 bvec2 bvec3 bvec4
sampler2D samplerCube
struct**

* built-in variables start with gl_ (please do not define new variables with this prefix)
* Samplers can only be declared as uniforms or as function parameters
* Structures can not be nested or embedded.


