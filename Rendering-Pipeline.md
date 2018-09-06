The rendering pipeline is the sequence of operation that the rendering engine do to output the rendered scene.

A pipeline must be very well optimized.

# 1. Actor batching

In the first step of the rendering pipeline the main objective is to reduce the number of **context switch** when rendering the actors on the scene. A context switch happens when setting the attributes of the object to render.

## 1.1 Naive approach

To understand better this concept let's start to analyze the naive pipeline.

```
for each(Actor a in scene.actors) {
    setShader(a.shaderId)
    setTexture(a.textureId)
    glDrawArrays(GL_TRIANGLES, 0, a.numVertexes); // Rendering
}
```

In this case the pipeline sets the shader, its parameters and the texture for every actor. This means that for each actor there are many **context switch** so this pipeline is poorly optimized.

## 1.2 Optimized approach

To avoid all this context switch we can simply sort the actor collection of the scene in a way that minimize the number of context switch.

The sorting algorithm has a priority list:

1. Shader
2. Texture
3. Mesh

*The previous list is reads as*: sorts the actors for their shaders if the shaders is the same then it compare the texture if the texture is still the same compares the mesh.

Note that the sorting algorithms actually is not requeued to do a full sort of the actors but it can simply group in batches and sub-batches the actors that have the same shaders, texture and meshes.

## 1.3 Drawback

The main drawback is that the actors must be sorted. In this way if the actors are many this operation can become a bottleneck. To solve this problem we can sort the actors only if new actors where added/removed/edited in the scene, we can even use a different algorithm to gain more performance if the added actors are few (in this case insertion sort is used if few actors are added).

## 1.4 Abstraction

An abstraction for the shaders is needed. Thats why [```ModelShader```](https://github.com/SimoneCorazza/Engine3D/wiki/ModelShader) is used.

# 2. Cameras

Here we have the first loop that cycles through the cameras of the scene. Every following step is done for each camera.

# 3. Lights

In this rendering engine there aren't complex lightings (no shadows, ...), but we can avoid to consider the lights that are too far away from the *camera* or turned off.

# 4. Actor rendering

Finally here we can render the actors (the sorted array of the first step):

1. Check if the actor is in the frustum culling of the *camera*
2. Do the context switch if something has changed from the previous rendered actor (mesh, texture, shader).
3. Sets the parameters of the actor (model matrix and others specific parameters for the shader).

# 5. Post process

After the scene is rendered we can apply the [`post process`](https://github.com/SimoneCorazza/Engine3D/wiki/Post-Process) effects.