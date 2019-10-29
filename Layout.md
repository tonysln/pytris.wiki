## Load data

The first thing PYTRIS does is load up `config.ini` file and read configuration settings from it, such as the size of one block, amount of blocks on the board etc. These settings are then saved into variables and some new variables created.

## Start GUI

Function `start_gui()` is the first function that gets executed after loading in the data. _UPD when main menu will be completed._

## Run game

The `run_game()` function is the biggest main function, responsible for running the game. Shapes and colors are read from the configuration file and saved into dictionaries, an empty main grid is created and many other variables set up during initialization. 

After everything is set up, a pygame loop gets started at a locked framerate. Each frame, a number of functions are activated. _More on functions ... add link here_. 

### The GRID

The most important part of our game is the GRID, which handles movement, saving shapes, checking for collision, colors, determining wins and losses and more. 

When a random shape gets chosen, it is appended to the grid. The player can rotate it and shift it around. When the shape touches other shapes from above or hits the bottom row on the board, it gets converted into a saved form. 

Every time the random active shape moves down, it checks for any saved shapes below it and also checks the side each time a player tries to shift it. Before rotating, the active shape checks if the rotated version of it fits into the current position.

### The counters

While the game is usually locked at smooth 60 FPS, the movement on the board cannot happen so smoothly. Each shape has to move in 'blocks', with a small delay between each movement. For that reason, we use many counters in our game to simulate limited framerates.

The main downwards movement happens every N frames, depending on the difficulty. A special counter activates every frame and lets the active shape move down only when it counts up to a certain point, at which it resets back to 0.

The same technique is used for the shapes shifting left and right. If the L/R buttons are held for more than N milliseconds, other special counters let them move only with delays between each jump from one block to the next one.

### Draw the grid

While most of the game happens on the GRID, there has to be a way to display everything. For that, we use rectangles and lines, provided by pygame.

Every frame a function scans through the grid for different kinds of blocks, either active ones or already saved ones in different colors. For each of the blocks, a colored rectangle gets drawn to the screen.