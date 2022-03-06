## Game design

Tetris is a video game which does not have any background story included and it’s only objective is to stack tetrominoes (pieces compound by four squares) on top of each other on a ten square long base. These pieces can form up to a total of seven different forms and can be rotated with an angle of ninety degrees by the player.

After stacking enough pieces the player can reach the top of the screen which triggers the game over. In order to avoid that, the player must fill an entire row (the ten squares that it contains) to make it disappear and so that the pieces above it fall down.

In terms of difficulty, the game constantly has the same difficulty, which is to be able to stack the pieces in a way they never reach the top. The thing is, after some time has passed, the game starts giving you less time to place the pieces in order to make the game more challenging. Also, though the game may be seen as infinite, it is not. This is because it has been proved that eventually with the pieces shaped like an ‘S’ or a ‘Z’ that the player places, there will result holes that will not be removable by the player and thus making the player lose.

To make the game, there first has to be defined three important objects, the ground and both walls so that they set a limit for the pieces. Afterwards, an event that spawns the pieces should be made and repeated each time a piece either reaches the ground or touches another piece that doesnt let it go down anymore. It also should start after another event that indicates the 'Game start' starts and end when a piece reaches a certain 'Y' altitude, which would trigger the 'Game over' event. A last event should be added, and it should be triggered when a row is completely full, making that whole row disappear, add points depending on how many rows have been filled and making the pieces above the disappearing row/rows fall.

Another important aspect would be making the pieces. Making them spawn as objects that can be moved wouldn't be a challenge, but when a row is removed, some pieces may be cut in half and create new ones that contain less than four squares.

![Example](https://th.bing.com/th/id/OIP.oLG2NzRg6Gj4GDDA_9W7IgHaFj?pid=ImgDet&rs=1)

_Gameplay screenshot from Tetris NES which shows some pieces composed bye three or less squares_

The game’s controls are really simple, it only uses five different buttons. Two of them are used to rotate the pieces, one to rotate it clockwise and another one to rotate it in the other direction. The third button is used to make the pieces fall faster in case the player already has already decided where he wants the piece to be. The last two are used to move the pieces either to the left or to the right.
