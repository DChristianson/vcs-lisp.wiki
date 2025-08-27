### Design Constraints

VCS Lisp was built to fit within the design constraints of early Atari 2600 cartridges (i.e. without the benefit of having additional RAM or ROM built into the cartridge)

 * User programs must execute using the machine's native 128 _bytes_ of RAM. 
 * The VCS has limited support for displaying text or bitmap graphics. All graphics must be drawn one line at a time in sync with the graphics hardware ("beam racing"). 
 * The entire language and development environment had to be implemented in 4K of ROM, the same amount used by Atari's original __Basic Programming__ cartridge.

This has resulted in a reduced feature set:

 * Programs are limited to just 32 Lisp "cells".
 * Stack height is limited to just about 32 bytes. Tail recursion optimization allows programs to recurse infinitely.
 * A custom Lisp notation was developed to match the Atari's display constraints.
 * List creation is supported - but fully automatic garbage collection is not.
 * Passing of functions as arguments is supported - but closures are not.

### Data structures

```
       Cell
        |
     --------
    |        |       
  Pair     Number  
```

The fundamental data structure in vcs-lisp is the cell. 

 - A cell is 2 bytes wide and represents either a number or a pair. 
 - Pairs have a head (car) and tail (cdr). 
  - The head can contain either a symbol or a reference to another cell
  - The tail must be a reference to another pair or the null reference
 - Numbers are a special type of pair that repurposes the car and cdr to encode a 3 digit decimal number.

The cell concept is borrowed directly from [PicoLisp](https://picolisp.com) but resized to live in the world of Atari 2600:

- Because there are only 128 bytes of RAM available, using 1 byte for references is more than adequate to address every possible RAM location.
- Using BCD for numbers, and then limiting them to 3 digits saves a lot of time and space as well
 - Displaying character graphics on the Atari 2600 requires specialized code, so having to deal with only three digits allows us to simplify the display kernel dramatically. 
 - Avoiding expensive conversions that have to be done to convert to/from binary formats further simplifies the code and saves significant time and space.

### Cell and Symbol References

Each byte of a pair can contain a reference to another cell, a reference to a symbol, or the null reference.

```
  10xxxxx0 - cell reference (5 significant bits - 32 cells in total)
  11xxxxxx - symbol reference (6 significant bits - 64 symbols in total)
  00000000 - null pointer (when seen in the cell cdr, if seen in the car implies the cell is a number)
```

Cell references start at hex value $80. Coincidentally, we locate the cell heap at address $80 - so that the zeropage address of a cell on the heap *is* its cell reference. 

Symbol references start at hex value $C0. Similar to how cell references line up with heap addresses, we try to manipulate the start address of data tables for symbol lookups to start at $C0.

There are some unused bits in these schemes (very wasteful...)
- We manipulate the 7th bit of a cell reference to allow operations that operate on cells to manipulate off-heap data.
- We manipulate the 0th bit of a cell reference to perform operations that reference the car of a cell as if it were the cdr (and vice versa).

### Memory Layout

The following memory locations hold the contents of the Lisp program and execution stack

```
heap             ds 64 ; the heap contains all program memory, organized into 32 2-byte cells
free             ds 1  ; this points to the linked list of free cells on the heap
repl             ds 1  ; this points to an expression that we want the evaluator to execute
                       ; repl mode allows the user to edit this expression
f0...f2          ds 3  ; there are three user assignable expressions
                       ; each one points to a cell in the heap
                       ; repl mode allows the user to edit these expressions
accumulator      ds 2 ; the result accumulator
eval_next        ds 1 ; the next action to take
                      ; if negative, it is a reference to the next expression to evaluate
                      ; if 1, then return from the current frame
                      ; if 2, then execute as a conditional test
                      ; if 3, then execute a sequence in place
eval_env         ds 1 ; pointer to beginning of stack for calling frame
eval_frame       ds 1 ; pointer to beginning of stack for current frame
```

### Execution Examples

```
Example: evaluating function call arguments prior to calling the function itself
--------------------------------------------------------------------------------
eval_next  = pointer to args that haven't been evaluated ...(arg2 arg3)
eval_env   = FP+2/+3 previous eval_next
             FP+1/+2 previous eval_frame
             FP+1    previous eval_env (optional)
eval_frame = FP+0    function symbol
             FP-1    arg0 lsb / cdr
             FP-2    arg0 msb / car
             FP-3    arg1 lsb / cdr
             FP-4    arg1 msb / car
        SP = FP-5    ... top of stack

Example: evaluating a function call after all arguments have been evaluated
---------------------------------------------------------------------------
eval_next  = #1 (return - when done, return value to calling frame)
eval_env   = FP+2  previous eval_next
             FP+1  previous eval_frame
eval_frame = FP+0  function symbol
             FP-1  arg0 lsb / cdr
             FP-2  arg0 msb / car
        SP = FP-3    ... top of stack

Example: evaluating a test (if) statement 
--------------------------------------------------
eval_next  = #4 (test - use value of first arg to choose the next arg to evaluate)
eval_env   = FP+2  previous eval_next
             FP+1  previous eval_frame
eval_frame = FP+0  ...(arg1 arg2)
             FP-1  arg0 lsb / cdr
             FP-2  arg0 msb / car
        SP = FP-3    ... top of stack

Example: evaluating a progn statement 
--------------------------------------------------
eval_next  = #6 (progn - evaluate all args, return value of last arg)
eval_env   = FP+2  previous eval_next
             FP+1  previous eval_frame
eval_frame = FP+0  prog list ...(arg1 arg2...)  ==> replace with (arg2...)
             FP-1  arg0 lsb / cdr : ignore
             FP-2  arg0 msb / car ; ignore
        SP = FP-3    ... top of stack, set back to FP+0 and eval arg1

Example: evaluating a loop statement 
--------------------------------------------------
eval_next  = #5/7 (loop - evaluate test condition, loop until done)
eval_env   = FP+3  previous eval_next
             FP+2  previous eval_frame
             FP+1  loop list (arg0 arg1 ...)
eval_frame = FP+0  prog list ...(arg1 arg2) ==> replace with (arg2...)
        SP = FP-1  ... top of stack
```

### Memory Allocation and Garbage Collection

Originally, the cons operation was not implemented and garbage collection only had to deal with users editing expressions, done via depth first traversal of free'd cells. 

Adding the cons function created the need to do garbage collection based on the actions of a running program. What's been implemented is an extremely primitive mark/sweep - only without the marking (sweep/sweep?). We also only perform GC on program exit back to the editor - which avoids having to look for live references to the heap in the stack.

The algorithm is as follows:

* Walk backwards through the heap, checking each cell to see if any other cell references it, or if it is referenced as a user defined function. 
* If a reference is found, move on to check the next cell.
* If no references are found, free the cell and *start the entire process over at the back end of the heap*. 
* Since this is the Atari 2600 - any time we complete a check/free operation, we also take a break to draw the screen.
* Once the top of the heap has been checked, return control back to the editor.

This method uses a *lot* of cycles but very few instructions and very little RAM. 
