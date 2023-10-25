# Feature set to add more button functionality to BattleFrm 

## BattleFrm Changes:
### The 'Attack' button was renamed to 'Light Attack'
- The button maintained the same functionality
- Player and enemy both have a guaranteed attack

### A 'Heavy Attack' button was added
- This button has a similar functionality to the 'Light Attack'
- There is a chance for the attack to work
   - A random number between 0 and 10 is chosen
   - If the number is greater than or equal to 8 (# >= 8) then it is successful
- A successful attack will do slightly more damage than a 'Light Attack'
- The enemy is still guaranteed to do its attack on the player

### A 'Dodge' button was added
- This button gives the chance to avoid damage and get a small buff
- There is a chance for the dodge to work
   - A random number between 0 and 10 is chosen
   - If the number is greater than or equal to 7 (# >= 7) then it is successful
- If the dodge is successful, then no damage is done to the player, and the player health is increased by 1 with a damage boost of 2
- The dodge buff can be stacked by dodging multiple times in a row
- The dodge buff will be REMOVED after either a light attack, heavy attack, or fleeing (Added Health is not removed with damage buff)

### A 'Flee' button was added
- This button allows the player to leave combat with an enemy

### A 'handleClosingForm' function has been added
- This function prevents the 'X' button from closing the window
- This function also uses a variable called 'canClose' which lets the form close for fleeing, dying, or killing
- Otherwise the window form can't be close