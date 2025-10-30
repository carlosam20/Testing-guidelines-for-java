

## 1. Introduction[](https://www.baeldung.com/junit-vs-mockito#introduction)

Software testing is a crucial stage in the software development lifecycle. It helps us evaluate, identify, and improve our [software’s quality](https://www.baeldung.com/cs/software-quality).

Testing frameworks help us with predefined tools that facilitate this process. In this article, we’re going to talk about JUnit, Mockito, how they help us, and the differences between the two frameworks.

## 2. What Is JUnit?[](https://www.baeldung.com/junit-vs-mockito#what-is-junit)

JUnit is one of the most widely used unit-testing frameworks and [JUnit 5](https://www.baeldung.com/junit-5) is its latest generation. This version focuses on Java 8 and above, and enables various styles of testing.

JUnit 5 runs test cases using assertions, annotations, and test runners. The framework is primarily targeted for [unit testing](https://www.baeldung.com/java-unit-testing-best-practices). It focuses mainly on methods and classes, isolated from other elements of the project.

Different from previous versions, JUnit 5 is composed of three different sub-projects:

- The JUnit Platform – crucial in launching testing frameworks on the JVM
- JUnit Jupiter – introduces a new programming model (requirements to write tests) and extension model (_Extension API_) to write the new generation tests
- JUnit Vintage – ensures compatibility with tests written using JUnit 3 and [Junit 4](https://www.baeldung.com/junit-4-rules)

For runtime, JUnit 5 requires Java 8 (or higher). However, code that is already compiled using previous versions of the JDK can still be tested.

Here is how a generic JUnit test class and method looks like:

```java
public class JunitVsMockitoUnitTest {
    @Test
    public void whenUsingJunit_thenObjectCanBeInstantiated() {
        InstantiableClassForJunit testableClass = new InstantiableClassForJunit();

        assertEquals("tested unit", testableClass.testableComponent());
    }
}
```

In the example above we’ve created a simple _InstantiableClassForJunit_ class with a single method that returns a _String_. Furthermore, looking at the class in Github, we’ll see that for the _assertEquals()_ method we imported the _Assertions_ class. This is a clear example that we’re using JUnit 5 (Jupiter) and not an older version.

## 3. What Is Mockito?[](https://www.baeldung.com/junit-vs-mockito#what-is-mockito)

[Mockito](https://www.baeldung.com/mockito-series) is a Java-based framework developed by Szczepan Faber and friends. It proposes a different approach (than traditional mocking libraries using expect-run-verify). We ask questions about interactions after execution.

This approach also means Mockito mocks usually don’t need expensive setup beforehand. Furthermore, it has a slim API and mocking can be started quickly. There is a single kind of mock and only one way of creating mocks.

Some other important features of Mockito are:

- ability to mock concrete classes and interfaces
- little annotation syntax sugar – _@Mock_
- clear error messages pointing to code line
- ability to create custom argument matchers

Here’s how the previous code looks with Mockito added:

```java
@ExtendWith(MockitoExtension.class)
public class JunitVsMockitoUnitTest {
    @Mock 
    NonInstantiableClassForMockito mock;

    // the previous Junit method

    @Test
    public void whenUsingMockito_thenObjectNeedsToBeMocked() {
        when(mock.nonTestableComponent()).thenReturn("mocked value");

        assertEquals("mocked value", mock.nonTestableComponent());
    }
}
```

Looking at the same class we notice that we’ve added an annotation (_@ExtendWith)_ over the class name. There are other ways to enable Mockito but we won’t go into detail here.

Next, we’ve mocked an instance of the needed class using the _@Mock_ annotation. Finally, in the test method, we’ve used the _when().thenReturn()_ construct.

It’s good to remember to use this construct before the _assert_ method. This lets Mockito know that when the specific method of the mocked class is called, it should return the mentioned value. In our case, this is _“mocked value”_ instead of _“some result”_, what it would normally return.

## 4. Differences Between JUnit and Mockito[](https://www.baeldung.com/junit-vs-mockito#differences-between-junit-and-mockito)

### 4.1. Test Case Structure[](https://www.baeldung.com/junit-vs-mockito#1-test-case-structure)

JUnit creates its structure using annotations. For example, we use _@Test_ above a method to signal that is a test method. Or _@ParametrizedTest_ to signal that the test method will run multiple times with different parameters. We use _@BeforeEach, @AfterEach, @BeforeAll,_ and _@AfterAll_ to signal that we want that method to be executed before or after one or all test methods.

On the other hand, Mockito helps us with these annotated methods. Mockito provides methods to create mock objects, configure their behavior (what they return), and verify certain interactions that took place (if the method was called, how many times, with what type of parameter, etc.).

### 4.2. Testing Scope[](https://www.baeldung.com/junit-vs-mockito#2-testing-scope)

As we’ve mentioned before, we use JUnit for unit testing. This means we create the logic to test individual components (methods) in isolation. Next, we use JUnit to run the testing logic and confirm the test outcome.

**On the other hand, Mockito is a framework that helps us generate objects (mocks) of certain classes and control their behavior during testing.** Mockito is more about the interactions during testing rather than actually doing the testing itself. We can use Mockito to simulate external dependencies during testing.

For example, we’re supposed to receive an answer from an endpoint. Using Mockito we mock that endpoint and decide its behavior when we call it during the test. This way we don’t have to instantiate that object anymore. Furthermore, sometimes we can’t even instantiate that object without having to refactor it.

### 4.3. Test Doubles[](https://www.baeldung.com/junit-vs-mockito#3-test-doubles)

The design of JUnit focuses on the concrete implementation of objects and test doubles. The latter means the implementation of fakes, and stubs (not mocks). Test doubles mimic real dependencies but have limited behavior specific to the objective we’re trying to accomplish.

On the other hand, Mockito works with dynamic objects (mocks created using reflection). When we use these mocks we personalize and control their behavior to suit our testing needs.

### 4.4. Test Coverage[](https://www.baeldung.com/junit-vs-mockito#4-test-coverage)

[JaCoCo](https://www.baeldung.com/jacoco) is a test coverage framework that works with JUnit, not Mockito. This is another clear example of the differences between the two frameworks.

Mockito is a framework that is used within JUnit. JaCoCo (or other code coverage libraries) can only be used with a testing framework.

### 4.5. Object Mocking[](https://www.baeldung.com/junit-vs-mockito#5-object-mocking)

With Mockito, we can specify expectations and behaviors for mock objects, speeding up the creation of desired testing scenarios.

JUnit focuses more on individual component testing using assertions. It does not have built-in mocking functionalities.