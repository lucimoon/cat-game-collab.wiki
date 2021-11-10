This system allows the the player to be moved an optimal spot to interact with an object so the animation looks normal. In reference to the litter box, for example, since the player can press interact from outside of the litter box, this allows the player to be magically moved to the center of the litter box where they can pee and then turn around while they're kicking litter around.

![2021-09-04-litter-box](https://user-images.githubusercontent.com/75653211/141055313-6e3b3e17-5be5-4304-a934-3c1697ababc9.gif)

Sequence Diagram (2021-11-09)

![Screen Shot 2021-11-07 at 1 09 06 PM](https://user-images.githubusercontent.com/75653211/141053288-40c2044b-902e-4438-b853-7ff8e0019f1a.png)

## Direct Player Input

We capture the input from the player, then turn those values into a direction to move and a direction to face, stored as fields on the class . In every `Update` we both move and rotate the player to based on the values in those fields.

## Override Player Input

We set override values for a location to move to or to rotate towards. This will usually be done in some descendent of `Interactable`. In the `Update`, whenever those values are set we'll use them, instead of input from the player, to move 
and rotate the player.

On the diagram but not in this PR is disabling the player input at the beginning of this process and enable it at the end if we want to prevent the player from cancelling the interaction. I accidentally left it out, but it looks okay to me at the moment. Let me know what you think!

## Move/Rotate

We move and rotate the player towards the target. Whenever we have an override value, we check our distance to that location or the angle from our target rotation. When we've arrived, we clear the override values and leave it up to player input.