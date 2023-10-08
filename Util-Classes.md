A Util or utility class in Java is a class that contains static methods of "common interest". I.e. the methods are intended to be used across an application or even cross multiple applications. Typically a specific Util class groups methods that are related to the same topic. Ideally, the name of the class reflects this topic.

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

A Util class is a container for static methods and not intended to be instantiated. Therefore the constructor is not `public`. 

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

See also: [Java Utility Classes (in Baeldung "Java Helper vs. Utility Classes")](https://www.baeldung.com/java-helper-vs-utility-classes#java-utility-classes)
