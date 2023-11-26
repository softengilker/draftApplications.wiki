### Java12 Release Date
March 19, 2019

### File mismatch Method

The following method was added to the **java.nio.file.Files** class to compare two files.

```
public static long mismatch(Path path, Path path2) throws IOException
```

The method is used to compare two files and find the position of the first mismatched byte in their contents.
* If the bytes are not identical. In this case, the position of the first mismatching byte is returned.
* If the files are identical, -1 should be returned.

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java12/Java12FileMismatchMethod.java)

### New String Methods

**indent(int n) Method:**

It adjusts the indentation of each line based on the integer parameter. If the parameter is greater than zero, new spaces will be inserted at the beginning of each line. On the other hand, if the parameter is less than zero, it removes spaces from the beginning of each line. If a given line does not contain sufficient white space, then all leading white space characters are removed.

**transform(Function f) Method:**

It accepts a single argument function as a parameter that will be applied to the string.

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java12/Java12NewStringMethods.java)

### Compact Number Formatting

A new number formatter was introduced in Java12. It gets a Locale and format style parameters. The format style can be either SHORT or LONG. For a better understanding of the format styles, let’s consider number 55626L in the US locale and with "2" maximumFractionDigits value. The SHORT style would format it as “55.63K”, and the LONG one would do it as “55.63 thousand”.

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java12/Java12NumberFormatting.java)

### Teeing Collector

Teeing Collector is the new collector utility introduced in the Streams API. It is a composite of two downstream collectors. This collector has three arguments - Two collectors and a Bi-function. All input values are passed to each collector and the result is available in the Bi-function. Every element is processed by both downstream collectors. Then their results are passed to the merge function and transformed into the final result.

The example usage of teeing collector is counting an average from a set of numbers. The first collector parameter will sum up the values, and the second one will give us the count of all numbers. The merge function will take these results and count the average:

```
    double mean = Stream.of(1, 2, 3, 4, 5)
      .collect(Collectors.teeing(Collectors.summingDouble(i -> i), 
        Collectors.counting(), (sum, count) -> sum / count));
```

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java12/Java12TeeingCollector.java)





  