This tutorial will show you how to write a simple program to add, subtract, multiply or divide two numbers in VCS Lisp. 

In VCS Lisp programs are also called "expressions" so we will often use the word "expression" or "VCS Lisp expression" when talking about programs.

# Step 1. The Web IDE

We're going to be using the [Web IDE](https://dchristianson.github.io/vcs-lisp/). Let's look at the layout.

![image](https://github.com/user-attachments/assets/64ecb52f-b94c-4e8c-9224-78bb26fb967c)

* DISPLAY - the current display mode. VCS Lisp starts in CALC mode, which is short for "calculator". For this tutorial we will be using calculator mode.
* EDITOR - this is where you will create your first Lisp program. 
* KEYPAD CONTROLLERS - you will use these to input and run your Lisp program.
* CONSOLE SWITCHES - you can use these to reboot the VCS, select modes and/or halt program execution. 

# Step 2. Reading simple expressions

This is the Lisp expression we are going to write - but before we do that first let's understand how to read it.

<img width="186" alt="image" src="https://github.com/user-attachments/assets/146f5ec6-7244-4cc4-9ed3-02383eb26b00">

All together this is how you tell VCS Lisp "add the numbers 1 and 2". 

* The first symbol is the _cell_ symbol. It is used to show the start of an expression.
* The second symbol is a VCS Lisp function, + which stands for addition. This function adds numbers together.
* The function is then followed by two arguments
  * The third symbol (the number 1) is the first argument to the addition function.
  * The fourth symbol (the number 2) is the second argument to the addition function.

There is one other program to look at before we start writing and that is the "null expression" . If you have the IDE open you will see this symbol in the editor:

![image](https://github.com/user-attachments/assets/634a2ebc-53c2-4be4-829b-26c21878b234)

The symbol ∴ is the "end of program" or  "null expression". This is also a valid VCS Lisp program - but one that doesn't do anything. 

# Step 2. Writing a VCS Lisp expression

To write an expression you need to use the keypads. This is what they look like:

<img width="473" alt="image" src="https://github.com/user-attachments/assets/50acb0e1-3dca-4396-8b5f-57c28e2df93f">

The left keypad is used to move around in the editor while the right keypad is used to enter data. To start, press the '+' button on the right keypad - this creates the start of your expression. 

Let's add two arguments to the end of this expression:

First use the directional buttons on the left keypad to move the blue cursor between the (+) and the end of the expression.

<img width="100" alt="image" src="https://github.com/user-attachments/assets/24bfcd64-b495-4ada-9fe2-9586a565ec12">
<img width="38" alt="image" src="https://github.com/user-attachments/assets/fd0b764f-1797-499f-a7c5-da9c8d726a5b">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/457239eb-f420-4adb-9865-4b9b3dea784f">
<img width="38" alt="image" src="https://github.com/user-attachments/assets/247758a7-7da0-41d3-9c02-ca5d7e77754e">
<img width="100" alt="image" src="https://github.com/user-attachments/assets/3eeae28c-21d1-466f-90f0-87323e74e960">

Now press the shift key "*/#/f/&"... You'll see the cursor change color and the right keypad will change to show numbers instead of arithmetic functions. 

<img width="231" alt="image" src="https://github.com/user-attachments/assets/e634e4f4-9a20-4e6b-9efb-19afa488c2fc">

You can keep pressing the shift button to see all the available functions but for now, let's stick with numbers. Just type 1, then 2. Once you've done this you should have your first VCS Lisp expression ready to evaluate!

<img width="372" alt="image" src="https://github.com/user-attachments/assets/cd9034eb-a6d0-4e84-b3a3-a8e44be2fa45">

# Step 3. Evaluate!

If you've got this far, the VCS Lisp editor should contain this expression:

<img width="372" alt="image" src="https://github.com/user-attachments/assets/9e625081-6f95-40c8-a40b-3d59c99840ff">

Press "Eval" on the keypad... and the calculator will display the number 3.

<img width="372" alt="image" src="https://github.com/user-attachments/assets/00d82856-7a95-4864-a24d-9b2d7a73a7c9">

Congratulations! You've just become a VCS Lisp programmer!