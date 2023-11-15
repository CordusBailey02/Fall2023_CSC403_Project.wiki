# Table of Contents
- [Sprint 1](#Sprint-1---Feature-Sets)
    - [Cordus - Features](#Cordus---Feature-Sets)
        - [Feature Set 1](#cordusFS1)
        - [Feature Set 2](#cordusFS2)

    - [Casey - Features](#Casey---Feature-Sets)
        - [Feature Set 1](#caseyFS1)

    - [Alex - Features](#Alex---Feature-Sets)
        - [Feature Set 1](#alexFS1)
        - [Feature Set 2](#alexFS2)

    - [Bre'Nae - Features](#BreNae---Feature-Sets)
        - [Feature Set 1](#bre'naeFS1)

- [Sprint 2](#Sprint-2---Feature-Sets)
    - [Cordus - Features](#2Cordus---Feature-Sets)
        - [Feature Set 1](#2cordusFS1)
        - [Feature Set 2](#2cordusFS2)

    - [Casey - Features](#2Casey---Feature-Sets)
        - [Feature Set 1](#2caseyFS1)

    - [Alex - Features](#2Alex---Feature-Sets)
        - [Feature Set 1](#2alexFS1)
        - [Feature Set 2](#2alexFS2)

    - [Bre'Nae - Features](#2BreNae---Feature-Sets)
        - [Feature Set 1](#2bre'naeFS1)


# Sprint 1 - Feature Sets
## Cordus - Feature Sets
### Feature Set 1 <a name="cordusFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Feature-1-%E2%80%90-Cordus)
- User Story: 'As a user, I can decide between fleeing, dodging, use item, and normal & strong attacks'
    - Re-skin 'Attack' button as 'Light' attack
    - Create new buttons for different attack options
    - Create a method to close the battle form once the user selects flee
    - Use a random value between 0 to 10 and if its greater than 7, negate the damage & give damage buff for one turn
    - Create a variable with a random number to decide if the strong attack is successful
    - Apply a multiply value to the damage done to the enemy when strong attack is successful
### Feature Set 2 <a name="cordusFS2"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Feature-2-%E2%80%90-Cordus)
- User Story: 'As a user, I have a backpack/inventory to store my different items(weapons, potions, etc.)'
    - Create a window form to view the inventory
    - Add a button/icon to map to open inventory
    - Create a section for the weapons, potions, etc. in the inventory
    - Create an object for the potions and weapons
    - Create a function to display the players stats(pic, health, damage, etc.) in the inventory
    - Remove one instance of the used potion from the player after its used in the battle form or inventory

<br></br>

## Casey - Feature Sets
### Feature Set 1 <a name="caseyFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Feature-1-%E2%80%90-Casey)
- 'As a user, I can choose different difficulties at the start'
    - Create a menu with buttons that appears before starting the game that show different difficulties (easy,medium,hard)
    - Alter player and enemy health and damage based on button pressed

<br></br>

## Alex - Feature Sets
### Feature Set 1 <a name="alexFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Feature-1-%E2%80%90-Alex)
- 'As a user, I see a screen pop up with buttons to restart the level or quit game when my health reaches zero.'            
  - Create a method to link health reaching zero to instances of objects being deleted.
  - Create a window to allow the player to restart the game if he/she dies.
  - Create buttons in the death window that are labeled quit game or restart.
  - Link the restart and quit game buttons to a method that restarts the game or exits the game.
  - Review and check-in
  - Document
### Feature Set 2 <a name="alexFS2"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Feature-2-%E2%80%90-Alex)
- 'As a user, I can press the ESC key to exit the game when I please.'
  - Edit the FrmLevel_KeyDown method to allow for an ESC key case
  - Skin a button that says exit game.
  - Link the button to a method that closes the window.
  - Place the button at a top corner in the GUI.
  - Review and check-in
  - Document

<br></br>

## BreNae - Feature Sets
### Feature Set 1 <a name="bre'naeFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Feature-1-%E2%80%90-Bre'Nae)
- 'As a user, I can choose different characters to play as'
    - Upload different pictures 
    - Create a menu where the pictures are Labeled
    - Create buttons that correspond to that picture



<br></br>



# Sprint 2 - Feature Sets
## Cordus - Feature Sets <a name="2Cordus - Feature Sets"></a>
### Feature Set 1 <a name="2cordusFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-1-%E2%80%90-Cordus)
- 'As a user, I can navigate to different rooms throughout the map based on the difficulty chosen'
    - Create a windows form to contain the map for the easy, normal, and hard difficulty
    - Create a function to set the starting point of the world map in the top left room of the windows form
    - Create panes in the windows form for each room in the map
    - Create obstacles in each of the rooms
    - Create a function to control the ViewPoint of the world map based on player location
    - Create a function to display a mini map in the corner that tracks the players location and shows the rooms

### Feature Set 2 <a name="2cordusFS2"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-2-%E2%80%90-Cordus)
- 'As a user, I can find different healing potions, normal weapons, weapons with special powers, etc. throughout the different rooms in a map'
    - Create an attribute for the weapons to have different powers
    - Create subset classes of Potion, i.e. LesserPotion, NormalPotion, and GreaterPotion
    - Create a function to pick items up in the map and put them in the inventory
    - Create a function to drop items from the inventory
    - Create functions to handle the attacks of weapons with different powers

<br></br>


## Casey - Feature Sets <a name="2Casey - Feature Sets"></a>
### Feature Set 1 <a name="2caseyFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-1-%E2%80%90-Casey)
- 'As a user, I have a multitude of different enemies I can fight'
    - Add more enemies into the resources
    - Write a function to pick which enemies spawn on the level
    - Write a function to prevent duplicate enemies in the same room

<br></br>


## Alex - Feature Sets <a name="2Alex - Feature Sets"></a>
### Feature Set 1 <a name="2alexFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-1-%E2%80%90-Alex)
- 'As a user, I can press the 'p' key to raise a pause menu with buttons that are labeled restart level, exit game, and save game.'            
  - Create a new form called frmPause.
  - Add buttons for 'restart level', 'exit game', and 'save game'.
  - Link the buttons to event handler methods that restart the entire game, close the game, or save the game state.
  - Adjust methods to read and write to save file.
  - Add method to load save from the save file upon startup.
  - Review and check-in
  - Document

### Feature Set 2 <a name="2alexFS2"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-2-%E2%80%90-Alex)
- 'As a user, I see myself or enemies disappear when health reaches zero and enemies are replaced with a death skin.'            
  - Adjust methods in frmLevel or frmBattle to allow for despawning.
  - Add method in battlecharacter to delete objects.
  - Add skins that show dead enemies.
  - Review and check-in
  - Document

<br></br>


## BreNae - Feature Sets <a name="2BreNae - Feature Sets"></a>
### Feature Set 1 <a name="2bre'naeFS1"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-1-%E2%80%90-Bre'Nae)

### Feature Set 2 <a name="2bre'naeFS2"></a>
[Link To Page](https://github.com/CordusBailey02/Fall2023_CSC403_Project/wiki/Sprint2-Feature-2-%E2%80%90-Bre'Nae)



