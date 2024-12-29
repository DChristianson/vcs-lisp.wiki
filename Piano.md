This program lets you play notes using keypad controller 0 and VCS Lisp's BEEP command.

<img width="782" alt="image" src="https://github.com/user-attachments/assets/fe2cb4ba-d08f-4226-8718-d9f78f828bfa" />


# Program Listing
This program demonstrates [SONG](SONG-Mode) mode.

![image](https://github.com/user-attachments/assets/88ecb177-68e7-4ace-a6c4-38532fe31bc8)

Play it on github.io: [Piano](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIobG9vcCAoYmVlcCAoa3ggMCAxKSAzKSkiLCJmIjoiIiwiZyI6IiIsImgiOiIifSwibW9kZSI6InNvbmcifQ==)

## Lambda

This program uses the loop function to repeatedly call "BEEP" with the results of reading keypad 0. Loop is a special function which will repeat as long as the first argument is true (non zero). 

The "KEYS" command reads keypad input and returns a number 1-12 depending on which key is pressed. It takes two arguments:

* The first argument identifies which controller to read input from.
* The second argument determines whether or not to wait for that input. If given the number 0 it returns immediately with the value 0 even if no key has been pressed. Otherwise it will wait indefinitely and return a number 1-12.

Prev Listing: [Pong](Pong), Next Listing: [Towers of Hanoi](Towers-of-Hanoi)
