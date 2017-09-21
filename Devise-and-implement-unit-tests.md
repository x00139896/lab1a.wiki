# Unit Testing  
Unit testing is the act of breaking down software into small pieces and subjecting each piece to automated tests which make sure the software is behaving correctly, even after it is changed.

## Advantages of Unit Testing
* Unit testing guides your software development towards small function that are concerned with only one task, as it is easier to test such functions
* Reduces the amount of unexpected bugs resulting from changes in the codebase somewhere else, if a test is ran after a breaking change, it _should_ show any functions that haven't been adapted to the new changes.
* When bugs do occur, well written unit tests should be able to help locate where an error is occurring

## Unit Testing Frameworks

| Language  | Popluar Frameowrk   |
|---|---|
| Java  | JUnit   |
| PHP  | PHPUnit  |
| Python  | PyUnit  |
| C++  | CPPUnit  |

## Example Unit Tests
### Simple Java Multiplication
This test will use the JUnit framework to test a function in a class that should multiple two numbers and return the result.
```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

public class UnitTests {

    @Test
    public void multiplicationOfNumbers() {
        MathsClass testClass = new MathsClass ();

        // assert statements
        assertEquals("10 x 10 = 100", 100, testClass .multiply(10, 10));
        assertEquals("52.5 x 14.47 = 759.675", 759.675, testClass .multiply(52.5, 14.47));
        assertEquals("0 x 0 = 0", 0, testClass .multiply(0, 0));
    }
}
```

## References
1. Me
1. I should google something to put here
1. I just wrote this out