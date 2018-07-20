The skybox is the background of the scene.

## How it is made

As everything on screen the skybox must have a mesh. There are two kind of choices:

* A sphere
* A cube

Although these mesh must have its faces normals inverted because the [face culling](https://www.khronos.org/opengl/wiki/Face_Culling) is enabled.
In these case was choose a cube mesh because is simpler to make, although a sphere can improve the quality of the skybox.

## UV mapping

The main problem with the skybox is to map the texture to the vertexes of the mesh.

[[/images/skybox.png]]

A naive solution can be mapping each face to the cube. But in this way on the edges of the box we can see some noise caused by the texture filters that take in account textel outside the given coordinates.

To solve this issue:

1. Remove filters and show a texture with a bad quality
2. Stretch the cube images to prevent 
3. Put the textures in separate files. This solution does not perform well in this rendering engine because it does not provide the usage of multiple texture for a single mesh, this means that you need to render 6 different meshes, one for each face.
4. Use the [**cubemap**](https://www.khronos.org/opengl/wiki/Cubemap_Texture) texture of OpenGL

It was chosen the 4th solution for its simplicity and performance.

### Cubemap access

The cubemap texture can be accessed by a shader simply by a 3D normalized vector.

### Cobemap Quality

To enable interpolation between the textel of the different faces:

```C
glEnable(GL_TEXTURE_CUBE_MAP_SEAMLESS)
```