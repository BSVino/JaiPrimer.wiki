# Arrays


### Bool conversion

Arrays can be explicitly casted to booleans accordingly to the .count property.
If .count == 0 the cast is false, unless is true.

```cpp
arr : [] float;                      // define a variable lenght array
...                                  // do something 
is_empty := cast(bool) arr;          // save a flag 

```

The cast is implicit if the array name is placed in an if conditional statement. 
```cpp

arr : [] float;                      // define a variable lenght array
...                                  // do something 
if arr {                             // If the array now contains some values 
  ...                                // Do something else
} 

```
