# Introduction

The following journal entry is organized as follows:
1. Syntax and Semantics
2. Arithmetic
3. Functions
4. Conditionals
5. Looping
6. Insights
7. References


# Syntax and Semantics

Variables in Matlab do not have to be defined, meaning that the compiler will automatically interpret the variable and returns the result.
Semicolons are not necessarily required in Matlab. If you decide not to add a semi-colon after the end of statement, Matlab will output the result.

Comments in Matlab are done by using "%"

    x = 5 + 5;
    y = x - 2
    % output: y = 8

# Arithmetic

Arithmetic operations are relatively similar to other programming languages that we have studied during the course. 

    

Since Matlab is a Matrix-oriented language, a lot of arithmetic operations are done using functions and putting the array/matrices in the parameters.

    A = [2 4 4];
    sum(A) % output: 10
    
If you wanted to multiply two variables, you would do:

    4 .* 2 
    % output: 8

If you wanted to multiply two matrices, you would do:

    A = [4]
    B = [2]
    A * B % output: 8

# Functions

Functions are created with the syntax:

`function [y1,...,yN] = myfun(x1,...,xM)`

This would declare a function called "myFun" that accepts inputs x1 to xM and returns outputs y1 to yN. The function must be closed with "end".

    function [m,s] = stat(x)
        n = length(x);
        m = sum(x)/n;
        s = sqrt(sum((x-m).^2/n));
    end


# Conditionals

Conditional statements are quite similar to python, where it is done via spaces or tabs and doesn't require much work. The only difference is that it requires an "end" to close off the condition.

    % Generate a random number
    a = randi(100, 1);

    % If it is even, divide by 2
    if rem(a, 2) == 0
        disp('a is even')
        b = a/2;
    end

You can also use Switch instead of if statements if you prefer:

    % Generate a random number
    a = randi(100, 1);
    r = rem(a, 2)
    % If it is even, divide by 2
    switch r
        case 0
            disp('a is even')
            b = a/2;
        otherwise
            disp('a is not even')
    end


# Looping

Loops are also similar to python, and require "end" to close the loop.

For Loop:

    for n=1:5
        disp(n)
    end

While Loop:

    n = 5;
    while n < 1
        disp(n)
        n = n - 1;
    end


# Insights

I believe Matlab is a very interesting language that I could very likely get lost in if I was involved in Data Analytics. It was a bit of a struggle at the beginning to understand the syntax and how every piece could come together to solve the question. Once I figured out how to retrieve and modify data from matrices/cells/tables, I was past the major learning curve and it was mostly smooth sailing from there. I did enjoy learning this language and creating the graphs (I am more of a visual/hands-on learner) from provided data as it gave me a good challenge. While the language was fun to learn and play around with, I don't think it would be a good first programming language. Matlab is largely focused around data analytics and matrices, which would not provide the full scope and possibilities of what a programming language such as Python or Java can do. I don't see myself ever using this in the future since I don't see myself pursuing data analytics jobs, however it is quite beneficial to learn just in case. 

# References

* https://www.tutorialspoint.com/matlab/matlab_syntax.htm
* https://www.mathworks.com/help/matlab/arithmetic.html
* https://www.mathworks.com/help/matlab/ref/function.html
* https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html
* https://www.mathworks.com/help/matlab/matlab_prog/loop-control-statements.html
* https://www.mathworks.com/company/newsletters/articles/introduction-to-object-oriented-programming-in-matlab.html