**NaN** is a special case of floating-point numbers that arises when the user tries to do an invalid operation like `0 / 0`. In [ErrorScript](docs_main.md), **NaN**s are treated as a separate type from [float](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/float)s that behave totally differently from what one might expect.

## Operators

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) == equals
* Always returns **false**, even if both sides are of type **NaN**.
 
 Example:
 ````javascript
 print( NaN == NaN ) // prints 'false'
 print( Nan != NaN ) // prints 'true'
 ````

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) != not equals
* Always returns **true**, even if both sides are of type **NaN**.
 
 Example:
 ````javascript
 print( NaN == NaN ) // prints 'false'
 print( NaN != NaN ) // prints 'true'
 ````

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) > greater than
* Always returns **false**, even if both sides are of type **NaN**.

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) < less than
* Always returns **false**, even if both sides are of type **NaN**.

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) + addition
* Returns a **NaN**.

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) - subtraction
* Returns a **NaN**.

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) * multiplication
* Returns a **NaN**.

### [`NaN`](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/NaN) / division
* Returns a **NaN**.
