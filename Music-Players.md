The following three programs all make use of list processing operators.

# Program 1: Music Player

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1002bbfa-8fdc-454c-aa39-57b7bc5370fa"/>

This program "plays" a list of notes. The Lambda function builds a list using the "quote" operator. Quote lets you build an expression without evaluating it, in this case the expression is a list of four numbers.

The F function traverses the list using the traditional Lisp commands CAR and CDR and uses the elements of the list as inputs to the BEEP command. CAR and CDR operate on list elements: CAR (historically, "Contents of Address Register") retrieves the element at the head of a list, CDR (aka "Contents of Decrement Register") retrieves the "rest" of the list. 

Play it on github.io: [Music Player](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiAoJyAxIDIgMyA0KSkiLCJmIjoiKGlmIGEgKHByb2duIChiZWVwIChjYXIgYSkgMykgKGYgKGNkciBhKSkpKSIsImciOiIiLCJoIjoiIn0sIm1vZGUiOiJzb25nIn0=)

# Program 2: Echo

This function takes two notes input by the user, then plays them backwards. It does this by building a list of notes dynamically using CONS ("construct").
 
<img width="300" alt="image" src="https://github.com/user-attachments/assets/917ec9f8-4c3d-499d-bc4d-405e77dd3414"/>

Note about CONS: if you call CONS too much you will run out of space and the program will reset. Calling CONS causes space to be allocated from the heap - which only has room for 32 "cells" of program. At the end of the program run (or if you reset) that space will be recovered - but not while the program is running. 

Play it on github.io: [Echo](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiAoZyAoZyAoJykpIiwiZiI6IihpZiBhIChwcm9nbiAoYmVlcCAoY2FyIGEpIDMpIChmIChjZHIgYSkpKVxuIiwiZyI6Iihjb25zIChreCAwIDEpIGEpXG4iLCJoIjoiIn0sIm1vZGUiOiJzb25nIn0=)

# Program 3: Meta Player

This function plays music by evaluating a function supplied as an input. Instead of supplying an expression containing numbers, we supply a quoted expression "(* a a)". This is then executed in a loop with the APPLY operator starting with the number 0 and counting up continuously.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/503b3a20-1e30-4127-ad87-c4ad87b4ee23"/>

Try inputting new functions! Just note that any variable referenced in a quoted expression is not evaluated until the APPLY operator is provided (if you are familiar with programming languages, VCS Lisp does not have closures).

You'll also note this program slows down as it runs - this is because the multiply operator was implemented in a highly simplified way and larger numbers take longer and longer to multiply together.

Play it on github.io: [Meta Player](https://dchristianson.github.io/vcs-lisp/#eyJwcm9qZWN0IjoiIiwiZnVuY3Rpb25zIjp7InJlcGwiOiIoZiAoJyAqIGEgYSkgMCkiLCJmIjoiKHByb2duIChiZWVwIChhcHBseSBhIGIpIDMpIChmIGEgKCsgYiAxKSkpIiwiZyI6IiIsImgiOiIifSwibW9kZSI6InNvbmcifQ==)

Prev Listing [Guessing Game](Guessing-Game), Next Listing: [Flappy Pong](Flappy-Pong)