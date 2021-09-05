# Overview
_Game concept, genre, target audience, project scope, etc_

## Elevator Pitch

You are a cat, taking a nap in a sunbeam. There’s a sudden knock at the front door. Your human answers and lets the Mean One into your home. The Mean One glares at you, stinkily, and tries to touch you. To make matters worse, they drop their purse onto your crinkly mouse, Jeremy!  

They will stay the night again tonight. Just like every time they invade your home, they’ll lock you out of the bedroom and you’ll have to sleep on the couch! How will you save Jeremy (if she’s even still alive 😭)? How will you make sure the Mean One knows who’s in charge or better yet, never want to come over ever again?


# Gameplay
_Objectives, game progressions, in-game GUI, etc._

## Cut Scenes
Likely a sequence of stills to set up the game and consequences of winning or losing.

### Opening Sequence
* Cat and their human cuddling with hearts
* Human feeding the cat with hearts
* Human tossing a toy and cat catching mid-air

### Closing Sequence: Win
* Break-up text on a phone and human crying in the background
* Human petting the cat watching a sad movie on TV
* Human feeding the cat with hearts

### Closing Sequence: Lose
* Boxes being brought into the apartment
* Honeymoon photo of the humans
* Dog brought into house and licks cat

## Narrative Arc
Humans have a basic routine that can be interrupted by actions of the cat
* Owner hanging out on couch
* Visitor knocks on door
* Owner opens door and lets visitor in
* Visitor does the bad thing to Jeremy
* Visitor talks about day
* Owner & Visitor watch a movie
* Visitor goes to the bathroom
* Owner and Visitor get ready for bed
* Owner and Visitor go to bed
* Owner and Visitor wake up
* Owner makes coffee
* Owner and Visitor listen to the news/check email and drink coffee

# Mechanics 
_Rules, combat, physics, etc._

## Rules
* Irritate the visitor enough that they leave your home.
* Don’t irritate your owner or you’ll get locked out of the room.

## Character Controls
All of the behaviors available to the player

### Movement (unique input)
* Walk
  * default analog input
* Run
  * modifier + analog
* Sit
* Jump

### Actions
* Scratch

### Use
There are three unique interaction buttons, to allow choice of interaction with a different part of the body. There are default interactions when no objects are nearby for each option.

* Mouth
  * Default: Meow
  * Pick up
* Paw
  * Default: Paw at ground
  * Tap
  * Scratch
* Body
  * Default: Sit
  * Loaf, when sitting
  * Sleep, when loafing
  * Rub body

# Game Elements
_Worldbuilding, story, characters, locations, level design, etc._

## Characters
Player

## UI
* Start screen
* Loading screen
* HUD
  * Meters
    * Pee Meter
    * Other person’s angry meter

# Assets
_Music, sound effects, 2D/3D models, etc._

## Models
### Characters
* Cat
* Owner
* Visitor
### Static Objects
* End tables
* Bed    
* Window
* Armoire (for jumping off of)
* Shelves (for getting to the armoire?)
* Clothing piles, etc
### Interactables
* Door
* Couch (maybe interactable - scratching? Negative owner interaction)
* Purse
* Litter box
  * Poo
  * Knock litter around
* Food bowls
* Water bowl
* Beloved toy (Jeremy?)
* TV (sit directly in front of?)
* Breakable items
  * Potted plants
    * Knock one over
    * Dig out dirt
    * Chew on leaves
  * Glass of water
  * Toilet paper roll
  * Lotions/tooth brushes

## Animation
### Cat
* Idle Stand
* Idle Sit
* Walk
* Run
* Sit
* Pee/
* Pounce (catch a mouse/bug to leave on a pillow?)
* Meow/Yowl (Sing the song of my people)
* Lick own butt
* Butt scoot
* Puke up plant leaves
### Human
* Walk
* Open door
* Maybe a hug and a smooch between characters?
* Getting out of bed
* Rolling over in bed
* Pulling blankets over head

## Scenes
* Main room (living room/frontdoor?)
* Bedroom
* Bathroom (with litter box?)


# Game Loops
## Core Game Loop
The heart of the game is the joy of role playing a cat.

The player should be able to pilot the cat in a way that looks natural even if they’re not trying too hard.

To give the user targets for the cat’s behavior, they should be able to interact with a variety of objects in ways that are either humorous or change the environment in a satisfying way.

To reinforce this most critical behavior, we should make sure to add plenty of game juice to when the player interacts with any object.

## Reaction Loop
The humans in the game have their own autonomous behaviors. When the cat interacts with certain items, this will interrupt the human’s task and cause them to engage with the cat. 

For instance, if the cat is about to knock a dish off a counter, the human will try to stop them.
Or if the cat purrs against the human’s leg, they may pet them affectionately.

Each of these human reactions should be clearly classified as either positive or negative and will either increase or decrease the cat’s happiness, which should be a visible meter in the UI for easy reference.

Reactions from the owner will affect the cat’s happiness directly, but Visitor reactions will inversely affect the cat’s happiness.

## Needs Loop
The cat has 4 core needs
* Hunger/Thirst
* Affection
* Playtime
* Use the litter box

These needs will periodically appear for the player after some amount of time has passed.
Ignoring a need will cause the cat to suffer consequences.
 Fulfilling or ignoring a need will affect the cat’s happiness.

## Sleep Loop
When the player’s happiness meter is full, the player will be able to choose to sleep and wake up later.

If the player’s happiness meter completely depletes, they will pass out and wake up later.

## Time Loop
There are 3 periods of the day
* Day
  * NPC does daytime activities
* Evening 
  * NPC does evening activities
* Night
  * NPC is in bed

Sleeping intentionally or passing out is the only way to advance to the next period of time.

## Visitor Irritation Loop
After a full day has passed, a visitor will arrive in the daytime. It will be more difficult for the player to get the owner’s attention for assistance getting their needs fulfilled. It should also be clear to the player that their goal is to get the visitor to leave.

If the cat irritates the visitor enough, as indicated in the UI, they will leave forever.

If the player overly irritates the owner when the visitor is over, however, they’ll be put in timeout, their happiness will drop to 0 and they will pass out, advancing time to the next period.
Owner Relationship Loop
The visitor will bring an item into the home every time they visit.
If the player doesn’t manage to get the visitor to leave before the end of the night, they will go home in the morning and return the next day.

If this happens, the Owner/Visitor relationship will gain 1 resiliency. 
If the relationship has 3 resiliency, the visitor will move in forever.

## Game End Loop
The game only really ends when the visitor moves in. This is the losing state.
Everytime the player gets a visitor to leave prematurely, they will leave an item behind. The player can claim this as a trophy and stash it somewhere around the house.
After another day has passed, a new visitor will arrive.

# Milestones
## Prototypes
The goal of this milestone is to test our assumptions around what we think might make a fun game. We’ll gain some knowledge around what we hope to build and surface technical challenges we may face in the near future. 

### Cat Controller

**Question: Can we make a cute/convincing cat that is fun to control?**

* Idle Stand
* Walk
* Run
* Jump

### Look and Feel

**Question: Can we create a look similar to Untitled Goose Game?**
* Flat colors
* Minimal/no shadow
* Isometric?

**Answers**
* Going to try to use a combination of Unity’s built-in Unlit shaders & post-processing (ambient occlusion) to create a similar effect to Untitled Goose Game or Donut County.
* Post-processing
* Using Unity’s Built-in Render Pipeline
* Post-processing docs

### Camera

**Question: How should the camera behave?**

* Create a mock set for the camera to follow a controllable character.
* Locked to a single plane
* Is it isometric/orthographic or perspective?

**Answers**

* Using Unity’s Cinemachine package for camera tracking.
* The Framing Transposer seems to be the right camera for the main shot of the cat. We’re getting clipping in some situations and may need to explore this a bit.

### Irritation System

**Question: How will the character irritation system work?**

* Design a system that will ultimately support irritating either Human
* **Example:** The player destroys the Visitor’s purse. The next morning, the Visitor sees the purse and, _if they’re irritated enough_, they will leave angry and the win sequence will trigger.
* Possible inputs

## Release a demo build
* Define and implement the core game loop
* Release a build of the core game loop on itch.io
* Get feedback from players
* Decide what feedback to roll into the next release alongside additional planned game loops.

### Requirements

**UI/UX**
* There is a title screen
* Title screen has a start button
* Title has name of game
* Tooltips appear when an action is available

**Mechanics**
* Player movement
  * Walk
  * Run
  * Sit
  * Jump
* Action
  * Mouth
    * Default: Meow
    * Pick up
    * Eat/drink
  * Paw
    * Default: Paw at ground
    * Tap
    * Scratch
  * Body
    * Default: Sit
      * Loaf, when sitting
      * Sleep, when loafing
    * Rub body

**Interactables**
* Litter Box
* Cat Bed
* Food/Water Bowls
* Vase
* Scratch zones(on couch, for instance)
* Rub zones
* Pots/pans

**Audio**
* Cat
  * Footsteps
  * Meow
  * Purring
* Litter scratching
* Item scooting
* Ambience
* Placeholder music game
* Placeholder music start screen
