Welcome to the vcs-lisp wiki!

__Lisp Programming__ is an implementation of the Lisp programming language for the Atari 2600 (aka the Atari Video Computer System), a second generation home video game console. 
targets the same 4K cartridge format as , with the following limitations.

 * All code must execute within the machine's native 128 _bytes_ of RAM
 * The VCS has limited support for displaying text or bitmap graphics. All graphics must be drawn line by line ("beam racing"). 
 * ROM size must not exceed the 4K used by Atari's original __Basic Programming__ cartridge.

This has resulted in a reduced feature set:
 * Programs are limited to just 32 Lisp "cells".
 * Stack height is limited to just about 32 bytes. Tail recursion optimization allows programs to recurse infinitely.
 * A custom Lisp notation was developed to match machine's display constraints.
 * List creation is supported - but fully automatic garbage collection is not.
 * Passing of functions as arguments is supported - but closures are not.

# Introduction
* [VCS Lisp Basics](VCS-Lisp-Basics)
* [Nested Expressions](Nested-Expressions)
* [Numeric Expressions](Numeric-Expressions)
* [User Defined Functions](User-Defined-Functions)

# Game Modes
* [CALC](Calc-Mode)
* [SONG](Song-Mode)
* [STAX](Stax-Mode)
* [GAME](Game-Mode)

# Festivus of VCS Lisp 2024

7 days worth of example programs to educate and amuse.

* Day 1: [Pong](Pong)
* Day 2: [Piano](Piano)
* Day 3: [Towers of Hanoi](Towers-of-Hanoi)
* Day 4: [Squirrel Race](Squirrel-Race)
* Day 5: [Guessing Game](Guessing-Game)
* Day 6: [Music Players](Music-Players)
* Day 7: [Flappy Pong](Flappy-Pong)
* Bonus: [Hanoi Solved](Hanoi-Solved)
* Bonus: [Squirrel Tag](Squirrel-Tag)

# Further Reading

* [Function Reference Guide](Reference-Guide)
* [Implementation Details](Implementation-Details)



