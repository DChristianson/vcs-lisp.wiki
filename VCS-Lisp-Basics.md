This tutorial will show you how to write a simple program to add, subtract, multiply or divide two numbers in VCS Lisp. 

In VCS Lisp programs are also called "expressions" so we will often use the word "expression" or "VCS Lisp expression" when talking about programs.

# Step 1. The Web IDE

We're going to be using the [Web IDE](https://dchristianson.github.io/vcs-lisp/). Let's look at the layout.

![image](https://github.com/user-attachments/assets/14de83a3-69b1-4ca5-9f95-158678fee3b7)

* DISPLAY - the current display mode. VCS Lisp starts in CALC mode, which is short for "calculator". For this tutorial we will be using calculator mode.
* EDITOR - this is where you will create your first Lisp program. 
* KEYPAD CONTROLLERS - you will use these to input and run your Lisp program.
* CONSOLE SWITCHES - you can use these to reboot the VCS, select modes and/or halt program execution. 

# Step 2. Reading simple expressions

This is the Lisp expression we are going to write - but before we do that first let's understand how to read it.

![image](https://github.com/user-attachments/assets/df875fa9-7bf4-436c-8447-df4af3b4b0b9)

* The first symbol is an VCS Lisp function, + which stands for addition. This function adds numbers together.
* Functions are followed by arguments:
  * The second symbol (the number 1) is the first argument.
  * The third symbol (the number 2) is the second argument.

All together this is how you tell VCS Lisp "add the numbers 1 and 2". 

There is one other program to look at before we start writing and that is the "null expression" . If you have the IDE open you will see this symbol in the editor:

![image](https://github.com/user-attachments/assets/634a2ebc-53c2-4be4-829b-26c21878b234)

The symbol ∴ is the "end of program" or  "null expression". This is also a valid VCS Lisp program - but one that doesn't do anything. 

# Step 2. Writing a VCS Lisp expression

Press the "OK" button on the left keypad to open an expression editor underneath the current (null) expression.

![image](https://github.com/user-attachments/assets/d1017323-8407-44bb-b42b-142c912d1a4e)

When the editor opens it shows you the currently selected function ∴  Use the "Right" button to move over to "+" and select "OK".

<img width="254" alt="image" src="https://github.com/user-attachments/assets/0314b66d-ea55-4b3a-9925-ea0c713d296f">

<img width="254" alt="image" src="https://github.com/user-attachments/assets/a0bd32d1-cd1a-419b-90d3-6ad797aa5d91">

You've now created VCS Lisp expression containing the (+) function! ...but no arguments. If you try to run this program now it may not return  results.

Let's add two arguments to be added together. Notice that you can use the left and right buttons on the keypad to move the blue cursor between the (+) and the end of the expression. Move to the end of the expression and press "OK", then scroll the editor to the left. Going in this direction will find the numbers 0-9 in the expression editor - go ahead and add "1" by pressing OK, then go back into the editor and add "2".

<img width="372" alt="image" src="https://github.com/user-attachments/assets/cd9034eb-a6d0-4e84-b3a3-a8e44be2fa45">

At the end of this process you should have your first VCS Lisp expression ready to evaluate!

# Step 3. Evaluate!

If you've got this far, the VCS Lisp editor should contain this expression:

<img width="372" alt="image" src="https://github.com/user-attachments/assets/9e625081-6f95-40c8-a40b-3d59c99840ff">

Press "Eval" on the keypad... and the calculator will display the number 3.

<img width="372" alt="image" src="https://github.com/user-attachments/assets/00d82856-7a95-4864-a24d-9b2d7a73a7c9">

Congratulations! You've just become a VCS Lisp programmer!