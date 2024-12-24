

<img width="391" alt="image" src="https://github.com/user-attachments/assets/833928ad-5e0e-4eeb-8ee0-03566eda4f75" />

This program lets you play a song using keypad 0. In music mode you'll see notes light up as you press keys..

# Notes

This program uses the loop function to repeatedly call "F" with the results of reading keypad 0. Loop is a special function which will repeat as long as the first argument is true (non zero). 

The F function uses "?" (the IF function) to only play a note if there is no key press, which reduces the window of time to react to input.
