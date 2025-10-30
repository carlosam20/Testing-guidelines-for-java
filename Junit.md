public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }
}

# New Way JUNIT5

import org.junit.jupiter.api.*;

public class CalculatorJUnit5Test {

    private Calculator calculator;
	//Before running the test
    @BeforeEach
    void setUp() {
        calculator = new Calculator();
        System.out.println("Setting up for test");
    }
	//After running the test
    @AfterEach
    void tearDown() {
        calculator = null;
        System.out.println("after test");
    }

    @Test
    void testAddition() {
        System.out.println("addition test");
        //Checks that the result that the function creates with assert
        assertEquals(4, calculator.add(2, 2));
    }

    @Test
    void testSubtraction() {
        System.out.println("subtraction test");
        assertEquals(2, calculator.subtract(4, 2));
    }
}



# Old Way JUNIT 4


import org.junit.*;

public class CalculatorJUnit4Test {

    private Calculator calculator;

    @Before
    public void setUp() {
        calculator = new Calculator();
        System.out.println("Setting up for test");
    }

    @After
    public void tearDown() {
        calculator = null;
        System.out.println("after test");
    }

    @Test
    public void testAddition() {
        System.out.println("addition test");
        assertEquals(4, calculator.add(2, 2));
    }

    @Test
    public void testSubtraction() {
        System.out.println("subtraction test");
        assertEquals(2, calculator.subtract(4, 2));
    }
}