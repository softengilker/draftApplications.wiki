### Java9 Release Date
July 27, 2017
### Try-With-Resources
With Java 9, it is possible to declare “Closeable” resources outside the try block if they are final or actually final: [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java9/TryResources.java)
### Collection Factory Methods
Some convenient factory methods are introduced to create Immutable List, Set, Map and Map.Entry objects. These utility methods are used to create empty or non-empty Collection objects: [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java9/FactoryMethods.java)
### Private Interface Methods
Java 8 brought us default methods on interfaces. We can provide method implementation in Interfaces using Default and Static methods. However we cannot create private methods in Interfaces. To avoid redundant code and more re-usability, private methods is introduced in Java SE 9 Interfaces. From Java SE 9 onwards, we can write private and private static methods too in an interface using a ‘private’ keyword: [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java9/PrivateInterfaceMethods.java)
### Java Stream New Methods
In Java9, new stream methods are introduced like 'takeWhile', 'dropWhile', 'iterate' and some Optional methods: [Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java9/StreamNewMethods.java)
### Java Modules [Code](https://github.com/softengilker/draftApplications/tree/master/JavaModules)
* java --list-modules: Shows the list of the modules that are available in the environment.
* className.class.getModule(): It returns "unnamed module" if you don't give a name to this class.
* jar -f a.jar -d: The d option in the "jar" command gives you the "automatic" name of the module which the jar belongs to
* The "module-info.java" file is created in the root of the source folder like "src", "src/main/java".
* If your module requires to have another module, you need to define such below in the "module-info.java" file:
```
module first {
   // Requires the second module	
   requires second;
}
```
* When the module exports a package to other modules, you need to define such below in the "module-info.java" file:
```
module second {
   // Exports the "com.ilkerkonar.second" package
   exports com.ilkerkonar.second;
}
```

