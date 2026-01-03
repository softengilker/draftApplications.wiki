### Java13 Release Date
September 17, 2019

### Enable Preview Features

You can enable the preview-feature settings in your project. If you are running a java program from the command line, you can enable it using the `--enable-preview`

### Text Blocks

It is a feature that lets you write **multi-line** strings in a clean, readable way—without ugly escaping

```
String json = """
        {
          "name": "Ilker",
          "age": 42
        }
        """;
```

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java13/Java13TextBlocks.java)

### Switch Expressions

The **yield** statement is introduced in Java 13. The **yield** is needed when a switch case uses a block { ... }
and you still want to return a value from that case:

```
int result = switch (day) {
    case MONDAY -> {
        System.out.println("Start of week");
        yield 1;
    }
    case FRIDAY -> {
        System.out.println("Almost weekend");
        yield 5;
    }
    default -> 0;
};
```

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java13/Java13SwitchExpressions.java)

### New Methods in String Class for Text Blocks

Three new String class methods are introduced to manipulate the text blocks

* **stripIndent()**: Removes incidental indentation from multi-line strings
* **translateEscapes()**: Interprets escape sequences at runtime:
```
String s = "Hello\\nWorld";
System.out.println(s.translateEscapes());
```
* **formatted(Object... args)**: A cleaner replacement for String.format():
```
String s = """
        Hello %s,
        You are %d years old.
        """.formatted("Ilker", 42);
```

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java13/Java13NewStringTextBlockMethods.java)
