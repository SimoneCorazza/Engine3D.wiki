[```ModelShader```](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/ModelShader.hpp) is an abstract class made to represent a generic interface for a shader that render a model.

Abstract method that an abstract class should implement:
* ```ModelShader::SetSceneLights``` Sets the lights source of the scene
* ```ModelShader::SetAmbientLight``` Sets the ambient light for the shader
* ```ModelShader::SetMaterial``` Sets the parameters of the material
* ```ModelShader::SetCameraParameters``` Sets the matrix of the camera
* ```ModelShader::SetObjectParameters``` Sets the actors parameters (model matrix and other parameters chosen by the shader)

Method used to get the id of buffers are:
* ```ModelShader::getIDVertecesCoords``` 
* ```ModelShader::getIDVertecesUVs```
* ```ModelShader::getIDVertecesNormals```