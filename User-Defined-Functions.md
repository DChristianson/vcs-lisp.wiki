One of the most powerful features of VCS Lisp is the ability to create new functions. In this example we will create a user defined function to compute the square of any number.

## Step 1. Computing squares the harder way.

The square of a number is just that number multiplied by itself. The square of 2 is 2 * 2 = 4... the square of 3 is 3 * 3 = 9, and so on. If you have followed the earlier examples you can already compute the square of 4 like so...

<img width="372" alt="image" src="https://github.com/user-attachments/assets/e112a02d-03e5-4626-9743-2340d8429c92">

However, if you've been following the earlier examples you know that if you want to change this equation to compute the square of 5, or 6, or any other number you have to edit the equation twice, changing each argument to match the number you are trying to square. VCS Lisp has a way you can change both at the same time with user defined functions.

## Step 2. Access the function definitions.

VCS Lisp can store up to three user defined functions, named F, G and H. To access them just press the "E/F/G/H" key on the keypad and you'll see the color and name of the editor change each time.

<img width="202" alt="image" src="https://github.com/user-attachments/assets/742d796e-bff8-48ce-a943-8df785c57237">
<img width="202" alt="image" src="https://github.com/user-attachments/assets/11298d9f-25fb-463e-a046-b543fe86e5a7">
<img width="202" alt="image" src="https://github.com/user-attachments/assets/b40c7cb5-128c-44e4-a019-c3d771015532">

Each of these acts as an editor for a user defined function expression, that you can call from "E" - the "EVAL" expression.

## Step 3. Write the square function

Cycle to "F" and construct the following expression:

<img width="806" alt="image" src="https://github.com/user-attachments/assets/1d489f5b-b194-40f5-ae50-53074d3b6259">

Here we construct the expression "multiply a by a" where "a" is a special variable symbol used to represent the first argument passed to the "F" function. By referencing it twice we have created an expression that captures the essence of the square function - multiple a number by itself. 

### Note: VCS Lisp also defines variables for the second, third and fourth arguments - "b", "c", and "d". To go beyond four arguments is also possible, but we'll cover that later.

## Step 4. Compute squares the easier way.

Cycle back to E ("EVAL") and create a call to F with a single argument - 5:

<img width="806" alt="image" src="https://github.com/user-attachments/assets/50d316e7-1535-4c1f-bd26-ff81a0eafb23">

You have successfully created and used a user defined function!

