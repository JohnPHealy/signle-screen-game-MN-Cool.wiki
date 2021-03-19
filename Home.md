# Michael Noonan's Single Screen Game
**_Michael Noonan's Single Screen Game_** is a 2D action side-scroller platform game developed by Michael Noonan, which was released on March 19, 2021 for Microsoft Windows. Players have to defeat some enemies to get 300 points or more, either by shooting or stomping them.
## Gameplay
In _Michael Noonan's Single Screen Game_, the player can move left and right, using either the A and D keys respectively or the arrow keys, and jump using the spacebar. The player can even jump through the platforms. Plus, the player can also shoot by pressing the 1 or 2 keys. The objective of the game is to get over 300 points by shooting or stomping on enemies in the level.
## Development
### Player Setup
To make the character move, there had to be a new input system installed in Unity to make it work. That way, when the player presses a key on the keyboard, the character in the game reacts to it in the way they wanted. For example, when the player presses the spacebar, the character jumps. The script to make it move was added into the player at the appropriate speed and jump force. Some extra platform prefabs were added to jump over/through for extra height.
### Tilemaps
The tilemap that was used for the game was downloaded from the free game asset store, _Kenney_. It was downloaded and added to the Unity assets, for the platforms, the background, and the player and enemies. It was needed to bring out more colour and life, after Whiteboxing the game.
### Cinemachine
The camera views that are shown in the game are that of the whole level itself, and following the player. Downloading Cinemachine into Unity helps add camera control and swap between the main camera and the cameras added by Cinemachine, using camera zones. Disabling one Cinemachine camera, and then programming it to reenable in the game after one camera view, is the code need for a camera zone.
### Enemy Setup & Movement
To make the enemy, the player was duplicated and renamed as "Enemy" in Unity. It was shaded into a bright purple colour to differentiate from the player. Using the same Movement script for the player into the enemy makes it move at the same speed as the player, automatically. The problem was making the enemy turn after reaching an end of the platform it stands on. Fortunately, there were patrol points for an enemy to move towards, to fix that problem.
### UI & Shooting Input
The game manager for the game was added, for better control over it. The score, win text, and pause menu for the game was added by adding a Canvas and then downloading TextMeshPro into Unity. The Play and Respawn buttons were added on the menu screen to replay the game after pausing it, and respawning the player, respectively.
***
There was also
## Reception
During the first playtest of the game, there have been some negative feedback regarding the enemies not getting destroyed every time the player moves towards them. There was also no end-goal in the game, so it lacked a sense of completion at that end. There were other complaints about the elevator only going up instead of down. On a positive note however, there were good reviews of the assets looking nice and player moving just as nice, and even the elevator was considered favourable in the game.
## References
[Sokoban](https://www.kenney.nl/assets/sokoban). _Kenney_. Retrieved March 11, 2021.