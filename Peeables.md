The `Peeable` class is a type of `Interactable` used to create `GameObjects` that the Player can pee on.

![2021-09-04-litter-box](https://user-images.githubusercontent.com/75653211/141055313-6e3b3e17-5be5-4304-a934-3c1697ababc9.gif)

## How To Create a New Peeable

* Create your object
  * Add the `Peeable` class to your `GameObject` in the scene.
* Set a pee target
  * Create an empty `GameObject` as a child of your `Peeable` object.
  * Move this to the location where the Player should pee on the object.
  * Drag the pee target from the hierarchy into the `InteractionTarget` field in the Peeable script in the Inspector.
* Create the `Peeable`'s trigger zone
  * Attach a `SphereCollider` to the `GameObject`
  * Set a `radius` of `2` to start. Adjust to make it easy for the player to interact with the `Pickup`.
  * Check the `Is Trigger` checkbox.
* Interaction Setup
  * An `InteractableUI` component will be added to your `GameObject`
  * Set the `InteractionTipText`.
  * Select `UseBody` for `InteractionType`.
* Create a Prefab
  * Drag the `GameObject` into the `Assets/Prefabs/Interactables/Pickups` to create a `prefab`.