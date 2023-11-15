# Pause Menu Modifications
## Added New Files
### FrmPause.cs Modifications
A new .cs file for the Pause menu form was created to allow the form to be initialized and carry out user interaction.

The FrmPause class was created.

The FrmPause() method was made to initialize the form.

The quitGameBtn_Click() method was made to allow the entire application to close when the 'Quit Game' button was clicked in the Pause menu form.

The restartLvlBtn_Click() method was made to allow the entire application to restart when the 'Restart Level' button was clicked in the Pause menu form.

The saveGameBtn_Click() method was made to allow for the current state of the game to be saved when the 'Save Game' button was clicked in the Pause menu form.

### FrmPause.Designer.cs Modifications
This file was created to visually display the Pause menu form to the user and allow button interactivity.

### FrmPause.cs[Design] Modifications
This file was created with the Pause menu form.

A textbox was added to display the text 'Pause' at the top of the screen.

A 'Quit Game' button was added to give the user the option to exit the game when clicked.

A 'Restart Level' button was added to give the user the option to restart the entire game when clicked.

A 'Save Game' button was added to give the user the option to save the current state of the game when clicked.

## Adjustments to Other Files
### FrmLevel.cs Modifications
An object was created for the Death Screen form on line 24.

In the FrmLevel_KeyDown() method, a new instance of FrmPause() is initialized and shown if the user presses the 'P' key.

### FrmLvlEasy.cs Modifications
An object was created for the Death Screen form on line 34.

In the FrmLvlEasy_KeyDown() method, a new instance of FrmPause() is initialized and shown if the user presses the 'P' key.

### FrmLvlHard.cs Modifications
An object was created for the Death Screen form on line 35.

In the FrmLvlHard_KeyDown() method, a new instance of FrmPause() is initialized and shown if the user presses the 'P' key.

### FrmLvlNormal.cs Modifications
An object was created for the Death Screen form on line 35.

In the FrmLvlNormal_KeyDown() method, a new instance of FrmPause() is initialized and shown if the user presses the 'P' key. 

## Attempted Feature
### Save State Attempt
Functionality for the save game feature was attempted but ultimately unable to be implemented. Therefore, the 'Save Game' button exists within the FrmPause file but has no functionality.