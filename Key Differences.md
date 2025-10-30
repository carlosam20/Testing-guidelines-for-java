
| Topic                              | JUnit 5                                                                                            | JUnit 4                                                         |
| ---------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| ****Architecture****               | Modular and extensible, supports Java 8 features including lambdas.                                | Monolithic architecture, limited Java 8 support.                |
| ****Annotations****                | Introduces new annotations: @BeforeEach, @AfterEach, @BeforeAll, @AfterAll.                        | Provides older set: @Before, @After, @BeforeClass, @AfterClass. |
| ****Test Extensions****            | Supports powerful extension model with @ExtendWith for parameter resolution, post-processing, etc. | Limited extension support; relies on test runners.              |
| ****Parameterized Tests****        | Built-in support using @ParameterizedTest, @ValueSource, etc.                                      | Requires @RunWith(Parameterized.class).                         |
| ****Conditional Test Execution**** | Provides annotations like @EnabledOnOs, @EnabledIf.                                                | Very limited conditional support.                               |
| ****Dynamic Tests****              | Supports runtime test generation via @TestFactory.                                                 | Only static test methods supported.                             |
| ****Assertions****                 | More flexible with assertAll, multiple assertions per test.                                        | Basic assertions from org.junit.Assert.                         |
| ****Tagging & Filtering****        | Supports tagging with @Tag for grouping/filtering tests.                                           | Limited tagging support.                                        |
| ****IDE Support****                | Growing support in modern IDEs.                                                                    | Mature support across IDEs.                                     |
| ****Compatibility****              | Not backward-compatible with JUnit 4. Migration is required.                                       | Has backward compatibility with JUnit 3.                        |

### 3.1. Annotations[](https://www.baeldung.com/junit-5-migration#1-annotations)

JUnit 5 comes with important changes to its annotations. Instead of _@org.junit.Test_ we now need to use _@org.junit.jupiter.api.Test_.

**The most important one is that we can no longer use the _@Test_ annotation for specifying expectations.**

The _expected_ parameter in JUnit 4:

```java
@Test(expected = Exception.class)
public void shouldRaiseAnException() throws Exception {
    // ...
}
```

Now we can use the method _assertThrows_:

```java
void shouldRaiseAnException() throws Exception {
    Assertions.assertThrows(Exception.class, () -> {
        //...
    });
}
```

The _timeout_ attribute in JUnit 4:

```java
@Test(timeout = 1)
public void shouldFailBecauseTimeout() throws InterruptedException {
    Thread.sleep(10);
}
```

Now the _assertTimeout_ method in JUnit 5:

```java
@Test
void shouldFailBecauseTimeout() throws InterruptedException {
    Assertions.assertTimeout(Duration.ofMillis(1), () -> Thread.sleep(10));
}
```

Here are some other annotations that were changed within JUnit 5:

- _@Before_ annotation is now _@BeforeEach_
- _@After_ annotation is now _@AfterEach_
- _@BeforeClass_ annotation is now _@BeforeAll_
- _@AfterClass_ annotation is now _@AfterAll_
- _@Ignore_ annotation is now _@Disabled_

### 3.2. Assertions[](https://www.baeldung.com/junit-5-migration#2-assertions)

We can also write assertion messages in a lambda in JUnit 5, allowing the lazy evaluation to skip complex message construction until needed:

```java
@Test
void shouldFailBecauseTheNumbersAreNotEqual_lazyEvaluation() {
    Assertions.assertTrue(
      2 == 3, 
      () -> "Numbers " + 2 + " and " + 3 + " are not equal!");
}
```

Furthermore, we can group assertions in JUnit 5:

```java
@Test
void shouldAssertAllTheGroup() {
    List<Integer> list = Arrays.asList(1, 2, 4);
    Assertions.assertAll("List is not incremental",
        () -> Assertions.assertEquals(list.get(0).intValue(), 1),
        () -> Assertions.assertEquals(list.get(1).intValue(), 2),
        () -> Assertions.assertEquals(list.get(2).intValue(), 3));
}
```

### 3.3. Assumptions[](https://www.baeldung.com/junit-5-migration#3-assumptions)

The new _Assumptions_ class is now in _org.junit.jupiter.api.Assumptions_. JUnit 5 fully supports the existing assumptions methods in JUnit 4, and also adds a new set of methods allowing us to run some assertions under specific scenarios only:

```java
@Test
void whenEnvironmentIsWeb_thenUrlsShouldStartWithHttp() {
    assumingThat("WEB".equals(System.getenv("ENV")),
      () -> assertTrue("http".startsWith(address)));
}
```

### 3.4. Tagging and Filtering[](https://www.baeldung.com/junit-5-migration#4-tagging-and-filtering)

In JUnit 4, we could group tests by using the _@Category_ annotation. In JUnit 5, the _@Category_ annotation is replaced by the _@Tag_ annotation:

```java
@Tag("annotations")
@Tag("junit5")
class AnnotationTestExampleUnitTest {
    /*...*/
}
```

We can include/exclude particular tags using the _maven-surefire-plugin_:

```xml
<build>
    <plugins>
        <plugin>
            <artifactId>maven-surefire-plugin</artifactId>
            <configuration>
                <properties>
                    <includeTags>junit5</includeTags>
                </properties>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 3.5. New Annotations for Running Tests[](https://www.baeldung.com/junit-5-migration#5-new-annotations-for-running-tests)

In JUnit 4, we used the _@RunWith_ annotation to integrate the test context with other frameworks or to change the overall execution flow in the test cases.

With JUnit 5, we can now use the _@ExtendWith_ annotation to provide similar functionality.

As an example, to use the Spring features in JUnit 4:

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(
  {"/app-config.xml", "/test-data-access-config.xml"})
public class SpringExtensionTest {
    /*...*/
}
```

In JUnit 5, it’s a simple extension:

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(
  { "/app-config.xml", "/test-data-access-config.xml" })
class SpringExtensionTest {
    /*...*/
}
```

### 3.6. New Test Rules Annotations[](https://www.baeldung.com/junit-5-migration#6-new-test-rules-annotations)

In JUnit 4, we used the _@Rule_ and @_ClassRule_ annotations to add special functionality to tests.

In JUnit 5. we can reproduce the same logic using the _@ExtendWith_ annotation.

For example, say we have a custom rule in JUnit 4 to write log traces before and after a test:

```java
public class TraceUnitTestRule implements TestRule {
 
    @Override
    public Statement apply(Statement base, Description description) {
        return new Statement() {
            @Override
            public void evaluate() throws Throwable {
                // Before and after an evaluation tracing here 
                ...
            }
        };
    }
}
```

And we implement it in a test suite:

```java
@Rule
public TraceUnitTestRule traceRuleTests = new TraceUnitTestRule();
```

In JUnit 5, we can write the same in a much more intuitive manner:

```java
public class TraceUnitExtension implements AfterEachCallback, BeforeEachCallback {

    @Override
    public void beforeEach(TestExtensionContext context) throws Exception {
        // ...
    }

    @Override
    public void afterEach(TestExtensionContext context) throws Exception {
        // ...
    }
}
```

Using JUnit 5’s _AfterEachCallback_ and _BeforeEachCallback_ interfaces, available in the _org.junit.jupiter.api.extension_ package, we can easily implement this rule in the test suite:

```java
@ExtendWith(TraceUnitExtension.class)
class RuleExampleUnitTest {
 
    @Test
    void whenTracingTests() {
        /*...*/
    }
}
```

### 3.7. JUnit 5 Vintage[](https://www.baeldung.com/junit-5-migration#7-junit-5-vintage)

JUnit Vintage aids in the migration of JUnit tests by running JUnit 3 or JUnit 4 tests within the JUnit 5 context.

We can use it by importing the JUnit Vintage Engine:

```xml
<dependency>
```

```xml

    <groupId>org.junit.vintage</groupId>
    <artifactId>junit-vintage-engine</artifactId>
    <version>${junit5.vintage.version}</version>
    <scope>test</scope>
</dependency>
```
