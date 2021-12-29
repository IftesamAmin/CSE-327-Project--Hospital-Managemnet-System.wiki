# Unit testing framework: Unittest
Unit testing is a type of software test where individual units or components of the software are tested. The purpose is that each unit of software code performs with expectation. Unit testing is done by developers during the development of an application. Unit tests separate a section of code and verify its validity. A unit can be an individual function, method, method, module, or object. Unit test Testing is the first level of software testing where the smallest testable parts of the software are tested. This is used to validate that each unit of the software performs as designed.

## Learning Unittest from the given youtube tutorial: [Unit testing tutorial](https://www.youtube.com/watch?v=6tNS--WetLI)


## test fixture:

A test fixture is used as a baseline for running tests to ensure that there is a fixed environment in which tests are run so that results are repeatable. Examples:

creating temporary databases
starting a server process
test case

A test case is a set of conditions which is used to determine whether a system under test works correctly.

## test suite

Test suite is a collection of testcases that are used to test a software program to show that it has some specified set of behaviours by executing the aggregated tests together.

## test runner

A test runner is a component which set up the execution of tests and provides the outcome to the user.

# Use of some test

## test upper

This test is used to check if the given string is converted to uppercase or not. The assertEqual() statement returns true if the string returned is in uppercase. Code:

def test_upper(self):
self.assertEqual('apple'.upper(), 'APPLE')

## test isuper

This test is used to test the property of string which returns TRUE if the string is in uppercase else returns False. The assertTrue() / assertFalse() statement is used for this verification. Code:

def test_isupper(self):
self.assertTrue('APPLE'.isupper())
self.assertFalse('apple'.isupper())

## test split

This test is used to check the split function of the string which splits the string through the argument passed in the function and returns the result as list. The assertEqual() statement returns true in this case if the result matches the given output. Code:

1. def test_split(self):
2. s = 'This is apple'
3. self.assertEqual(s.split(), ['This', 'is', ‘apple’])
4. s.split(3)

# Testing Method

![Unit Testing Method 1](https://github.com/IftesamAmin/CSE-327-Project--Hospital-Managemnet-System/blob/main/Unit%20Testing%20Example/1.Testing%20Method.PNG)


# Testing Class

![](https://github.com/IftesamAmin/CSE-327-Project--Hospital-Managemnet-System/blob/main/Unit%20Testing%20Example/2.%20Testing%20tool.PNG)