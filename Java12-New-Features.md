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
 