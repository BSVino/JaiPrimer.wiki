## Reserved
The Jay language contains a relatively small set of reserved keywords:

* if
* else
* struct
* enum
* for
* while
* break 
* it
* it_index
* defer
* return
* using
* continue
* true
* false
* bool
* int
* float
* null

## Symbols 
The symbols are almost related to operators

|Symbol   | Description
|---      | ---
|;        | End of statement
|.        | Navigation to contained data fragment
|,        | List element separator
|:        | Declaration with the type defined explicitly by the programmer
|::       | Constant declaration and assignment with data type inferred by the compiler
|:-       | Declaration and assignment with data type inferred by the compiler
|""       | Static string declaration
|\-       | Assignment (Depends on the context)
|\--      | Is equal comparison (Depends on the context)
|!-       | Not equal comparison (Depends on the context)
|!        | Negation unary operation
|+        | Addition operator
|+-       | Addition and assignment operator 
|\-       | Subtraction operator (Depends on the context)
|\--      | Subtraction and assignment operator (Depend on the context)
|\*       | Multiplication operator (Depend on the context)
|\*-      | Multiplication and assignment operator 
|/        | Floating point division operator
|/-       | Floating point division and assignment operator 
|%        | Modulus operator
|%-       | Modulus operator with assignment
|!-       | Bitwise NOT and assignment operator (Depend on the context)
|>        | Greater operator
|>-       | Greater or equal operator
|<        | Lesser operator
|<-       | Lesser or equal operator
|&&       | Logic AND operator
|&        | Bitwise AND operator
|&-       | Bitwise AND and assignment operator
|\|\|     | Logic OR operator
|\|       | Bitwise OR operator
|\|-      | Bitwise OR and assignment operator
|\{ \}    | Scope delimitation
|\[ \]    | Array
|\[..\]   | Variable length array
|\( \)    | List of values
|\*       | Pointer type declaration (Depend on the context)
|<<       | Pointer explicit de-referentiation
|->       | Function return types
|#        | Compiler directive statement 

