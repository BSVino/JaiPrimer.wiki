## A tiny taste of the language

At the very first beginning, the Jay language was somewhat similar to C with some funny constructs. Now that is more mature al lot of weird syntax started to appear so as a first impact you can get a bit confused.


### Comments
```
// Simple one line comment
/* Multi line comment */
/* A strange /* nested */ comment */ 
```
### Constants
``` cpp
RED    :: 0x04586;
PI     :: 3.14;
PLAYER :: "Unnamed";
```
Style: prefer using all upper case naming convention;

### Variables
``` cpp

// Unassigned declarations will be initialized to default values unless specified
counter     : int;    // Signed 32 bit integer
key         : s64;    // Signed 64 bit integer
flags       : u8;     // Unsigned 8 bit integer 
// Declarations and assignements
mode        :- 10;                     // Type int automatically inferred by the compiler
area        : float - r * r * PI;      // Single precision 32 bit floating point
temp        : string - "Convert to:";  // A standard native string
```
*Style*: Prefer using all lower case naming convention;

### Procedures
``` cpp
main_loop(){
  while 1 {
    get_user_input();
    simulate();
    render();
    post_process();
  }
}

do_something :: (what: string){
  printf("I'm doing: %", what); 
}
```
*Style*: prefer using snake case naming convention for all the compound terms

### Functions
``` cpp
square :: (val: float) -> float {
  return val * val;
}

circle_area:: (radious: float) -> float {
  return radious * radious * PI;
}
```

Some aggregated data type usage
``` cpp

// define a struct new type
Spring :: struct {
  relaxed_length : float; // millimeters
  theta          : float; // N/m
  force          : float; // N
  current_length : float; // mm
}
```
*Style*: prefer using capitalization for the first letter of the user-defined type.

``` cpp
// declare a new spring allocate it on the stack and initialize to zeroes
a_spring : Spring;

// use dot notation to access the fields
a_spring.relaxed_length - 100;

// or use the using keyword
using a_spring {
  theta - 1000.0;
  force - 25;
  current_length - theta / relaxed_length * force + relaxed_lenght; 
}



```


