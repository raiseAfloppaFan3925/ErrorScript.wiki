# int
The **int** datatype is an integer datatype that stores whole numbers.

**int**s can be automatically converted into [float](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float)s when necessary, and the same goes the other way around.

***Note: The separation of `int`s and `float`s only happened in version 0.8.4***

## Operators

### [`int`](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float) + addition
* Adds the two numbers together.\
 **Note: If the other side is a [float](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float), then the result is a float.**

 Example:
 ````javascript
 let a = 1
 let b = 1

 let c = pi // 'pi' is a built-in constant with a value of '3.141592653589793'.
 let d = 20

 print( a + b ) // Prints '2'
 print( c + d ) // Prints '23.141592653589793'
 ````

---

### [`int`](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float) - subtraction
* Subtracts the right number from the left number.\
**Note: If the other side is a [float](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float), then the result is a float.**
 Example:
 ````js
 let a = 200
 let b = 123

 print( a - b ) // Prints '77'
 ````

---

### [`int`](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float) * multiplication
* Multiplies the two **int**s.\
**Note: If the other side is a [float](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float), then the result is a float.**
 Example:
 ````js
 let a = 250
 let b = 2.0

 print( a * b ) // Returns '500'
 ````

---

### [`int`](github.com/raiseAfloppaFan3925/ErrorScript/wiki/float) / division
* Divides the left number by the right number.\
 **Note: If the right side is also an int, division will result in integer division happening. Integer division takes the quotient and floors it.**

 Example:
 ````js
 let a = 1
 let b = 3

 print( a / b ) // Prints '0', as both operands are ints and the floor of 0.3333... is 0

 let c = 5.0
 let d = 2

 print( c / d ) // Prints '2.5', as one of the operands is a float.
 ````

