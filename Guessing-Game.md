This is a number guessing game. Players take turns pressing a key on the keypad. If the other player presses the same key you hear a beep. If they guess wrong you hear a buzz.

# Program Listing

![image](https://github.com/user-attachments/assets/12b1aa37-2d3b-4764-8023-086da5d7d40f)

This program takes advantage of order of evaluation of arguments to gain the side effect of reading the keypad(s) in sequence - first 0, then 1, then (via recursion) 1, then 0... 

Play it on github.io: [Guessing Game](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiAwIDEpIiwiZiI6Iihwcm9nbiAoZyAoPSAoa3ggYSAxKSAoa3ggYiAxKSkpXG4gIChmIGIgYSkpIiwiZyI6IihpZiBhIChiZWVwIDUgMykgKGJlZXAgOSA1KSkiLCJoIjoiIn0sIm1vZGUiOiJjYWxjIn0=)

# Variation: Musical Guessing Game

This version "plays" the key pressed by the first player before the second player has to guess. Note that key 9 *is* the buzz sound, and 10, 11 and 12 repeat notes 0, 1 and 2. 

![image](https://github.com/user-attachments/assets/c1b60ccf-e1f6-4fb7-aa23-7fcbf1884834)

Play it on github.io: [Musical Guessing Game](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiAwIDEpIiwiZiI6Iihwcm9nblxuICAoYmVlcCAoZyAoYmVlcCAoa3ggYSAxKSAzKSAoa3ggYiAxKSkgNClcbiAgKGYgYiBhKSkiLCJnIjoiKGlmICg9IGEgYikgYSA5KSIsImgiOiIifSwibW9kZSI6ImNhbGMifQ==)

Prev Listing: [Squirrel Race](Squirrel-Race), Next Listing: [Music Players](Music-Players)