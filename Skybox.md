The skybox is the background of a 3D scene.

## How it is made

We can only render meshes on screen, the skybox is no exception. There are two kind of choices:

* A sphere
* A cube

In these case was choose a cube mesh because is simpler to make, although a sphere can improve the quality of the skybox.

**NOTE** The skybox mesh must have its faces normals inverted because the [face culling](https://www.khronos.org/opengl/wiki/Face_Culling) is enabled.

## UV mapping

The main problem with the skybox is to map the texture to the vertexes of the mesh.

[[/images/skybox.png]]

A naive solution can be mapping each face to the cube. But in this way on the edges of the box we can see some noise caused by the texture filters that take in account textel outside the given coordinates.

To solve this issue:

1. Don't use filters and show a texture with a bad quality
2. Edit the texture stretching the borders of the cube's faces, so the filters when they sample the texture they cannot exit the border 
3. Put the textures in separate files. This solution does not perform well in this rendering engine because it does not provide the usage of multiple texture for a single mesh, this means that you need to render 6 different meshes, one for each face.
4. Use the [**cubemap**](https://www.khronos.org/opengl/wiki/Cubemap_Texture) texture of OpenGL

It was chosen the 4th solution for its simplicity and performance.

### Cubemap

The [cubemap](https://learnopengl.com/Advanced-OpenGL/Cubemaps) can store a cubic texture (formed by 6 textures). The cubemap is like a normal texture with the only exception that it works with 3 coordinates. You can imagine that when you get a textel from a cubemap you trace a ray from the center of the cube that end in one face of the cube, the textel that is hit by the ray is the textel to show.

The given coordinates are normalized by OpenGL so you don't need to worry about it. In fact in the engine the vertexes of the mesh are directly passed as UV coordinates.

By default there is no interpolation between the different faces of the cubemap, to enable it increasing the quality tou can use:

```C
glEnable(GL_TEXTURE_CUBE_MAP_SEAMLESS)
```

#### Extra

It would be a shame is a cubemap is only used for skyboxes, in fact they are really useful in reflection as written at the bottom of [this article](https://learnopengl.com/Advanced-OpenGL/Cubemaps).