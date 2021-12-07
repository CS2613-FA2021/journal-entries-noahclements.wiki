# Introduction

The following journal entry is organized as follows:
1. Syntax and Semantics
2. Arithmetic
3. Functions
4. Conditionals
5. Looping
6. Object Oriented Programming
7. More Topics
8. More Topics
9. More Topics
10. Extra Notes

# Syntax and Semantics

Variables in Matlab do not have to be defined, meaning that the compiler will automatically interpret the variable and returns the result.
Semicolons are not necessarily required in Matlab. If you decide not to add a semi-colon after the end of statement, Matlab will output the result.

Comments in Matlab are done by using "%"

    x = 5 + 5;
    y = x - 2
    % output: y = 8


Racket's most unique feature is prefix notation, where the operation is placed before any varibables, functions, etc. 
Any statements must be put between brackets.

`(-5 3.0) ; -> 2.0`

Besides the most obvious operators (+, -, /, *, %), there are almost endless operators to choose from with racket

Recursion is done quite effectively in Racket compared to other languages, and doesn't take that much time to understand its behaviors.

`(define (factorial n) (if (= n 1) 1 (* n (factorial (- n 1)))))`

# Built In Data Structures

# Under The Hood

# Supported Paradigms

# Personal Opinion

I believe Racket is an interesting and unique language, however, not that amusing to program in compared to other languages.
The syntax and structure of the language was very confusing and intimidating to approach at first, and the only thing that was really helping me out were the examples provided on D2L. Compared to Python and Java, Racket is much more complicated and shouldn't be used for programs or executables. I enjoyed learning a completely different structure and format of programming language, but I don't think I would ever use this in the future. It's neat, but seems obsolete.