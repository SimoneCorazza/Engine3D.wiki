There are mainly two classes: [`RenderingEngine`](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/RenderingEngine.hpp) and [`Camera`](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/Camera.hpp), the other classes are post-process shaders and parameters for them.

## In the Camera class

The `Camera` contains the list of post-process effects to be applied and the creation and destruction of the *frame buffer*. 
The frame buffer is composed of two `GL_COLOR_ATTACHMENT` linked to two different textures, this is was done to render many post-process effects.
The **Ping-Pong** technique does so by rendering a post-effect on the first texture buffer, then move on to render the other texture buffer using the previous texture as parameter and so on for the rest of the list.

## In the RenderingEngine class

`RenderingEngine` does nothing more than render the scene on the frame buffer using one of the two textures provided by the `Camera` class using the `changePostProcessRenderTexture` method. Then in the application of the post-process effects apply the Ping-Pong technique explained above. Once the post-process effects have been applied they return to the screen buffer frame and render the resulting texture (after applying the post-process effects using a special shader that does nothing but render the texture as it is). During the application of post-process effects it is necessary to disable the depth test (`glDisable (GL_DEPTH_TEST)`) otherwise in the process of processing the post-process effects it would overwrite the texture of the depth buffer, losing the data of the rendered scene.

## PostProcessShaders

[`PostProcessShader`](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/PostProcessShader.hpp) is an abstract class that every post process shader class must inherit from. `PostProcessShader` superclass handles:

1. The vertex shader, but you can use another if desired, even if you have to pay attention to the fact that the draw call is in the base class
2. The draw call (the buffer used is stored in the RenderingEngine class)
3. The sampler variables for the depth buffer and for the rendering texture

In order to reach the 2nd and 3rd points, the class therefore requires two things from the derived class:

* If the subclass derives the `LoadIDVar` method that it must call the base method using `PostProcessShader::LoadIDVar()`
* The fragment shader must have at least one of the following samplers:
    - *renderedTex* which will contain the rendered texture of the scene (with possible application of other post-process shader)
    - *depthTex* which will contain the texture of the depth of the rendered scene

The following operations are delegated to the derived class:

* Setting any variables on the fragment shader overriding the LoadIDVar method (NOTE: remember to call the `LoadIDVar` method of the base class).
* Setting parameters in the shader for the draw call by inheriting the `SetShaderParams` method that takes as an argument.
 
**NOTE**: This class performs checks on requests in Debug mode