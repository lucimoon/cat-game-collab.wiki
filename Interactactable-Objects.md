Interactable Objects are non-scene objects in the environment that the Player can interact with. Why aren't they called interactive? Who knows? 

These objects can: 
* Trigger a reaction in NPCs (Reaction Loop)
* Be rendered non-active by interactions or be interacted with multiple times
* Make sounds
* Trigger specific Player animations
* Fulfill Player needs (Needs Loop)
* Satisfy Player (Sleep Loop)

# Game Object
* Interactable Controller (Script)
  * Interaction Tip: Canvas (such as `PressECanvas`)
  * Interaction Tip Text: What appears on interactive tip
  * Irritation Reaction List: This is where you set which NPCs will react if they see the interaction, with a positive or negative integer value. Positive is more annoyed, negative is less annoyed.