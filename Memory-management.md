Memory Management
-----------------

Jai does not and will never feature garbage collection or any kind of automatic memory management.

**STRUCT POINTER OWNERSHIP**

Marking a pointer member of a struct with `!` indicates that the object pointed to is owned by the struct and should be deleted when the struct is deallocated. Example:

```cpp
node :: struct {
    owned_a : !* node = null;
    owned_b : !* node = null;
}

example: node = new node;
example.owned_a = new node;
example.owned_b = new node;

delete example; // owned_a and owned_b are also deleted.
```

Here, `owned_a` and `owned_b` are marked as being owned by `node`, and will be automatically deleted when the node is deleted. In C++ this is accomplished through a `unique_ptr<T>`, but Jai considers this the wrong way to do it, because the template approach now masks the true type of the object. A `unique_ptr<node>` is no longer a `node`—it’s a `unique_ptr` masquerading as a `node`. It’s preferable to retain the type of `node*`, and retain the properties of `node*`-ness that go along with it, because we don’t really actually care about `unique_ptr` for its own sake.

**LIBRARY ALLOCATORS**

… this section is not written yet! Sorry. (Jai provides mechanisms for managing the allocations of an imported library without requiring work from the library writers.)

[//]: # (Explicit Performance Control)

**INITIALIZATION**

By default, every data allocated on the heap or on the stack (even fields in data structures) are automatically initialized to zero.
By doing this, Jai gives a defined consistent behavior that the programmer can leverage to reduce cognitive load even if this has a processing overload that sometimes can be superfluous.
Do deal with those situations, Jai has the capability to explicitly define that the allocated memory is uninitialized. So the programmer has a further bit of space for potential optimization.

Let see some examples:

```cpp
// Define a data structure
Vector3 :: struct {
    x: float;
    y: float;
    z: float;
}
// Allocate a variable on the stack
v : Vector3;
// print values
print("v.x=%, v.y=%, v.z=%\n", v.x, v.y, v.z); 
  
$ v.x=0, v.y=0, v.z=0
```

For data structures, it is possible to mimic default constructors used in OOP languages. So Jai gives to the programmer the capability to define default special initialization values:

```cpp

// Define a silly data structure with special initial values 
Up3DVector :: struct {
    x: float = 0;
    y: float = 1;
    z: float = 0;
}
// Allocate a variable on the stack
up : Up3DVector;
print("%-%-%\n", v.x, v.y, v.z); 

$ 0-1-0

// Allocate an array on the stack
floor_default_normals : [100,100] Up3DVector;       // A matrix of 10000 Up3DVector
// Print the data of a specific item in the matrix
using floor_default_normals [50,50]{
  print("% % %\n", x, y, z);
}
$ 0-1-0

```

Or for special cases where the programmer knows that initialization is unnecessary or redundant it is possible to specify explicitly to do not initialize variables on allocation.
This can be done at the data structure definition:

```cpp
Vector3 :: struct {
    x: float = ---;
    y: float = ---;
    z: float = ---;
}

v : Vector3;
print("% % %\n", v.x, v.y, v.z); // Undefined behavior, could print anything
```

Or at variable declaration:

```cpp
Vector3 :: struct {
    x: float = 1;
    y: float = 4;
    z: float = 9;
}

v : Vector3 = ---;
print("% % %\n", v.x, v.y, v.z);                 // Undefined behavior, could print anything

va : [100] Vector3 = ---;
print("% % %\n", va[50].x, va[50].y, va[50].z);  // Undefined behavior, could print anything
```


