#Game of Life - Design Doc

## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
Not really game. This is a simulation. The goal is to recreate [Conways Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life).  

Roughly speaking the Game of Life models celluar organisms growing, eating neighborhing organisms, and dying. 

#### Gameplay Mechanics
The game is a zero player game. Which makes you wonder how to play? The simulation takes place on a grid. "Play" is accomplished by setting a starting state by placing oraganisms on the grid and running the simulation. 

##### Rules 
The universe of the Game of Life is an infinite two-dimensional orthogonal grid of square cells, each of which is in one of two possible states, alive or dead, or "populated" or "unpopulated" (the difference may seem minor, except when viewing it as an early model of human/urban behavior simulation or how one views a blank space on a grid). Every cell interacts with its eight neighbours, which are the cells that are horizontally, vertically, or diagonally adjacent. At each step in time, the following transitions occur:

1. Any live cell with fewer than two live neighbours dies, as if caused by under-population.
2. Any live cell with two or three live neighbours lives on to the next generation.
3. Any live cell with more than three live neighbours dies, as if by over-population.
4. Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.

#### Level Design
While the Game of Life doesn't have traditional levels. There are an (almost) infinite number of starting states. 

Note: Some states can produce little not results while other states will propagate and cycle forever. 

[Back to top ^](#)

---

### Technical

#### Scenes
* The Game of Life has a single Scene containg the grid, and all of the UI elements. 

#### Controls/Input
* A Play Button runs the simulation
* A Pause Button pauses the simulation 
* A Step Button Steps the simulation to the next state
* Each Grid cell contains a cell which can be alive or dead. 
    * Tapping a grid square will toggle the state of any cell

#### Classes/SKS
* Classes
  * GameViewController - contains the GameScene in a view
  * GameScene - Contains ui elements, and sets up button callbacks
  * Grid - Contains visual representation of the grid and game logic (implementing [Rules](#rules)), handles input for grid cells.
  * Creature (cell) - The creature is the visual representation of a cell, and keeps track of the the number of neighbors a cell has, and whether the cell is alive or dead. 
* SKS
  * [list SKS files you will need to create]

[Back to top ^](#)

---

### MVP Milestones
Create design documents. Make wireframes. High fidelity mockup. First playable build (does not play and pause  buttons and their functionality). Final build with all features. 

#### Week 1
_planing your game_
* Draw sketches
* Make wireframe
* Find Art
* Create high fidelity mock ups

#### Week 2
_finishing a playable build_
* Create Xcode project
* Prepare SpriteKit Scene
* Create Creature class
* Step button


#### Week 3
* Add timer
* Pause button
* Play button

#### Week 4
_Testing and improvements_
* User test
* Gather Results and propose changes

#### Week 5
_starting the polish_
* Apply chnages and improvements to art and UI
* Create Icons
* Create iTunes art

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)