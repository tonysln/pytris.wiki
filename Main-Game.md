# Overview
Before the game menu gets a call, a config file "config.ini" has to be read by a ConfigParser. It contains information about the board size, block size, fps, difficulty settings, shape list and color list.

All of this is needed for the menu and the game itself, later. Some of this can get changed and overwritten in the menu.

After the data from config gets stored, some other helper variables get created, mostly lengths in blocks and pixels (a block is a set amount of pixels) for use in displaying different elements later in the game.

Then, the main menu gets called. More on that in [GUI Menu](https://github.com/toshkeen/pytris/wiki/GUI-Menu).

After "Run Game" is pressed in the menu, the next function, `run_game()` gets called.

90% of the game is contained within this function. Including all of the game loops, button press checks, logic functions, board draw functions and so on.

The whole function can be split into these parts (going from top to bottom):

* function definitions
* initialization code
* game loop, divided into blocks:
    * run no matter what (contains a check for the exit button)
    * run when the game is lost
    * run when the game is paused
    * run the game itself

# Code
## Initialization
Firstly, all of the config data that was read at the start has to be re-read again. This ensures that the game sees any new settings applied in the menu before the game.

After that, two quite important dictionaries and an array are created, **SHAPES**, **COLORS** and **GRID**. The last one is an empty matrix (an array of arrays). The first two contain all of the shapes and their corresponding representations on the grid and colors (read from the config). They are used for creating shapes, saving them, drawing them, checking for collisions and determining win/lose situations.

Next, pygame gets initialized and some settings such as the window size, caption and icon are set. After that, multiple tick counters are created and the first shapes are loaded (more on this in Functions). Some other helper booleans and variables for determining the movement direction and difficulty, as well as the pygame music library get also initialized.

Finally, `is_running = True` starts off the game loop.

## Game Loop
Firstly, the game checks for any keypresses and binds keys to quit the game (which just sets `is_running ` to False) and if the game is not in the lost state, binds a pause key. This means that the game can be quit no matter and paused only if it's not during the lost game screen.

If the game is lost, a lost game screen is drawn, which displays the amount of rows removed and gives and option to restart the game (using an extra bind). Restart means that the rows counter gets set to 0, difficulty gets restored, new shapes get spawned in and the board gets cleared.

If the game is in the paused state, a pause screen is drawn. During this, pretty much everything is disabled except the pause/unpause and quit keys.

If none of the above are true, the game runs normally. A bunch of binds for rotating shapes, moving them, dropping them, spawning in new ones, muting sounds and restarting the game are immediately activated. 

After the key bindings, a part of the loop starts multiple counters to check for a continuous keypress. If a key left/right key is pressed, it will move the shape one block. But if the key is pressed down long enough, the shape will start moving with a slightly increasing speed until the key gets released. The most difficult part of this was figuring out the timing and speed to ensure that the movement will feel as "snappy" yet smooth as possible.

The last part of the loop contains the main counter. Every frame a single tick increments the counter by 1. After the counter reaches a certain value, the value gets reset, the active shape on the board drops down one block and the shape checks for any collisions. This way, the game can maintain 60 FPS and still move the shapes in "blocks". This is called a **lock delay** and it is a crucial part of Tetris. Besides, this way a shape can be moved quickly around and rotated in very tight spaces before "locking down", as opposed to locking down as soon as it detects collision.

As for the main counter values, they have been manually tuned by trial-and-error. An important part of the counter is the difficulty setting. As the difficulty increases, the counter starts counting faster and in turn, speeds up the shape movement. Another important thing about the counter is that it gets multiplied by deltaTime every frame. Delta time is the time elapsed from the last tick and is used for keeping speed of the game independent from the CPU speed.

During the counter check, the shape checks if it's at the bottom of the board or if there is another shape right below it. If this is true, a new shape gets spawned in. The one that was spawned before it then gets swapped with the previously active one. This way, the next shape display can function properly.

Lastly, a couple of functions for checking if the game is lost or any rows are filled and for drawing everything to the screen get called.

# Functions
### spawn_shape()

### update_grid(shape, current_x, current_y)

### draw_grid(shape, name)

### draw_panel(next_shape, next_shape_name)

### rotate_shape(shape)

### get_size(shape)

### save_shape(name)

### check_rows(rows_counter, difficulty)

### check_lose()

### shape_below()

### shape_left()

### shape_right()

### clean_board()