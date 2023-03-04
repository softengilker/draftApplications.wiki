### Java11 Release Date
September 25, 2018

**Java 11 is the first long-term support (LTS) release after Java 8**. Oracle also stopped supporting Java 8 in January 2019. As a result, many of the java developers will upgrade to Java 11. Java 10 was the last free Oracle JDK release that we could use commercially without a license. Starting with Java 11, there's no free long-term support (LTS) from Oracle.

### New File Methods

Java 11 adds _readString_ and _writeString_ static methods in the Files class to make it easier to read and write Strings from files. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java11/Java11NewFileMethods.java)

### New String Methods

Java 11 adds a few new methods to the String class: isBlank, lines, strip, stripLeading, stripTrailing, and repeat. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java11/Java11NewStringMethods.java)

### Collection to an Array

The java.util.Collection interface contains a new default _toArray_ method. It makes easier to create an array of the right type from a collection. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java11/Java11ToArrayMethod.java)

### Local-Variable Syntax for Lambda

Java 11 adds support for using the local variable syntax (var keyword) in lambda parameters. We can make use of this feature to apply modifiers to our local variables, like defining a type annotation. [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java11/LocalVariableSyntaxForLambda.java)

### Running Java Files

We don't need to compile the Java source files with _javac_ explicitly anymore, we can directly run the file using _java_ command.



