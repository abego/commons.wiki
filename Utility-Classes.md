## Introduction

A Utility class (or Util class) in Java is a class that contains public static methods of "common interest". I.e. the methods are intended to be used at multiple places in an application or even cross multiple applications. 

Typically a Util class groups methods that are related to the same topic. Ideally, the name of the class reflects this topic.

## Util Class Skeleton

The skeleton of a Util class may look like this:
```
package my.company.projectname;
...
import org.abego.commons.lang.exception.MustNotInstantiateException;

public final class <<Topic>>Util {

    <<Topic>>Util() {
        throw new MustNotInstantiateException();
    }
    ...
}
```

The class is `final` because Util classes must not be extended.

A Util class is a container for `public static` methods and not intended to be instantiated. Therefore the constructor is not `public`. 

## `private` vs. `package-private` Constructor

The easiest way to disable instance creation of a class is to make the class's default constructor `private`.

However, code coverage tools may report the `private` constructor as uncovered code. 

To workaround this problem create a `package-private` constructor instead of the `private` one and call that constructor from a test method, i.e. create an instance of the Util class. To make this work your test class must belong to the same package as your Util class. This is a well known practice to give your test code access to non-public parts of the class under test. 

As we still don't want allow instances of the Util class we throw an exception in the constructor, i.e. the constructor will never create instances. Throwing the exception is also useful when writing the test method for the constructor: as a proper test method must have an assertion we can now add the assertion that the constructor throws a (well defined) exception.

So the test code may look like this

```
package my.company.projectname;
...
import org.abego.commons.lang.exception.MustNotInstantiateException;
import static org.junit.jupiter.api.Assertions.assertThrows;

class <<Topic>>UtilTest {
    @Test
    void constructor() {
        assertThrows(MustNotInstantiateException.class, <<Topic>>Util::new);
    }
    ...
}
```

_(Notice: the `package-private` test code trick does not work when using Java modules (Java 9+) and putting main and test code in two different modules, because with Java modules "slip packages" (using the same package in two modules) is not allowed.)_

## Naming Util Classes

The name of a Util class should reflect the topic its methods are dealing with. In addition the name should tell the class is a Util class. There are some commonly used ways to achieve this.

### `<<Topic>>Util` or `<<Topic>>Utils`

Create a Util class by appending `Util` or `Utils` to the name of the topic the Util class is about. 

E.g. when the Util class provides method to simplify working with `File` objects the Util class would be named `FileUtil` or `FileUtils`.

### `<<Topic>>s` 

Create a Util class by appending `s` to the name of the topic the Util class is about, especially when the topic name is a type name.

E.g. when the Util class provides method to simplify working with `array`s the Util class would be named `Arrays`. 

Examples from the Java runtime that use this naming scheme are `java.util.Arrays` or `java.util.Collections`.

However, the trailing `s` may also be interpreted as a plural name and mislead the reader to think of the class as some kind of collection. E.g. `Files` may mean "multiple `File` objects" or "the Util class for the `File` topic". Especially when working with business domain classes introducing "plural" types beside the singular class is a common practices. Think of `Account` and `Accounts`. Because of this using the `s` suffix is not a reliable way to tell that a class is a Util class.

### `Util`, `Utils` or `Utilities`

One may name a Util class  `Util`, `Utils` or `Utilities`. In that case you may be able to tell the topic of the class by looking at the context of the class, like the package it belongs to.

### Other Names

Following a fixed naming convention is not required for a class to be a Util class. Sometimes you will find classes that are Util classes but you cannot tell that by their name. If not by its name you can identify a class as a Util class by checking its API: when it only contains static methods and no way to create instances it is a Util class.

An example from the Java runtime of a Util class with a "free name" is `java.lang.Math`.

## Reading Tips
- [Java Utility Classes (in Baeldung "Java Helper vs. Utility Classes")](https://www.baeldung.com/java-helper-vs-utility-classes#java-utility-classes)
