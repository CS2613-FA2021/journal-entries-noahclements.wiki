# Syntax and Semantics

Variables in JavaScript are dynamically declared, which means you don't have to write down the datatype.

Built-in Data Types: Boolean, Null, Undefined, Number, BigInt, String, and Symbol

Abstract Data Types: Object, Stack, Queue, Array, Set, Map

Creating an object: `var ob = new Object()`

Example of assigning data types:

`let dict = {};` let: cannot re-declare

`var num = 3;` var: cannot re-declare

`const x = 5;` const: when you're sure that the variable won't need to be re-declared

Single-lined comments start with `//`.

Multi-lined comments start with `/* `and end with `*/`

JS can be executed via the command line with `"node file.js"`

JS does not require semi-colons . When a semi-colon is needed, it is added while compiling.


# Data Structures and Libraries

## Arrays
Can store mixed data types

Can be used to build:
* Queues
* Stacks
* Linked Lists
* Trees
## HashTables
Used for storing and accessing objects paired with keys

`let car = {`

  `Ford: "1991 Econoline",`

  `Chevrolet: "2007 Cruze"`
`}`
## Objects
Very similar to HashTables, but Objects key's are limited to Strings.
Objects support inheritance, whereas HashTables do not.

# Supported Paradigms

## Object-Oriented
`var dad = new Person("John", "Doe", 140, "green");`

## Functional
`function (x) { return x * x };`

## Prototypal
Prototypal Inheritance: vanilla Javascript has Objects without classes.

## Procedural
`let arr = [5,35,67,3];`

`let sum = 0;`

`for(var i=0; i < arr.length; i++) {sum+= arr[i]} `

`console.log(sum)`

# Under The Hood

## Prototypal Inheritance
* Objects inherit directly from other objects
* Every object has a link to its parents

## Callback Queue
* Function is pushed from stack to browser, when task is done it's sent back to stack
## Executes as a Stack
* Places all calls in a stack, operates and pops call out one at a time.
## References
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures
* https://javascript.plainenglish.io/what-are-javascript-programming-paradigms-3ef0f576dfdb
* https://stackoverflow.com/questions/56897907/hashtable-vs-objects-in-javascript