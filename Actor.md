Borrowing this concept from the **Unreal Engine** an actor is simply an object that can be placed on a scene.
An actor is represented with a class [`Actor`](https://github.com/SimoneCorazza/Engine3D/blob/master/Engine3D/Actor.hpp).

## Composition

An actor is composed by:

* A [`Model`](https://github.com/SimoneCorazza/Engine3D/wiki/Model) that represents graphically the actor.
* A `glm::mat4` the **model matrix** that represent the actor position, scale and location on the scene.


## Personalization

The behavior of an actor can be changed by overriding the `Actor::Update()` method.