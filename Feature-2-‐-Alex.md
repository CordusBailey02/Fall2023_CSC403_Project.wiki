# Exit Game Functionality
## Adjustments to Other Files
### FrmLevel.cs Modifications
In the FrmLevel_KeyDown() method, a Keys.Escape case was made to allow the game to close when the ESC key was pressed.

This was an alternate fix to circumvent an issue faced with adding an exit game button.

## Exit Game Button Attempt
Originally, a button was made in the top right corner of FrmLevel.cs[Design] to allow for the game to close when the user clicked the button. This button caused the FrmLevel.cs form to take control away from key presses and focus on click control. Changes were made to the project in order to implement this but ultimately were sidelined to prioritize keyboard control.
### FrmLevel.cs Button Modifications
The ExitGameBtn_Click() method was made to close the entire game when clicked by the user.

### FrmLevel.Designer.cs Scrapped Button Modifications
The file contained code for creating the exit game button object, adjusting properties for the button, and handling the button click event in the form.