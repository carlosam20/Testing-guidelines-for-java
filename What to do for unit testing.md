### Do's and Don'ts of Unit Testing

Remember the following guidelines while writing tests for your methods:

- Do test if the expected output of a method matches the actual one.
    
- Do test whether the function calls made inside the method are occurring the desired number of times.
    
- Do not try to test code that is not a part of the method under test.
    
- Do not make API calls, database connections, or network requests while writing your tests.