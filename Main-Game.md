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

As for the drop key, a hard drop works by increasing FPS of the whole game very quickly. As a result, the shape appears to drop down. A soft drop on the other hand increases FPS by a little bit only when the key is held down, giving the active shape some extra fall speed when needed for the player.

The last part of the loop contains the main counter. Every frame a single tick increments the counter by 1. After the counter reaches a certain value, the value gets reset, the active shape on the board drops down one block and the shape checks for any collisions. This way, the game can maintain 60 FPS and still move the shapes in "blocks". This is called a **lock delay** and it is a crucial part of Tetris. Besides, this way a shape can be moved quickly around and rotated in very tight spaces before "locking down", as opposed to locking down as soon as it detects collision.

As for the main counter values, they have been manually tuned by trial-and-error. An important part of the counter is the difficulty setting. As the difficulty increases, the counter starts counting faster and in turn, speeds up the shape movement. Another important thing about the counter is that it gets multiplied by deltaTime every frame. Delta time is the time elapsed from the last tick and is used for keeping speed of the game independent from the CPU speed.

During the counter check, the shape checks if it's at the bottom of the board or if there is another shape right below it. If this is true, a new shape gets spawned in. The one that was spawned before it then gets swapped with the previously active one. This way, the next shape display can function properly.

Lastly, a couple of functions for checking if the game is lost or any rows are filled and for drawing everything to the screen get called.

# Functions
### spawn_shape()
Selects a random shape name from **SHAPES**, together with its representation. Then sets the position variables, speed modifier (responsible for controlling the FPS during soft/hard drop). All of these variables get returned.
### update_grid(shape, current_x, current_y)
Removes the current active shape from the screen every frame (to prevent ghosting) and then re-draws it with new coordinates. Due to the way shapes are represented, some of them can have empty rows (imagine an L shape in a 3x3 grid, one of the rows appears to be unused by the shape). To ensure that the shapes behave properly, the empty can't be counted as parts of the shape. After fixing ghosting, the function goes through the shape's representation and counts the amount of empty rows (and columns).

Then, the shape gets transferred to the **GRID**, essentially copying the layout of the shape with added x and y coordinates to shift it to the correct place. The amount of empty rows (and columns) are reducted from the coordinates.
### draw_grid(shape, name)
First, sets the screen to black. Then goes through the **GRID** and draws any saved and active shapes to the board, using their coordinates multiplied by the block size to appear scaled up correctly. The pieces are colored according to their name in the **COLORS** dictionary.

Lastly, it draws the grid lines and an empty black box to hide the top 4 blocks.
### draw_panel(next_shape, next_shape_name)
Draws a representation of the next shape to a fixed position. Then draws a small grid around the next shape display and lastly, draws text: game title, "next shape" and the rows counter.
### rotate_shape(shape)
Takes an active shape, creates an empty matrix based on it, saves a transposed version of the shape into the new matrix and finally, reverses it to achieve a 90 degree turn. Returns the new shape.
### get_size(shape)
Goes through the shape's rows and columns and checks if any of them are empty. Then deducts them from the width and height values and returns the values as a dict `{'w':w, 'h':h}`.
### save_shape(name)
Goes through the **GRID** and changes the active shape's symbol `*` to its corresponding letter in the **COLORS** dict, based on the name.
### check_rows(rows_counter, difficulty)
Goes through the **GRID** and checks for rows that have no active blocks and no empty blocks. If such a row is present, it gets removed, a row counter gets incremented by 1 and every row above gets shifted down.

If the row removal happened, it plays a beep sound effect and increases the difficulty by one, returning the row counter and difficulty values in the end.
### check_lose()
Checks for any saved shapes in the fifth row (upper-most visible row) of the **GRID**. Return True or False.
### shape_below()
Goes through the **GRID** and returns True if there are any saved shapes right below the active shape (block by block).
### shape_left()
Goes through the **GRID** and returns True if there are any saved shapes to the left of the active shape (block by block).
### shape_right()
Goes through the **GRID** and returns True if there are any saved shapes to the right of the active shape (block by block).
### clean_board()
Goes through the **GRID** and sets every block to empty.