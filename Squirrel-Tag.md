This is a VCS Lisp "demake" of a popular homebrew game called Pac-Line. The "game" is pretty simple: whenever the Squirrels collide with each other or the ball, a sound plays. Pressing a button on the keypad causes the corresponding squirrel to change directions.

# Program listing

Note the game is very short on space and relies on the "Squirrel Mode" command already having been called (the program takes up too much space to call it during the normal run). If you don't call it you'll be playing "Paddle Tag".

## Setup:

<img width="116" alt="image" src="https://github.com/user-attachments/assets/a4e33644-5121-459f-a158-9c505b8f91b0" />

## Main Program

![image](https://github.com/user-attachments/assets/ce9ea0cf-0a71-4151-a28f-45a999382544)
 
Play it on github.io: [Squirrel Tag!](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiA2IDQpXG4iLCJmIjoiKGYgKGcgMCBhKSAoZyAxIGIpIChiZWVwIChjeCkgMSkpIiwiZyI6IihpZiAoa3ggYSAwKSAoLSAxMCBiKSAobW92ZSBhIGIpKSIsImgiOiIifSwibW9kZSI6ImdhbWUifQ==) (loads main game -  Squirrel spriteset requires executing the size/shape setup)

Prev Listing: [Hanoi Solver](Hanoi-Solver)