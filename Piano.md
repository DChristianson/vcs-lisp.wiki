Festivus of VCS Lisp Day 2: Piano

This program lets you play notes using keypad controller 0 and VCS Lisp's BEEP command.



# Program Listing
This program demonstrates [SONG](SONG-Mode) mode.

<img width="391" alt="image" src="https://github.com/user-attachments/assets/833928ad-5e0e-4eeb-8ee0-03566eda4f75" />


## Lambda

Lambda uses the loop function to repeatedly call "F" with the results of reading keypad 0. Loop is a special function which will repeat as long as the first argument is true (non zero). 

## F

The F function uses "?" (the IF function) to only play a note if there is no key press, which reduces the window of time to react to input.

Prev: [Pong](Pong) Next: [Towers of Hanoi](Towers-of-Hanoi)
