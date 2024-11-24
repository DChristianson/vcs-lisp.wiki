This tutorial explains how to work with nested expressions. Nested expressions allow you do create complex calculations by feeding the results of one expression to another.

## Step 1: Creating a nested expression

We are going to start with our basic "add 1 to 2" expression and add a nested expression.

First, use expression editor to change the first argument to an X (multiplication symbol).

<img width="372" alt="image" src="https://github.com/user-attachments/assets/f65eedc1-a43b-4cb4-b953-dd8ad12813e1">

When you press "OK" on the keypad you will see the display change dramatically!

<img width="372" alt="image" src="https://github.com/user-attachments/assets/71770a09-7d3a-479e-b299-eca638140e8b">

This is what happened: Any time you use a function as an argument to another function, the VCS Lisp editor will automatically create a nested expression, and will display all the arguments vertically in order to let you edit those expressions. Ultimately the result of evaluating the nested expression will be used as an argument to the original expression. 

Using the expression editor to move, add arguments to the nested expression:

<img width="372" alt="image" src="https://github.com/user-attachments/assets/7fbffdc9-b1a4-4410-8723-72bc4d59f77f">

We read this as "multiply 3 by 4, then add that value to 2".

If you press "eval" you should see the result... 14!

## Step 2: Going further...

Nested expressions can also be nested... as long as the VCS has memory to support. How complicated can you make your calculation?

<img width="372" alt="image" src="https://github.com/user-attachments/assets/542bc0ce-87dd-4ebe-87cb-ebb0232a7fa1">

## Note: Deleting nested expressions

Any time you change the head of an expression from a function back to a number or to the null reference, the editor automatically removes the expression. 



