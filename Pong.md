This is an implementation of Pong in [VCS Lisp](https://github.com/dchristianson/vcs-lisp), a fully self contained LISP interpreter that runs on the Atari 2600.

<img width="806" alt="image" src="https://github.com/user-attachments/assets/6a216927-621f-41e5-a845-83c1e1eb4b8c" />

# Program Listing
This program runs in [GAME](GAME-Mode) mode.

<img width="806" alt="image" src="https://github.com/user-attachments/assets/f68e3b45-5fce-4263-9362-a99a2d26e725" />

Play it on github.io: [VCS Lisp Pong](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiA0KSIsImYiOiIocHJvZ24gKGcgMCkgKGcgMSkgKG1vdmUgMiBhKSAoZiAoaWYgKGN4KSAocmVmbGVjdCkgYSkpKSIsImciOiIobW92ZSBhIChqeCBhKSkiLCJoIjoiIn0sIm1vZGUiOiJnYW1lIn0=)

## Lambda Function

The Lambda function calls F with the argument 4. 4 represents the "left" direction on the keypad, which will send the ball to the left.

## F Function

This is the main game 'loop'. It consists of a sequence of commands:
* Control Player 0 using the G Function
* Control Player 1 using the G Function
* MOVE the Ball (argument 2) in the direction of argument a
* Recursively call F with a new value of a:
  * IF there has been a collision, use the reflected direction
  * ELSE use the value of a

The program will loop infinitely through these steps.

## G Function

This is the player control function. It consists of a single MOVE instruction that reads the current keypad/joystick direction using the JX command.

Next Listing: [Piano](Piano)