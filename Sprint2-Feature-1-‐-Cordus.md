# Feature set to have different difficulty levels, that have different rooms

## Added FrmLvlEasy
- Note: Majority of the code is the same as the original FrmLvl.cs
### Created arrays & variables to track objects
    - Made an array named 'roomPotions' to track potion obstacles
    - Made an array named 'roomPotionsP' to map colliders to pictureboxes
    - Made an int called 'collPotionIndex' to get the potion we want to interact with

    - Made an array named 'roomWeapons' to track weapon obstacles
    - Made an array named 'roomWeaponsP' to map colliders to pictureboxes
    - Made an int called 'collWeaponIndex' to get the weapon we want to interact with

    - Made an array named 'enemies' to track enemy obstacles
    - Made an array named 'enemiesP' to map colliders to pictureboxes
    - Made an int called 'collEnemyIndex' to get the enemy we want to interact with

    - Made an array named 'doors' to track door obstacles
    - Made an array named 'doorsP' to map colliders to pictureboxes
    - Made an int called 'collDoorIndex' to get the door we want to interact with
    
    - Made an array named 'borderWalls' to track border obstacles
    - Made an array named 'bws' to map colliders to pictureboxes

    - Made an array named 'obstacless' to track obstacle obstacles
    - Made an array named 'obstaclesP' to map colliders to pictureboxes

    - Made an int called 'count' to get the number of rooms in the map
    - Made a set Point called 'putInFrm' to relocate rooms
    - Made a placeholder to track the current Room called 'curRoom'
    - Made an int called 'curRoomPrevLoc' to return the room to its original location after using it
    - Made a list called 'controlsToMove' to keep track of the current controls being used for the room

### FrmLvlEasy Added
- Initializes the inventory for the level
- Sets the game screen size to the size we want
- Disables auto scrolling
- Sets up the starting room for the level

### FrmLvlEasy_Load Added
- Creates the player object and sets its image
- Creates the borderwalls
- Makes a call to do an enemy battle fix before the game begins

### countRooms Added:
- Counts the number of rooms in the map, based on the namings: 'room0Panel', 'room1Panel', etc.

### createMiniMap Added:
- Creates a miniMap of the rooms in the top right corner of the main map
- Calculates the miniMap based on the location of the rooms relative to each other
- Has an distance error range of 10, to allow for non precise placements

### updateMiniMap Added:
- Moves the player marker based on the room the player is in, and displays it in the miniMap

### updatePlayerMaker Added:
- gets called by updateMiniMap to move the player marker

### openTransition Added:
- Moves the transition panel to the front of the screen
- Makes the panel visible so that it blocks the building of the room

### closeTransition Added:
- Waits for 1000 miliseconds before removing the transition panel
- Moves the panel to the back and makes it invisible

### putControlsInFrm Added:
- Creates a list of the Controls in a room panel and saves them to use later.
- Adds each control inside of a room panel

### creatObsts Added:
- Loops through the controls and finds the obstacles based on naming scheme 'room0Obstacle1, room0Obstacle2, etc.'
- After counting them all, we create a collider for each using the Character Class
- We also save the pictureBox reference into the obstaclesP list

### createEnemies Added:
- Loops through the controls and finds the enemies based on naming scheme 'room0Enemies1, room0Enemies2, etc.'
- After counting them all, we create a collider for each using the Enemy Class
- We also save the pictureBox reference into the obstaclesP list

### createDoors Added:
- Loops through the controls and finds the doors based on naming scheme 'toR#FromR#'
- Create a collider for each of the doors using the Enemy Class
- We also track the picture boxes for the doors
- We also track the destination for the door with each door in an array

### createBorderWalls Added:
- Hard coded dimensions of the game screen used
- Manually draws out the borders for the game screen with walls and creates colliders for them

### Modified tmrPlayerMove_Tick:
- Checks if a player hit a border wall
- Checks if a player hit an obstacle
- Checks if a player hit an enemy
- Checks if a player hit a door
- Note: Makes calls to helper functions, and goes through the arrays

### HitABorderWall Added:
- Loops through the borderWalls array
- Checks to see if you collided with any of the Border Walls

### HitAObstacle Added:
- Loops through the obstacles array
- Checks to see if you collided with any of th obstacles 

### HitAnEnemy Added:
- Loops through the enemies array
- Checks to see if you collided with any of the enemies

### HitADoor Added:
- Loops through the doors array
- Checks to see if you collided with any of the doors

### relocatePlayer Added:
- Moves the player to the door exit after entering a door
- Updates the collider for the player

### moveControlsToOGRoom Added:
- Goes through the list of controls called 'controlsToMove' and puts them back in their original panel
- Updates the collider for the controls

### removeObstacleColliders Added:
- Moves all the obstacles colliders from one panel after it is done being used
- Picks the Point(1200,1200) to relocate the colliders to

### removeEnemyColliders Added:
- Moves all the enemy colliders from one panel after it is done being used
- Picks the Point(1200,1200) to relocate the colliders to

### removeDoorColliders Added:
- Moves all the obstacles colliders from one panel after it is done being used
- Picks the Point(1200,1200) to relocate the colliders to

### drawRoom Added:
- Makes a call to helper functions to construct the room panel to show to the player

### updateGameScreen Added:
- Moves the selected panel to the game screen location and saves that point to put it back later

### adjustDoorColliders Added:
- Fix to an issue with colliders not matching with pictureboxes
- Shifts the collider by 60,60

### moveRooms Added:
- Main function that handles the construction of the new rooms
- Calls helper functions to doo everything in one spot

### FightFix Added:
- A fix for the battling of enemies
- Would crash if you didnt fight a specific enemy first

### FrmLvlEasy_KeyDown Modified:
- Added the ability to use W,A,S,D keys as well as Arrow keys



## Added FrmLvlNormal
- All code is the same among FrmLvlEasy, FrmLvlNormal, and FrmLvlHard

## Added FrmLvlHard
- All code is the same among FrmLvlEasy, FrmLvlNormal, and FrmLvlHard