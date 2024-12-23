GAME mode lets you create a game of your own design.

<img width="806" alt="image" src="https://github.com/user-attachments/assets/e5469753-a3a3-4dbb-8c3a-95add60fc64f" />

# Commands

## MOVE

Move player or ball.

When given 2 arguments will move the specified object in a direction:
 * Argument 1: Object to move. 0 = Left Player, 1 = Right Player, 2 = Ball
 * Argument 2: Direction to move. Directions are mapped to the same keys as on the keypad: 2 = up, 4 = left, 6 = right, 8 = down, etc.

When given 3 arguments:
 * Argument 1: Object to move.
 * Argument 2: X position from 0-127.
 * Argument 3: Y position from 0-31.

## SHAPE

Change player shapes between two different shapes: 0 = paddles, 1 = squirrels.

## JX

Read the current button pressed on the keypad. Takes one argument 0 = left keypad, 1 = right keypad.

## CX

Check if any objects have collided with each other.

* 1 = Player 0+Ball
* 2 = Player 1+Ball, 
* 4 = Player 0+Player 1 
* 8 = Ball + Edge of screen

## REFLECT

On a collision between the ball and a player or the edge of the screen, returns the reflected ball direction based on the ball's last movement. Takes no arguments.

Prev: [STAX](STAX-Mode)