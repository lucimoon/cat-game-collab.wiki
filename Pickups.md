The `Pickup` class is a type of `Interactable` used to create `GameObjects` that can be held in the Player's mouth and carried around.

![2021-09-04-pickup-mouse](https://user-images.githubusercontent.com/75653211/139596369-81627b1b-f369-4ed5-a9bf-6d4942676ea6.gif)

## How To Create a New Pickup

* Add the `Pickup` class to your `GameObject` in the scene.
* Attach a `SphereCollider` to the `GameObject`
  * Set a `radius` of `1` to start. Adjust to make it easy for the player to interact with the `Pickup`.
  * Check the `Is Trigger` checkbox.
* An `InteractableUI` component will be added to your `GameObject`
  * Set the `InteractionTipText`.
  * Select `UseMouth` for `InteractionType`.
* Drag the `GameObject` into the `Assets/Prefabs/Interactables/Pickups` to create a `prefab`.

## Implementation

Sequence Diagram (2021-10-30)

![Screen Shot 2021-10-30 at 4 27 30 PM](https://user-images.githubusercontent.com/75653211/139561128-20d5f9d9-e6c6-48c0-aaa6-49910dad4ec8.png)

When the `PlayerController` calls `HandleInteraction`, it now passes a `Transform` that represents where a pickup should attach to the mouth. If we end up needing more attachment points for Interactions, we can either add more arguments or pass a `Dictionary` instead.

The `Interactable` class now has an `overloaded` method for `MouthInteraction`, meaning there is more than one function of the same name but with a different argument signature. The two signatures are:

* `HandleInteraction()`
* `HandleInteraction(Transform? attachmentPoint)`

C# will select the right function to use based on what arguments you pass along.

Each instance of the `Pickup` class keeps track of whether or not it's currently being held. If it isn't, it parents itself to the given attachment point and disables gravity/enables Kinematics on it's `Rigidbody` since it's now being controlled programmatically. If it is being held, it does the inverse of this to allow it to fall naturally to the ground.

Finally, it overrides the animation selected by the `Interactable` class. This is so that we may play a different `PlayerAnimation` (None) when the item is dropped than when it's picked up (Eat).