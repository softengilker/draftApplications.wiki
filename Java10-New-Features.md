### Java10 Release Date
March 20, 2018

### Local Variable Type Inference

In the local variables, you don't need to provide the data type, you can just mark it as "var", and the compiler infers the type of message from the type of the initializer present on the right-hand side. **The type is inferred at compiler time, not at run time.**

The "var" is not a keyword, you can use it as variable name. You can only use it in "local" variables.

* var won't work without the initializer:
```
var n; // error: cannot use 'var' on variable without initializer
```
* it does not work if initialized with null:
```
var emptyList = null; // error: variable initializer is 'null'
```