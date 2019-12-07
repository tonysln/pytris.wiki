# Overview

The first function that gets called in PYTRIS is `start_gui()`, which initiates the main menu of the game.

On the left column of the menu there are two sliders for adjusting the board's height and width in blocks. The sliders are in place due to safety measures, as making the game screen way too big or way too small will make it difficult to play the game or even close it.

After adjusting the game board size, a button named "Update Size" has to be pressed for changes to take effect. 

The middle column of the menu is for maintaining shapes. Two buttons, "Add Shape" and "Remove Shape" can be used for well, adding and removing shapes. Upon pressing on each of them, a dialog will pop up with further instructions. Changes will take immediate effect after finishing with the dialog boxes. A label displaying all of the loaded shapes can be seen below the buttons.

Finally, to the right of the menu there are 3 buttons to run the game, open up a help window and exit the game. All of these buttons are self-explanatory. One thing to note is that the help button contains a link to this GitHub page and some shortcut definitions. 

Upon pressing on "Run Game", the menu will close with the launch of PYTRIS itself. After exiting PYTRIS, the menu will reappear again.

# Code
The main chunk of the code is just creating labels, buttons and sliders and then positioning them on a tkinter grid.

Buttons have functions connected to them, which do most of the work needed.

# Functions
### start_gui()
Contains everything related to the GUI and tkinter.
### updatesize()
Saves the current slider positions to the config file. Then displays a confirmation dialog.
### helpwindow()
Launches the help window.
### updateshapelist()
Re-reads all of the shape names from the config and collects them into a label, which gets shown on the screen later.
### addshape()
Displays two dialog boxes and collects variables for a new shape's name and representation. If both were given by the user, saves them into the config and also generates a random color for the shape, which also gets saved into the config.
### removeshape()
Displays a dialog box and collects the name of a shape to be removed. If the name was given, finds the corresponding entry in the config file and removes it, together with its color value.