A mesh is a set of vertexes combined together in faces (in this case triangles) to form a 3D shape.

A mesh is represented in this engine by the class [`Mesh`](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/Mesh.hpp).

## Composition

### Vertexes

Of corse a mesh is composed of vertexes arranged in triples to form a single face (triangle).

### UVs

UV are an additional info bounded for each vertex. They are coordinates (U and V, like x and y) that map the 3D model of the mesh into a 2D texture.

### Normals

From [Wikipedia](https://en.wikipedia.org/wiki/Normal_(geometry)):
>In the three-dimensional case a surface normal, or simply normal, to a surface at a point P is a vector that is perpendicular to the tangent plane to that surface at P

In this rendering engine normals are present for each vertex, this way is easier to make calculation but there is a duplication of data because for each face (3 vertexes) there is only one normal.

Thy are really useful in the for calculation of realistic lights.

## Loading

### From `.msh`

The mesh is an asset that can be made by external tools (eg. [Blender](www.blender.org)).

To load this asset you can save it as an `.obj` and then use the `EngineEditor` to convert it as a `.msh`. Be ware that not all the `.obj` feature are supported:

* Only triangular faces are supported
* UVs are required
* Normals are not required

This simple custom file format (`.msh`) was made to boost the loading performance.

### Created dynamically

There are some methods to create basic shapes at runtime:

* `Mesh::Sphere` create a sphere with custom radius and number of segments (the more the better the shape of the sphere)
* `Mesh::CubeInternal` create a box with it's normals pointed inside, useful for a [skybox](https://github.com/SimoneCorazza/Engine3D/wiki/Skybox)