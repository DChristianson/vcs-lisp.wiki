Welcome to the vcs-lisp wiki!

VCS Lisp is an implementation of the Lisp programming language for the Atari 2600, a second generation home video game console. 

In its day Atari marketed and sold a version of the Basic programming language, but there were limits:

* The machine has very little memory even compared to contemporary home computers: only 128 bytes of RAM, and early game cartridges like __Basic Programming__ only had 4K addressable ROM. These limits would be only be raised later with expansions built into the game cartridges themselves.
* The machine has no built-in support for displaying text or even a way to buffer screen data; any program written for the machine has to be prepared to programatically draw all graphics, line by line using the TIA (Television Interface Adapter). This process is called "Racing the Beam".

The __Lisp Programming__ cartridge is built to target the same 4K cartridge format as Atari's original __Basic Programming__ cartridge, so it also has some limitations:

 * Programs are limited to just 32 Lisp "cells" - just enough to create some clever behaviors from simple logical expressions.
 * Stack height is limited to just about 32 bytes - enough for just a few levels of function calls in a language that encourages function calls and recursive function calls in particular. Optimizations are employed to allow infinite tail recursion.
 * In order to match the capabilities of TIA graphics, VCS Lisp has its "beam racing" way of displaying and editing programs that differs from conventional Lisp notation.
 * List creation and processing are supported - but memory management is constrained to only happen at specific times.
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



