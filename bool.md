# bool
The **bool** type is for boolean values like `true` and `false`.

## Operators

### [bool](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/) == equals
*  Returns if the result of the condition or if the **bool** is equal to the **bool**.
  
  Example:
  ````js
  let apple = 'apple'
  let kayak = 'kayak'

  if ( apple.is_palindrome() == true ) { // Evaluates to false
    print( "apple is a palindrome" )
  } else {
    print( "apple is not a palindrome" )
  }

  if ( kayak.is_palindrome() == true ) { // Evaluates to true
    print( "kayak is a palindrome" )
  } else {
    print( "kayak is not a palindrome" )
  }

  if ( true == true ) { // Evaluates to true
    print( "True = True" )
  } else {
    print( "Something's broken..." )
  }
  ````

  ***Note: To check if a condition is true in an 'if' statement, just put the condition in the condition parameter, and to check if it's not true, add a 'not' before the condition.***

  Example:
  ````js
  if ( true ) { // evaluates to 'true'
    print( "true is true" )
  }

  if ( 'kayak'.is_palindrome() ) { // evaluates to 'true'
    print( 'kayak is a palindrome' )
  }

  if ( not 'The quick brown fox jumps over the lazy dog'.is_palindrome() ) { // evaluates to 'false'
    print( 'The quick brown fox jumps over the lazy dog is not a palindrome' )
  }
  ````

### [bool](https://github.com/raiseAfloppaFan3925/ErrorScript/wiki/) != not equals
*  Returns if the **bool** or condition is not equal to the **bool**.
  
  Example:
  ````js
  if ( 'apple'.is_palindrome() != true ) {
    print( 'apple is not a palindrome' )
  }
  ````

  ***Note: To check if a condition is true in an 'if' statement, just put the condition in the condition parameter, and to check if it's not true, add a 'not' before the condition.***

  Example:
  ````js
  if ( not 'apple'.is_palindrome() ) {
    print( 'apple is not a palindrome' )
  }
  ````