Some reasons why we couldn't reach 100% coverage:

We have test case on the the function calculating the total price of customer's choice. The method will return -1 if there are invalid input. There are test cases with invalid input and assertion to -1. However the coverage report doesn't cover the code of the functions.

There are other functions return name (for the admin page to display name of the item in the data base). There are test cases with `str(new_dish)`. This will run that name function and return the name. However the code coverage report also have similar problem which shows didn't cover the code.

Some code in our project are auto generated code by django framework, we are not using those code in our project. Therefore some code are not covered in the test case.