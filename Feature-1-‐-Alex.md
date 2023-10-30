# Death Screen Modifications
## Added New Files
### FrmDeathScreen.cs Modifications
A new .cs file for the Death Screen form was created to allow the form to be initialized and carry out user interaction.

The FrmDeathScreen class was created.

The FrmDeathScreen() method was made to initialize the form.

The QuitGameBtn_Click() method was made to allow the entire application to close when the 'Quit Game' button was clicked in the Death Screen form.

The RestartLvlBtn_Click() method was made to allow the entire application to restart when the 'Restart Level' button was clicked in the Death Screen form.

### FrmDeathScreen.Designer.cs Modifications
This file was created to visually display the Death Screen form to the user and allow button interactivity.

### FrmDeathScreen.cs[Design] Modifications
This file was created with the Death Screen form.

A textbox was added to display the text 'YOU DIED' at the top of the screen.

A 'Quit Game' button was added to give the user the option to exit the game when clicked.

A 'Restart Level' button was added to give the user the option to restart the entire game when clicked.

## Adjustments to Other Files
### FrmBattle.cs Modifications
An object was created for the Death Screen form on line 17.

In the btnLightAttack_Click() method, a new instance of FrmDeathScreen() is initialized and shown if player health reaches zero or less and enemy health is above or below zero.

In the btnHeavyAttack_Click() method, a new instance of FrmDeathScreen() is initialized and shown if player health reaches zero or less and enemy health is above or below zero. This same action is done if the heavy attack wasn't successful (lines 144 - 145).

In the btnDodge_Click() method, a new instance of FrmDeathScreen() is initialized and shown if player health reaches zero or less and enemy health is above or below zero.

## Attempted Feature
### Despawn Method Attempt
A method for despawning objects when health reached zero was planned but couldn't be implemented before the end of the sprint.