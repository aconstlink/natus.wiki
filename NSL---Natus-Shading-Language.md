(This is already obsolete!)

If multiple platforms and graphics APIs are involved, some instance need to build bridges between those components. The natus shading language will do exactly that. It transforms nsl code to shader code understandable by the target API.

At the moment, nsl is a replacement engine. This means that you still need to write small pieces of specific graphics API shaders which are taken and be replaced during code generation. But the amount API specific code needed to be written is very small and all in all, shader code is very dense and reduced to core code. The language is already steering towards a standalone language. But right now, little API specific code snippets need to be written.

nsl allows you to write libraries also. A library contains reusable code and if loaded as a module into the nsl engine, the code can be access in any shader. A shader is a specific graphics pipeline program like a vertex or pixel shader that allows to control particular stages in the graphics pipeline.

## Shaders

Shaders control how a graphics pipeline stage behaves. nsl shaders reduce the amount of code you need to write across different graphics apis. 

```glsl
config myconfig
{
    vertex_shader
    {
        mat4 proj : projection ;
        mat4 view : view ;

        in vec3 pos : position ;
        in vec2 tx : texcoord0 ;

        out vec2 tex0 ;

        out vec4 pos : position ;
        out vec4 tx : texcoord ;

        shader glsl
        {
            void main()
            {
                out.tex0 = in.tx ;
                out.pos = proj * view * vec4( in.pos, 1.0 ) ;
            }
        }

        shader hlsl
        {
            void main()
            {
                out.tex0 = in.tx ;
                out.pos = mul( in.pos, view ) ;
                out.pos = mul( out.pos, proj ) ;
            }
        }
    }

    pixel_shader
    {
        tex2d some_texture ;

        in vec2 tex0 ;
        out vec4 color : color ;

        shader glsl
        {
            void main()
            {
                out.color = texture( some_texture, in.tex0 ) ;
                out.color.x = nsl.math.pulse( 0.4, 0.6, in.tex0.x ) ;
            }
        }
    }
}
```

## Blocks

In a shader, there are two blocks. 
A `config` block is wrapping shaders and allows to define variables for a shader to be used during program execution.
A shader block is determining the particular shader stage program and need to be named accordingly. A `vertex_shader` determines a vertex program and a `pixel_shader` block determines the pixel/fragment program.

At the moment, only vertex and pixel shaders are supported.

## Variables

A shaders allows to define a variables origin via a **flow qualifier**. A variable can have no flow qualifier which means it is a variable coming from outside the shader but can also have a default value. Similar to a uniform variable in glsl but more similar to a global variable in hlsl.

Thinking from a pipeline perspective, think of data flowing through each of the pipeline stages, i.e. vertex shader, geometry shader, pixel shader. Each stage can have inputs and outputs. Inputs define data coming from the previous stage. Outputs define data going out of a stage and defining the input into the next stage. 

In nsl, this is done using the `in`/`out` qualifiers. A variable is determined to be an attribute into the shader using the `in` flow qualifier. And it is determined as a output variable using the `out` flow qualifier. 

A **binding** controls more of the behavior of a variable. The are general bindings like projection for the projection matrix, view for the view matrix. Inputs and outputs also have special bindings. `position`, `texcoord[n]`, `color[n]`. Rendering to multiple outputs (MRT) outputs are marked with the `color[n]` bindings.

# Libraries

A library defines reusable shader code fragments. At the moment, these need to be written API specific. 

A library looks like the following where the functions are defined API specific.
```glsl
library math
{
    float pi = 3.141592 ;

    shader glsl
    {
        float pulse( float a, float b, float x ) 
        {
            return step( a, x ) - step( b, x ) ;
        }
    }

    shader hlsl
    {
        float pulse( float a, float b, float x )
        {
            return step( a, x ) - step( b, x ) ;
        }
    }
}
```

If the function name and signature of the API specific functions are identical, shaders can be written more dense like this.
```glsl
library math
{
    float pi = 3.141592 ;

    shader glsl hlsl
    {
        float pulse( float a, float b, float x ) 
        {
            return step( a, x ) - step( b, x ) ;
        }
    }
}
```

If loaded in the runtime, the function and variable can be accessed anywhere in any shader using the `nsl` prefix. For example, the following functions are access like this

`nsl.math.pulse( 0.4, 0.6, x * nsl.math.pi ) ; // where x is the input, see shader example above`
