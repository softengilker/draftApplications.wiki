### Java10 Release Date
March 20, 2018

### Local Variable Type Inference

In the local variables, you don't need to provide the data type, you can just mark it as "var", and the compiler infers the type of message from the type of the initializer present on the right-hand side. **The type is inferred at compiler time, not at run time.** [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java10/LocalVariableTypeInference.java)

The "var" is not a keyword, you can use it as variable name. You can only use it in "local" variables.

* var won't work without the initializer:
```
var n; // error: cannot use 'var' on variable without initializer
```
* it does not work if initialized with null:
```
var emptyList = null; // error: variable initializer is 'null'
```

### Optional.orElseThrow() Method

It is used to get the value of this Optional instance if present. If there is no value present in this Optional instance, then this method throws the exception generated from the specified supplier. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java10/OptionalOrElseThrowMethod.java)

### APIs for Creating Unmodifiable Collections

New methods _toUnmodifiableList_, _toUnmodifiableSet_, and _toUnmodifiableMap_ have been added to the Collectors class in the Stream package. These allow the elements of a Stream to be collected into an unmodifiable collection. Any attempt to modify such a collection would result in java.lang.UnsupportedOperationExceptionruntime exception. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java10/CreatingUnmodifiableCollections.java)

_java.util.List_, _java.util.Map_ and _java.util.Set_ each got a new static method copyOf(Collection). It returns the unmodifiable copy of the given Collection. Any attempt to modify such a collection would result in java.lang.UnsupportedOperationExceptionruntime exception. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java10/CopyOfMethod.java)
