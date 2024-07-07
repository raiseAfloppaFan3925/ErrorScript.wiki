Variables are very important parts of programming, and this section is here to cover the basics of using variables.

## Variable Declaration
To create, or more formally, declare, a variable, you can use the following syntax.
````javascript
let my_variable = 0
````
Let's break this down.

To declare a variable, you first start off with a `let` or `const` keyword, then add a space, then add the name of your variable like this. Variables declared with the `const` keyword are called 'constants' as their values are permanent 
````javascript
let your_variable_name
````
Note that variable names don't have spaces. Variable names can have numbers, letters, and underscores, but spaces and other symbols are invalid. Take the following example below.
````javascript
let this_is_a_valid_name1234 = 'This is a valid variable name'
let this is_an_invalid-name& = 'This is an invalid variable name and will result in either a lexing error or a parsing error.'
````

After making your variable name, add either a semicolon `;` or an equals sign `=` following the value you want the variable to initially be. Variables can also be set to other variables as shown in the example below.
````javascript
let a = 1
let b = a // You can also set variables to the value of constants.
````

Additionally, adding a semicolon instead of an equals sign will set the value of the variable to `null`.
````javascript
let x; // Is the same as writing 'let x = null'.
````

Just like the comment says, writing `let var;` is the same as `let var = null`.

***Note: The semicolon syntax does not work for variables with the `const` keyword, as constants must have a set value.***
````javascript
let not_set_variable; // This is valid

const not_set_constant; // This is invalid, and will result in a RuntimeError.
````