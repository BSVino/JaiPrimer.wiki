# Command Line Interface

The compiler has this command line syntax call.

`jai.exe \<filename\> \<args\> -- \<user_args\>`

Where:
* \<filename\> is the entry point of the program, usually with the .jai extension
* \<args\> are the standard arguments of the compiler
* \<user_args\> are the arguments defined by the programmer and used by the metaprogramming routines

|Argument|Meaning|
|---|---|
| | |


The user-defined arguments used by metaprogramming must be le last ones and must be separated by the `--` symbol.
User-defined arguments can be whatever and can be accessed by the call to
```cpp
args : [..]string = compiler_get_command_line_arguments();

```

 