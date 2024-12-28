The following three programs all make use of list processing operators.

# Program 1: Music Player


This program "plays" a list of notes. The Lambda function builds a list using the "quote" operator. Quote lets you build an expression without evaluating it, in this case the expression is a list of four numbers.

The F function traverses the list using the traditional Lisp commands CAR and CDR and uses the elements of the list as inputs to the BEEP command. CAR and CDR operate on list elements: CAR (historically, "Contents of Address Register") retrieves the element at the head of a list, CDR (aka "Contents of Decrement Register") retrieves the "rest" of the list. 


# Program 2: Echo

This function takes two notes input by the user, then plays them backwards. It does this by building a list of notes dynamically using CONS ("construct").
 

Note about CONS: calling CONS causes space to be allocated from program space - which only has room for 32 "cells" of program. At the end of the program run (or if you reset) that space will be recovered - but not while the program is runnning.

￼


# Program 3: Meta Player

 

This function plays music by evaluating a function supplied as an input. Instead of supplying an expression containing numbers, we supply a quoted expression "(* a a)". This is then executed in a loop with the APPLY operator starting with the number 0 and counting up continuously.

Try inputting new functions! Just note that any variable referenced in a quoted expression is not evaluated until the APPLY operator is provided (to get technical, if you are familiar with programming languages, VCS Lisp does *not* have closures. The closest you can get is you *could* theoretically build an expression with CONS and evaluate it - if you can find enough room).
You'll note the program slows down as it runs - this is because the multiply operator was implemented in a highly primitive way using addition - and performs one addition per frame.

￼
