# Feature Set that adds the ability to pick up potions and weapons from the map and use them

## FrmLvl Changes:
### Created arrays & variables to track objects
    - Made an array named 'roomPotions' to track potion obstacles
    - Made an array named 'roomPotionsP' to map colliders to pictureboxes
    - Made an int called 'collPotionIndex' to get the potion we want to interact with

    - Made an array named 'roomWeapons' to track weapon obstacles
    - Made an array named 'roomWeaponsP' to map colliders to pictureboxes
    - Made an int called 'collWeaponIndex' to get the weapon we want to interact with

### createRoomPotions Added:
- Loops throught the controls in the current room
- Find all roomPotions based on named, 'room1Potion1, room1Potion2, etc.'
- Creates a collider for each of the potions and tracks them with the arrays

### createRoomWeapns Added:
- Loops through the controls in the current room
- Finds all the roomWeapons based on name, 'room1Weapon1, room1Weapon2, etc.'
- Creates colliders for each and tracks them and the picture boxes with the arrays

### tmrPlayerMove_Tick Modified:
- Added a check to see if a player hits a roomWeapon
    - Uses the Tag from the PictureBox to create the same weapon
    - Removes the picturebox and collider after the weapon is picked up
- Added a check to see if a player hit a roomPotion
    - Uses the Tag from the PictureBox to create the same potion
    - Removes the picturebox and collider after the potion is picked up


### HitAWeapon Added:
- Loops through the array of roomWeapons
- Locates the one you collide with and saves its index to reference

### HitAPotion Added:
- Loops through the array of roomPotions
- Locates the potion you collide with and saves its index to reference


## FrmBattle Changes:
### GetInstanceFix Added:
- Part of fixing the enemy battle error
- Prevents you from having to figght a specific enemy first

### btnHeavyAttack_Click Modified:
- Changed the function to use the damage from the weapon instead of players
- Only uses weapon if it is selected in the inventory

### usePotion Modified:
- Now allows a potion to be used if the potion Heals 5 but you have 49/50 health
- Works for all health values, but doesn't limit potion use

## FrmInventory Changes:
### addWeapon Added:
- Adds a picked up weapon to inventory assuming there is room
- 5 slots for weapons; 4 for storage 1 for selected

### removeWeapon Added:
- Removes the weapon from the inventory 
- Called by using the dispose buttons below the weapon

### selectWeapon Added:
- Lets you pick a weapon to use in battle
- Switches around the inventory depending on what weapon you pick

### Added Dispose buttons:
- These are used to remove the item from the inventory
- Will remove it and can't be used anymore, unless a new item replaces it

## Weapons Class Changes:
### Added Attributes:
- FireDamage to give it an extra attack boost
- IceDamage to give it an extra attack boost

### Weapon Changes:
- Weapon damage is defined based on the Skill of the weapon

## Potions Class Changes:
### Redefined how potions are made:
- Bases the potion off of the name, 'LesserHealthPotion, NormalHealthPotion, GreaterHealthPotion'
- Uses the name to define the healing power for the potion