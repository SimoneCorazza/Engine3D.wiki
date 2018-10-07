A material is a set of proprieties used to represent a mesh.

A material is represented by its class [`Material`](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/Material.hpp)

## Composition

A material is composed by:

* A [`ModelShader`](https://en.wikipedia.org/wiki/Model-Shader) that define the appearance of a mesh
* A `Texture2D` that can be used by the shader
* Then there are various light options 