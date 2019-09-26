## Acronyms
- OOP - Object-oriented Design
- [DOD](https://en.wikipedia.org/wiki/Data-oriented_design) - Data-Oriented Design
- TDD - Test-Driven Design
- [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization) - Resource Acquisition Is Initialization
- [RTTI](https://en.wikipedia.org/wiki/Data-oriented_design) - Run time type information 
- AOS - Array of structures
- SOA - Structure of arrays

## Terminology

### Factoring
Evolution of the code through iterative modifications, compilation, quick testing 

### Refactoring
Modification of the code aimed to get better performance by using different algorithms. In other languages or in some code editors means contextual renaming through smart search & replace.

### Type inference [->](https://en.wikipedia.org/wiki/Type_inference)
The capability of the compiler to infer the type of a variable by its content or its assignment

### Introspection [->](https://en.wikipedia.org/wiki/Reflection_(computer_programming))
The capability of getting data type information at runtime.

### Reflection
Same as introspection used often in languages like C#, Java or JS.

### Metaprogramming [->](https://en.wikipedia.org/wiki/Metaprogramming)
The capability of the software to rewrite itself by the means of the compiler.

### Deferred execution
Execution in stacked reverse order at the end of the current scope.

### Scope
...
### Procedure
...
### Function
...
### Constructor
The special procedure used for initialization of data structures (classes) and allocation of resources in OOP.
### Destructor
A special procedure used for deletion of data structures (classes) and deallocation of resources in OOP.
### Inheritance
Extension of a data structure by the creation of a derived more specialized version in OOP.
### Composition
Extension of a data structure by aggregation/sum of different data structures. In functional languages is used to describe the composition of simple functionalities to get more complex algorithms.
### Execution context
A special data structure that is specific of Jai and that holds a reduced version of the global scope with preallocated utility data pools.
### Heap [->](https://en.wikibooks.org/wiki/Introduction_to_Programming_Languages/Heap)
Is the memory that the OS gives to the application to store the dynamically allocated data.
### Memory pool [->](https://en.wikibooks.org/wiki/C%2B%2B_Programming/Memory_Management_Techniques)
A contiguous block of memory allocated once and used as a cache or buffer by many other smaller data structures.
### Allocator [->](https://en.wikibooks.org/wiki/Optimizing_C%2B%2B/Writing_efficient_code/Allocations_and_deallocations#Allocating_many_small_objects)
A specialized procedure used to allocate memory from a memory pool instead than form the heap. In Jai allocators can be associated with the execution context.




 
