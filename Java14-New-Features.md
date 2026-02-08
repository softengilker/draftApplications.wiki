## Java 14 – New Features (Key Highlights)

This page summarizes the **most important Java 14 features that application developers should know**. It intentionally focuses on **language, API, and developer-facing changes**, not low-level JVM or infrastructure-only improvements.

> Java 14 was released as a **non-LTS** version, but it introduced several features that shaped later LTS releases (especially Java 17).

---

### 1. Switch Expressions (Standard)

Switch expressions, introduced as a preview in Java 12/13, became **standard in Java 14**.

#### Why it matters

* Can be used as both a **statement and an expression**
* Returns a value directly
* Eliminates common bugs caused by missing `break`
* Much more readable for mapping logic

#### Key points

* `yield` is used to return values from blocks
* Multiple labels supported
* Works well with enums and sealed-like designs

---

### 2. Records (Preview)

Records were introduced as a **preview feature** in Java 14 to simplify immutable data carriers.

#### Why it matters

* Removes boilerplate for DTOs / value objects
* Automatically generates:

  * constructor
  * getters
  * `equals()`, `hashCode()`, `toString()`
* Encourages immutability by design

#### Key points

* Records are implicitly `final`
* Fields are implicitly `private final`
* Ideal for:

  * API responses
  * events
  * command/query objects

---

### 3. Pattern Matching for `instanceof` (Preview)

Java 14 introduced pattern matching for `instanceof` as a preview feature.

#### Why it matters

* Reduces explicit casting
* Makes type checks safer and cleaner
* Improves readability in polymorphic logic

#### Key points

* Variable is automatically cast when condition passes
* Scope is limited to the true branch

[Code](https://github.com/softengilker/draftApplications/blob/master/JavaFeatures/src/main/java/com/ilkerkonar/newjavafeatures/java14/Java14PatternMatchingForInstanceOf.java)

---

### 4. Helpful NullPointerExceptions

Java 14 significantly improved **NullPointerException messages**.

#### Why it matters

* Identifies exactly **which variable was null**
* Saves debugging time
* Especially useful in large object graphs

#### Key points

* Enabled by default
* No code changes required
* Stack traces now include precise null source

---

### 5. Text Blocks (Second Preview)

Text Blocks continued as a **preview feature** in Java 14, refining what was introduced in Java 13.

#### Why it matters

* Cleaner multi-line strings
* Ideal for:

  * SQL
  * JSON
  * HTML
  * configuration snippets

#### Improvements in Java 14

* Better indentation handling
* More predictable escaping behavior

---

### 6. JEP 358 – Helpful Error Messages for JVM Startup Failures

Java 14 improved error messages shown when the JVM fails to start.

#### Why it matters

* Faster diagnosis of startup issues
* Clearer messages for:

  * missing main class
  * incorrect JVM arguments
  * invalid module configurations

---

### 7. Deprecations and Removals Developers Should Know

#### CMS Garbage Collector (Deprecated)

* CMS GC was officially deprecated
* Signals upcoming removal

#### Why it matters

* Applications using CMS should migrate to:

  * G1 GC
  * ZGC (if applicable)

---

### 8. Removed APIs and Behavioral Changes

#### Pack200 Tools and API Removed

* Rarely used compression mechanism
* Mostly affects legacy build pipelines

#### Why it matters

* Minimal impact on modern applications
* Good to know when upgrading older systems

---

### Summary

Java 14 focused on **language evolution and developer productivity**, introducing ideas that became core features in later LTS releases.

#### Most impactful features

* Switch Expressions (finalized)
* Records (preview)
* Pattern Matching for `instanceof` (preview)
* Improved NullPointerException messages
* Refinements to Text Blocks

Even though Java 14 is not an LTS release, understanding these features is essential for writing **modern Java** and for smoothly transitioning to newer LTS versions like Java 17.

---
