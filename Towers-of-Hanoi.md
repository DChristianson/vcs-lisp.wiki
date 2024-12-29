This program uses keypad controller 0 to play a puzzle game called the Towers of Hanoi.


<img width="782" alt="image" src="https://github.com/user-attachments/assets/2d72f98b-2c11-42f5-8185-33e73d6f489d" />

# The Game

This program demonstrates [STAX](STAX-Mode) mode.

Five disks are stacked on top of each other on the left side of the screen. The goal is to move all the disks to the right side of the screen obeying the following rules:

* You can move a disk to any one of three stacks: left, center and right.
* You can only move one disk at a time.
* You can only put a disk on top of a larger disk or the ground, never a smaller disk.

The keypad controls require you to press two keys in sequence to move a disk between the stacks. The order you press the keys doesn't matter, whichever is the smallest disk is moved to the appropriate stack.

* Press the 1 key and the 2 key (in any order, but not at the same time): move the smallest disk between the leftmost stack and the center stack. 
* Press the 1 key and the 3 key (in any order, but not at the same time): move the smallest disk between the leftmost stack and the rightmost stack.
* Press the 2 key and the 3 key (in any order, but not at the same time): move the smallest disk between the center stack and the rightmost stack.

# Program Listing

<img width="388" alt="image" src="https://github.com/user-attachments/assets/f45ca4c3-d458-4fd1-a42d-9d8884354687" />

Play it on github.io: [Towers of Hanoi](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIobG9vcCAxIChzd2FwIChmKSAoZikpKSIsImYiOiIoZGVjIChreCAwIDEpKSIsImciOiIiLCJoIjoiIn0sIm1vZGUiOiJzdGF4In0=)

## Lambda

Lambda uses a loop similar to the [Piano](Piano) example, but this time it uses that loop to call the F function two times.

## F

The F function is used to capture input to the SWAP function from the keypad. SWAP is a STAX-specific function that can perform stack moves in accordance with the rules of the game. However the SWAP function numbers the stacks 0, 1, and 2 - not 1, 2, 3. Therefore the DEC (-1) function is used in conjunction with KEYS. DEC is a function that subtracts 1 from its argument, so 1, 2, 3 becomes 0, 1, 2.

Prev Listing: [Piano](Piano), Next Listing: [Squirrel Race](Squirrel-Race)