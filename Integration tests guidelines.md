
Integration tests is testing multiple components at the same time recreating a real logical application workflow.



At some point, once you've written enough integration tests, you will naturally start questioning the abstract details of your designs and while doing so, you are already a much better programmer.

Here's an example of questions I might ask myself while writing integration tests which not only help with figuring out what to test, but also improving the design of the code.

> - **Am I missing any functionality?** Ensure the end user can do everything he intends to with what I've implemented
> - **Does this function need to be exposed to the end user?** Decide whether the functions should be public or private
> - **Am I following best practices?** Look for any chances of refactoring or implementing of code patterns that are more coherent.
> - **Do I myself need to look up how to use my own functions while writing integration tests?** If yes, then the function naming probably needs to be more intuitive. If I wrote the function, I should know how to use it without reading the docstring. If it is not clear to me, it will definitely not be clear to anyone else.
> - **Will I myself need to read my code later on to understand what it does?** If yes, then the function signature (docstring and argument names) is not clear enough. I wrote the function, I am responsible for writing a coherent function signature.
> - **Are the function inputs practical for the intended use case of the function?**
> - **Are the outputs of my exposed functions practical to the end user?**
> - **Are the exceptions raised by my functions easy to interact with?**

### [](https://dev.to/sourcehawk/improving-your-programming-skills-by-writing-tests-2231#what-does-an-integration-test-look-like)What does an integration test look like?

This is a pretty simple example of an integration test. In this example, we are testing a component that interacts with a real database.  

```
def test_integration():
    # Create a real database and insert a user for the test
    real_database = RealDatabase()
    real_database.insert_user(User(id=1, name='Alice'))

    # A component which interacts with the database
    component_to_test = Component(database=real_database)

    # The component is tested with a real database
    user = component_to_test.interact_with_database(user_id=1)
    assert user.id == 1
    assert user.name == 'Alice'
```

Note that an external system such as a database is not necessary for a test to be considered an integration test. You can more often than not think of your code as a hierarchical structure, where the top level is the end users interface and the bottom level is the smallest unit of code. An integration test is a test that verifies the interaction between either two or more components at the same level in this hierarchy or verifies the interaction between two or more levels (or both). This can be an interface that interacts with another interface on a lower level or at the same level, or a function interacting with a database/file system/network etc. An integration test can also mock specific levels of the hierarchy to test the interaction between the levels that are not mocked. This is illustrated in the diagrams below.

[![code hierarchy in integration tests](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fkbot025fkna45apebdsj.png)](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fkbot025fkna45apebdsj.png)

### [](https://dev.to/sourcehawk/improving-your-programming-skills-by-writing-tests-2231#what-does-an-integration-test-not-look-like)**What does an integration test NOT look like?**

In a scenario where you mock out the entire interaction with other components, you are not writing an integration test. You are writing a unit test. This is a common misconception. Only if you are testing the interaction between two components, you are writing an integration test. If you are testing a single component in isolation, you are writing a unit test.  

```
def test_is_not_integration():
    # A mock is used to simulate the database
    mock_database = MockDatabase()
    mock_database.interaction.return_value = User(id=1, name='Alice')
    # A component which interacts with the database
    component_to_test = Component()
    component_to_test.database = mock_database
    # The component is tested in isolation as the database is mocked
    user = component_to_test.interact_with_database(user_id=1)
    assert user.id == 1
    assert user.name == 'Alice'
```