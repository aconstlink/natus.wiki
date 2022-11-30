Natus performs rendering in parallel. This means, when starting a new window in the application layer, a new thread is spawned which carries and executes all platform graphics api rendering calls. Shared objects, described below, exchange data between the threads and need to be accessed only while on frame sync in the app class.

## Shader Objects
Shader objects carry shader sets and vertex in-/output attribute bindings. Shader sets are used to store platform shaders. Vertex input attributes allow to bind vertex input variables/attributes to vertex buffer layout defined attributes carried by geometry objects.

## Geometry Objects
Geometry objects allow to present geometric data to the rendering pipeline by providing a vertex buffer and optionally an index buffer. Furthermore does it connect the pair of vertex/index buffers with a primitive type. 

**Vertex buffers** store the raw geometry data (the vertices) along with a vertex layout which specifies the stored data a bit more. The layout is also used to connect the shader inputs to the vertexs' data, i.e. position, color, texcoord, ... .

**Index buffers** store indices which describe how the data in the vertex buffer, the vertices, connect each other. 

## Array Objects / Data Buffer
Array objects allows to allocate and present random vec4 data to a shader. Most often array objects are used in techniques like *vertex pulling* for pulling vertex data out of a buffer while rendering any geometry. Array objects are very versatile and allow for big time flexibility which takes away the hassle to bind everything as vertex input data (vertex attributes) if even possible.

- Create array objects
- Update array objects data
- Copy array objects
- Platform Internals
  - TBO OpenGL 4.0
  - Buffer Direct3D 11
  - 2d Texture OpenGLes 3.1

## Streamout/Transform Feedback
Streamout objects are used to capture data out of the rendering pipeline. Streamout objects can be used for simulation purposes where there could be one simulation loop feeding back the streamed out data into the shader (feedback loop) while reading the streamed out data in another rendering shader for displaying the simulation results. Internally a double buffered storage solution is maintained so the user can safely write into a streamout object while reading from it.

The streamout objects can be used in three ways. 

- **First** the streamout object can be used as for streamout/capture the data itself.

- **Second** the streamout object can be bound as a vertex input buffer which allows for a systematic/consistent feedback loop.  

- **Third** the streamout object can be bound like to an array object in the shader. So the data looks like an array object in the shader but effectively is fed from the streamout objects computation results. This allows for a very flexible rendering strategy.  

Further more:

- Create streamout object
- Render to streamout object
- Bind streamout object as vertex buffer
- Bind streamout object as data buffer
- Platform Internals

## State Objects
State objects allow to change the render pipeline rendering states like viewport, blending, color and depth settings and more.
At the moment, state objects need to be explicitly created by the user. This may be inconvenient in the usage, so this might change in the future, where state sets may be passed directly while rendering.

## Render Objects
A Render object connects data to be rendered. This objects hold geometry to shader links. 