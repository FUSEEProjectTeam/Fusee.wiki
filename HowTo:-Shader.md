For the visualization you need a Pixel Shader and a Vertex Shader. Programm the shaders in a String.

> Sampleshader:
> //Vertexshader
> protected string Vs = @"
> #version 120

> /* Copies incoming vertex color without change.
> _* Applies the transformation matrix to vertex position.
> */

> attribute vec2 fuUV;

> attribute vec4 fuColor;
> attribute vec3 fuVertex;
> attribute vec3 fuNormal;
>            
>         
> varying vec4 vColor;
> varying vec3 vNormal;
> varying vec2 vUV;
>        
> uniform mat4 FUSEE_MVP;
> uniform mat4 FUSEE_ITMV;

> void main()
> {
> vUV = fuUV;
> gl_Position = FUSEE_MVP * vec4(fuVertex, 1.0);
> vNormal = mat3(FUSEE_ITMV) * fuNormal;
> }";
