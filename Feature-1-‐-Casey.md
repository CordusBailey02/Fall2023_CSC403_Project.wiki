# Difficulty Modification

## BattleCharacter.cs Changes
### Changed starting MaxHealth and strength values
If Easy mode was chosen the MaxHealth and strength is increased to 50 and 4.

If Hard mode was chosen the MaxHealth and strength is decreased to 15 and 2.

If Normal mode was chosen the MaxHealth and strength are left at 30 and 3.
### Changed how the players damage dealt is calculated based on difficulty chosen.
If Easy mode was chosen the damage the player does is doubled.

If Hard mode was chosen the damage the player does is halved.

If Normal mode was chosen the damage the player does is not tweaked
## Program.cs Changes
Added a call to open up the window that asks the user what difficulty they want to play.
## Added Classes
### DifficultyForm.cs
Code that allows for the difficulty menu to pop up when you start the program, but before the game itself opens.
### NewDifficulties.cs
Class that hold the two difficulty variables "EasyMode" and "HardMode" that are public static booleans.
Also has a class that makes sure that both variables start as False.

