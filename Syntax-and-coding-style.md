## A tiny taste of the language

At the very first beginning, the Jay language was somewhat similar to C with some funny constructs. Now that is more mature a lot of weird syntaxes started to appear so as a first impact you can get a bit confused.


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
*Style*: prefer using all upper case naming convention;

### Variables
``` cpp

// Unassigned declarations will be initialized to default values unless specified
counter     : int;    // Signed 32 bit integer
key         : s64;    // Signed 64 bit integer
flags       : u8;     // Unsigned 8 bit integer

// Declarations and assignements
mode        := 10;                     // Type int automatically inferred by the compiler
area        : float = r * r * PI;      // Single precision 32 bit floating point
temp        : string = "Convert to:";  // A standard native string

// Multiple declarations
v1,v2: Vector3 = ---;                  // Declare 2 vectors both assigned to uninitialized values 
```
*Style*: Prefer using all lower case naming convention;

### Procedures
``` cpp

// Define a procedure with arguments
do_something :: (what: string){
  printf("I'm doing: %", what); 
}

// Another procedure without arguments
main_loop :: (){
  while !should_exit {
    get_user_input();
    simulate();
    render();
    post_process();
  }
}

```
*Style*: prefer using snake case naming convention for all the compound terms

### Functions
``` cpp

// Define a simple function
square :: (val: float) -> float {
  return val * val;
}

// Define a function with multiple unnamed results
circle_area:: (radious: float) -> float, bool {
  return square(radious) * PI, radious > 0 ;
}

// Define a function with multiple named results
complex_calc:: (a: float, b: float) -> (r1: float, r2: bool) {
  r1 := 0.0;
  r2 := true;
  ...
  
  return r1, r2;
}

```

### Aggregated data type
``` cpp

// define a new struct type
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
a_spring.relaxed_length = 100;

// or use the using keyword
using a_spring {
  theta = 1000.0;
  force = 25;
  current_length = theta / relaxed_length * force + relaxed_lenght; 
}

```

### Collection data types
``` cpp

// define a new static array on the stack automatically initialized to zeroes
storage : [50] int;
// assign a value by index
storage[0] = 20;

// define a variable-length array and allocate it on the heap
coefficients: [..] float;
// deallocate at the end of the scope
defer coefficients;

// define a list of constant values
verbs: [] string (:string: "put","get","post","delete");

```

---
### Navigate 
* [Home](./) 
* [Back: Before starting](./Before-starting) 
* [Next: Reserved words](./reserved-words)

