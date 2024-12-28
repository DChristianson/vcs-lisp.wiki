# Numeric Functions

## *
<dl>
<dt>Name</dt><dd>multiply</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(* a b)</dd>
</dl>
The * function computes the value of a * b.

## +
<dl>
<dt>Name</dt><dd>add</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(+ a b)</dd>
</dl>
The + function computes the value of a + b.

## -
<dl>
<dt>Name</dt><dd>subtract</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(- a b)</dd>
</dl>
The - function computed the value of a - b.

## /
<dl>
<dt>Name</dt><dd>divide</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(- a b)</dd>
</dl>
The / function dividesvide the first argument by the second.

## %
<dl>
<dt>Name</dt><dd>modulo</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(% a b)</dd>
</dl>
The % function returns the remainder of a divided by b.

## dec
<dl>
<dt>Name</dt><dd>decrement</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(dec a)</dd>
</dl>
The dec function subtracts 1 from its argument. It is shorthand for (- a 1).

# Boolean Functions

## =
<dl>
<dt>Name</dt><dd>equals</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(= a b)</dd>
</dl>
The equals function turns 1 if a and b are equal to each other, otherwise returns 0.

## >
<dl>
<dt>Name</dt><dd>greater than</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(> a b)</dd>
</dl>
Returns 1 if a is a value strictly greater than b, otherwise returns 0.

## <
<dl>
<dt>Name</dt><dd>less than</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(< a b)</dd>
</dl>
Returns 1 if a is a value strictly less than b, otherwise returns 0.

## &
<dl>
<dt>Name</dt><dd>boolean and</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(& a b)</dd>
</dl>
Returns 1 if both a and b are greater than 0, otherwise returns 0.

## |
<dl>
<dt>Name</dt><dd>boolean or</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(| a b)</dd>
</dl>
Returns 1 if either a or b are greater than 0, otherwise returns 0.

## !
<dl>
<dt>Name</dt><dd>boolean not</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(! a)</dd>
</dl>
Returns 0 if a is greater than 0. Returns 1 if a is equal to 0.

# List Functions

## cons
<dl>
<dt>Name</dt><dd>construct list pair</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(cons a b?)</dd>
</dl>
This operation is used to build lists by creating list pairs. The first argument can be any data type: number, symbol, or even another list. The second argument is optional. If provided it should be another list - either the result of a cons, or a quoted list.

## car
<dl>
<dt>Name</dt><dd>car</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(car a)</dd>
</dl>
Return the first element of the first list pair.

## cdr
<dl>
<dt>Name</dt><dd>cdr</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(cdr a)</dd>
</dl>
Return the second list pair of a list, or null if there are no more pairs in the list.

# Game Functions

## beep
<dl>
<dt>Name</dt><dd>beep</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(beep a b)</dd>
</dl>
Play a musical note. The first argument is a number from 0-8 and represents a note on the musical scale. The second argument defines the duration of the note in clock ticks and can be any number from 0-999.

## stack
<dl>
<dt>Name</dt><dd>stack</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(stack a b)</dd>
</dl>
Move a disk from stack a to stack b.

## move
<dl>
<dt>Name</dt><dd>move object</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(move a b c d?)</dd>
</dl>
Move player or ball. b = direction (up, down, left, right, xy), c = value (amount, x), d = value (momentum, y)

## sqrl
<dl>
<dt>Name</dt><dd>change player shape</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(sqrl a)</dd>
</dl>
Setting the value of a to true turns on "squirrel mode": when in game mode, the paddles will be replaced by squirrels.

## joystick
<dl>
<dt>Name</dt><dd>read joystick direction</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(joystick a)</dd>
</dl>
Read the currently pressed keypad key. Returns a value from 1-12.

## keys
<dl>
<dt>Name</dt><dd>keypad input</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(keys a b)</dd>
</dl>
Reads a single push from the keypad. When a key has been pressed it returns a value from 1-12. If the second argument is 0, will return immediately with the value 0 if no key has been pressed. If the second argument is nonzero, this function will wait until it sees a keypress.

## collide
<dl>
<dt>Name</dt><dd>detect collision</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(collide)</dd>
</dl>
Detects collisions. Returns collision type (1 = p0/ball, 2 = p1/ball, 4 = p0/p1, 8 = ball/playfield).

## reflect
<dl>
<dt>Name</dt><dd>compute ball direction after collision</dd>
<dt>Type</dt><dd>function</dd>
<dt>Usage</dt><dd>(reflect)</dd>
</dl>
After a collision, returns direction of ball travel .

# Special Functions

## apply
<dl>
<dt>Name</dt><dd>apply</dd>
<dt>Type</dt><dd>special</dd>
<dt>Usage</dt><dd>(apply a b c d)</dd>
</dl>
Apply the list referenced by the first argument as if it were a function

## quote
<dl>
<dt>Name</dt><dd>quote</dd>
<dt>Type</dt><dd>special</dd>
<dt>Usage</dt><dd>'(...)</dd>
</dl>
The quote symbol is used to create static lists without evaluating them as code.

## if
<dl>
<dt>Name</dt><dd>if</dd>
<dt>Type</dt><dd>special</dd>
<dt>Usage</dt><dd>(if a b c)</dd>
</dl>
If is a special function. If the first argument is true will return the result of evaluating the second argument. Otherwise it will return the result of evaluating the third argument.

## loop
<dl>
<dt>Name</dt><dd>loop</dd>
<dt>Type</dt><dd>special</dd>
<dt>Usage</dt><dd>(loop a ...)</dd>
</dl>
Loop is a special function the repeatedly evaluates its arguments in a loop. It will only exit if the first argument returns false.

## progn
<dl>
<dt>Name</dt><dd>progn</dd>
<dt>Type</dt><dd>special</dd>
<dt>Usage</dt><dd>(progn a b ...)</dd>
</dl>
Progn evaluates its arguments in order and returns the value of the last argument.