STAX mode lets you play a puzzle game called the Towers of Hanoi. 

<img width="802" alt="image" src="https://github.com/user-attachments/assets/f753995c-d475-450d-ad24-be7a8f1b621e" />

# The Game
Five disks are stacked on top of each other on the left side of the screen. The goal of is to move all the disks to the right side of the screen obeying the following rules:
* You can move a disk to any one of three stacks: left, center and right.
* You can only move one disk at a time.
* You can only put a disk on top of a larger disk or the ground, never a smaller disk.

For further reading, see [https://en.wikipedia.org/wiki/Tower_of_Hanoi]().

# Commands

## SWAP
The SWAP command moves disks between stacks. It takes two numbers as input:

* The number 0 represents the leftmost stack.
* The number 1 represents the center stack.
* The number 2 represents the rightmost stack.

The order of these arguments does not matter, SWAP will always move the smallest disk from the top of one stack to the other stack:


* SWAP 0, 1 / SWAP 1, 0 moves between the leftmost and center stacks 
* SWAP 0, 2 / SWAP 2, 0 moves between the leftmost and rightmost stacks.
* SWAP 1, 2 / SWAP 2, 1 moves between the center and rightmost stacks.
* SWAP 0, 0 / SWAP 1, 1 / SWAP 2, 2 has no effect


Prev: [SONG](SONG-Mode), Next: [GAME](GAME-Mode)