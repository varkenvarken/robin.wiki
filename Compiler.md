# The current state of the compiler

It parses all of the c99 standard (no big deal because of the fantastic [Pycparser](https://github.com/eliben/pycparser) package)

Basically all we have to focus on is code generation. It generates assembly code that can be parsed by the [assembler](https://github.com/varkenvarken/robin/blob/master/assembler.py)

We focus on code generation first so we can test the robin cpu/soc we some realistic bits of code. The flip side is that we hardly do any semantic checking. For now it is perfectly acceptable to pass a char* to a function expecting an int for example 

## Currently working on
* all sort of bugs in the code generation that pop up while implementing a soft float library

## Next
* switch statements, including labels.

## Already working
* function declarations and function definitions work.
* Expressions that support most binary and unary arithmetical and logical operations including function calls and dereferencing and also the conditional operator ( ?: )
* bitwise shift operators (<< >>)
* compound assignments (+= -= ...) mostly implemented except for &&= ||=
* while loops, do/while loops, for statements and if/else statements are implemented as is the comma operator
* break or continue statements
* automatic variables of type int and char are supported as well as pointers. int and char variables can have initializers
* global variables of type int and char are supported as well as pointers. int and char variables can have initializers as can char* variables

## Additional features
* address of operator (&)
* float
* explicit casts

## Will probably not be implemented
* goto statement. Will certainly not be implemented.
* struct?
* union?
* bitfields
* typedef?
* sizeof?
