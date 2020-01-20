# The current state of the compiler

It parses all of the c99 standard (no big deal because of the fantastic [Pycparser](https://github.com/eliben/pycparser) package)

Basically all we have to focus on is code generation. It generates assembly code that can be parsed by the [assembler](https://github.com/varkenvarken/robin/blob/master/assembler.py)

We focus on code generation first so we can test the robin cpu/soc we some realistic bits of code. The flip side is that we hardly do any semantic checking. For now it is perfectly acceptable to pass a char* to a function expecting an int for example 

## Currently working on
* comma operator

## Next
* switch statements, including labels.
* compound assignments (+= -= ...)
* bitwise shift operators (<< >>)
* conditional operator ( ?: )

## Already working
* function declarations and function definitions work.
* Expressions that support most binary and unary arithmetical and logical operations including function calls and dereferencing.

Things like casts or the address of operator do not work at the moment
* while loops, do/while loops, for statements and if/else statements are implemented.
* break or continue statements
* automatic variables of type int and char are supported as well as pointers.

int and char variables can have initializers
* global variables of type int and char are supported as well as pointers. int and char variables can have initializers as can char* variables

## Additional features
* address of operator (&)
* float
* explicit casts

## Will probably not be implemented
* goto statement. Will certainly not be implemented.
* struct?
* typedef?
* sizeof?
