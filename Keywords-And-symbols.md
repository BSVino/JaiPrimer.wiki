## Reserved words
The Jay language contains a relatively small set of reserved keywords:

* assert
* if
* else
* case
* struct
* enum
* for
* while
* break
* continue
* it
* it_index
* defer
* return
* using
* true
* false
* bool
* int
* float
* null
* cast
* inline
* Any

## Symbols 
The symbols are almost related to operators

|Symbol   | Description
|---      | ---
|;        | End of statement
|.        | Navigation to contained data fragment
|,        | List element separator
|:        | Declaration with the type defined explicitly by the programmer (Depends on the context)
|::       | Constant declaration and assignment with data type inferred by the compiler
|:=       | Declaration and assignment with data type inferred by the compiler
|""       | Static string declaration
|\=       | Assignment (Depends on the context)
|\==      | Is equal comparison (Depends on the context)
|!=       | Not equal comparison (Depends on the context)
|!        | Negation unary operation
|+        | Addition operator
|+=       | Addition and assignment operator 
|\-       | Subtraction operator (Depends on the context)
|\-=      | Subtraction and assignment operator (Depend on the context)
|\*       | Multiplication operator (Depend on the context)
|\*=      | Multiplication and assignment operator 
|/        | Floating point division operator
|/=       | Floating point division and assignment operator 
|%        | Modulus operator
|%=       | Modulus operator and assignment operator
|!=       | Bitwise NOT and assignment operator (Depend on the context)
|>        | Greater operator
|>=       | Greater or equal operator
|<        | Lesser operator
|<=       | Lesser or equal operator
|&&       | Logic AND operator
|&        | Bitwise AND operator
|&=       | Bitwise AND and assignment operator
|\|\|     | Logic OR operator
|\|       | Bitwise OR operator
|\|=      | Bitwise OR and assignment operator
|\{ \}    | Scope delimitation
|\[ \]    | Array
|\[..\]   | Variable length array
|\( \)    | List of values
|\*       | Pointer type declaration (Depend on the context)
|<<       | Pointer explicit de-referentiation
|->       | Function return type or types
|#        | Compiler directive statement
|..       | Range operator
|:        | Explicit rename of the iterator (Depends on the context)
|~        | !!! Seen a couple of times in bitwise operations. Dunno what the hell is that !!!
|`        | Backtick Declare an entity from an outer scope
|<-       | Access an entity from an outer scope 
|xx       | !!! Seen a couple of times... Dunno what the hell is that !!!
|---      | Explicitly not initialized
|@        | Serialization decorator statement or compiler directive
|$        | Polymorphic Type declaration in function argument 

## Compiler directives
|Directive         | Meaning
|---               |---
| #import          | Import a Library file
| #load            | Load another jai file
| #insert          | ...   
| #expand          | ...   
| #poke_name       | ...
| #run             | Run a procedure at compile time
| #must            | ...
| #scope_file      | ...
| #IF              | Entry point for conditional build
| #through         | ...
| #foreign         | ...
| #compiler        | ...
| #complete        | ...
| #intrinsic       | Use intrinsic version of the procedure based on CPU specific instruction.


---
### Navigate 
* [Home](./) 
* [Back: Keywords and symbols](./Keywords-and-symbols)
* [Next: Keywords and symbols](./Keywords-and-symbols)