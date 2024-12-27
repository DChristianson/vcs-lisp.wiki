This is a number guessing game. Players take turns pressing a key on the keypad. If the other player presses the same key you hear a beep. If they guess wrong you hear a buzz.

# Program Listing

![image](https://github.com/user-attachments/assets/12b1aa37-2d3b-4764-8023-086da5d7d40f)

This program takes advantage of order of evaluation of arguments to gain the side effect of reading the keypad(s) in sequence - first 0, then 1, then (via recursion) 1, then 0... 

Prev Listing: [Squirrel Race](Squirrel-Race)