# Feature set to add an inventory for the player and the ability to use items; i.e potions

## New Windows Form: FrmInventory
### Notes:
- There are only 5 potion & weapon slots for now...
### Fields added:
- The array myPotions[] was added to store the potions
- The array myWeapons[] was added to store the weapons
- The field player was added to reference the player of the inventory
### Functions Added:
- The 'displayPlayerStats(Player player)' function handles displaying player stats in the top of the inventory; calls the following functions
    - The 'displayPlayerImg(Image img)' function puts the player image in the top of the inventory.
    - The 'displayPlayerHealth(int health, int maxHealth)' function updates the health progressBar and healthLabel based on provided health.
   - The 'displayPlayerStrength(float strength, int max)' function updates the stength progressBar and strengthLabel based on provided strength stat.
- The 'addWeapon(Weapon weapon)' function handles adding weapons to the inventory; adding them from the left to the right.
- The 'addPotion(Potion potion)' function handles adding potions to the inventory; adding the from the left to the right.
- The 'removeWeapon(Weapon weapon)' function is a place holder for handling weapons in the future
- The 'removePotion(Potion potion)' function handles removing the potion from myPotions[] and removes the image in that potion slot.
- The 'closeInv(object sender, EventArgs e)' function is used by the 'Close Invetory' button to close the inventory; also handles if the player presses the 'X' on the form.
- There is a button to use each potion in the inventory; there is a function that corresponds to each button that handles removing the potion using the 'removePotion' function.
- The multiple button functions use the 'generalPotionUpdate(int i)' function to handle updating the player health and potion represented in the inventory.

<br/><br/>


## Changes to FrmBattle:
### Notes:
- A new button was added to use the potions
- A new label was added to display remaining potions
### Fields added:
- The 'FrmInventory inventory' field was added to reference the inventory
### Functions Changed:
- The 'GetInstance(Enemy enemy, FrmInventory inv)' was changed to be passed the players inventory, so we can pass it to the 'Setup()' function to access it later
- The 'Setup(FrmInventory inv)' function was changed to intialize our inventory for FrmBattle, and displays the number of remaning potions upon setting up the FrmBattle.
### Functions Added:
- The 'btnUsePotion_Click(object object, EventArgs e)' was added to handle when the player clicks the 'Use Potion' button; uses a potion: i.e. heals player, removes potion, updates potion count.
- The 'updatePotions(int i)' function was added as a helper function for 'btnUsePotion_Click()' to heal player, remove, potion, and update potion count and healthbars

<br/><br/>


## Changes to FrmLevel:
### Fields added:
- The 'Potion potion' field was added to store the object of a potion that is created
- The 'Weapon weapon' field was added to store the object of a weapon that is created
### Functions Changed:
- The 'FrmLevel(FrmInventory inv)' function was changed to initalize the inventory field, and to add some potions/weapons to the inventory
- The 'FrmLevel_Load(object sender, EventArgs e)' function was changed to set the Img field of the player, and sets the stats in the inventory to some default values for later.
- The 'Fight(Enemy enemy)' function was changed to pass the inventory that was initalized in 'FrmLevel()' to FrmBattle.
- The 'FrmLevel_KeyDown(object sender, KeyEventArgs e)' function was changed to add a keybind to open the inventory; The 'I' key opens the inventory 

<br/><br/>


## Changes to Program.cs:
- Commented out the 'Application.EnableVisualStyles();' line to allow for more customization of the components in the windows forms. i.e letting the progressBars change colors for the inventory stats.
- Created the inventory at the highest level, to let it be accessed in any windows form we like

<br/><br/>


## Changes to Player.cs
- Added the Img field to that the player object can have a window

<br/><br/>


## Added Potion.cs
### Fields Added:
- The 'Name' field was added for the name of the potion
- The 'HealingPower' field was added for the healing capabilities of the potion
- The 'Description' field was added to provide a description of the potion
### Functions Added:
- The 'Potion(string name, int healingPower, string description)' function was added to set the field values of the potion when it is created.

<br/><br/>


## Added Weapon.cs
### Fields Added:
- The 'Name' field was added for the name of the weapon
- The 'DamagePower' field was added for the damage capabilities of the weapon
- The 'Description' field was added to provide a description of the weapon
### Functions Added:
- The 'Weapon(string name, int damagePower, string description)' function was added to set the field values of the weapon when it is created.