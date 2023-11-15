# Despawning Modifications
## Adjustments to Other Files
### FrmLevel.cs Modifications
In the Fight() method, a conditional was added around the instantiation and showing of FrmBattle. This ensures that the Battle form will only be shown when the enemy object's health is greater than zero. If the enemy is dead, then it is necessary for the Battle form to not show when the player touches the enemy object again.

Another conditional was added under the conditional mentioned above to swap the image of the enemy to a death image once the enemy's health reached zero or below. This was to show that the enemy is dead and thus not interactable. There were issues updating the form to display this death image, so the dead enemies do not change their image in the form.

### FrmLvlEasy.cs Modifications
In the Fight() method, a conditional was added around the instantiation and showing of FrmBattle. This ensures that the Battle form will only be shown when the enemy object's health is greater than zero. If the enemy is dead, then it is necessary for the Battle form to not show when the player touches the enemy object again.

Another conditional was added under the conditional mentioned above to swap the image of the enemy to a death image once the enemy's health reached zero or below. This was to show that the enemy is dead and thus not interactable. There were issues updating the form to display this death image, so the dead enemies do not change their image in the form.

### FrmLvlNormal.cs Modifications
In the Fight() method, a conditional was added around the instantiation and showing of FrmBattle. This ensures that the Battle form will only be shown when the enemy object's health is greater than zero. If the enemy is dead, then it is necessary for the Battle form to not show when the player touches the enemy object again.

Another conditional was added under the conditional mentioned above to swap the image of the enemy to a death image once the enemy's health reached zero or below. This was to show that the enemy is dead and thus not interactable. There were issues updating the form to display this death image, so the dead enemies do not change their image in the form.

### FrmLvlHard.cs Modifications
In the Fight() method, a conditional was added around the instantiation and showing of FrmBattle. This ensures that the Battle form will only be shown when the enemy object's health is greater than zero. If the enemy is dead, then it is necessary for the Battle form to not show when the player touches the enemy object again.

Another conditional was added under the conditional mentioned above to swap the image of the enemy to a death image once the enemy's health reached zero or below. This was to show that the enemy is dead and thus not interactable. There were issues updating the form to display this death image, so the dead enemies do not change their image in the form.

## Issues Faced with the Despawning Feature
### Despawn Method Attempt
Since C# handles removing objects automatically, there wasn't a remedy found for actively taking the dead enemy objects out of the level forms. Thus, the image swap and Battle form handling functionality was used.

There were issues getting the form to update the images of the enemy objects after they died, so this feature was not fully implemented.

Regarding a method to delete objects in BattleCharacter.cs, no such method was added to the class file as it was deemed unnecessary.