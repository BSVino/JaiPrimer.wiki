# Arrays


### Bool conversion

Arrays can be explicitly casted to booleans accordingly to the .count property.
If .count == 0 the cast is false, unless is true.

```cpp
arr : [..] float;                    // define a variable lenght array
...                                  // do something 
is_empty := ! cast(bool) arr;        // save a flag 

```
Must be explicit so eg. you can't pass an array to a procedure that expects a boolean as an argument.  


The cast is implicit if the array name is placed in an `if` or in a `while` conditional statement. 
```cpp

arr : [..] float;                    // define a variable lenght array
...                                  // do something 
if arr {                             // If the array now contains some values 
  ...                                // Do something else
} 

```
This is because if statements have a so-called "lacks conversion of bools" that checks for availability of an implicit type-safe defined boolean conversion.
