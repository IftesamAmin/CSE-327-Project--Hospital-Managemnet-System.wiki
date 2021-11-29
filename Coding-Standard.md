# Coding Standard: (Python)
 ## Naming Conventions:
## Variable Name:
Variable name cannot be ambiguous. Variable name should be meaningful so that we can understand what kind of data the variable actually stores. Variable name will be in lower case. For multiple word variable the name should be in “lower_case_with_underscore”.

## Example:
doctor

doctor_name

## Constants:
Constants mean the variables which stored values won’t be changed throughout the program. Constants name will be of all upper case with underscores separating words.

## Example:
mple:EMERGENCY_CONTACT_NUMBER

MAX_SALARY

TOTAL

## Method Name:
Method name should be in lower case. For multiple word variable the name should be in “lower_case_with_underscore”.

## Example:
def my_print_function():
….print(“Hello world!”)

## Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the name should be in “lower_case_with_underscore”.

## Class Name:
Class name must be of PascalCase.

## Example:
Class MyPrintingClass:
….print(“This class is for printing.)

## Exception Names:
Since exception should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (If the exception actually is an error).

## Indentation:
We will use 4 spaces per indentation level.

## Example:
If is_full==True:
….print(“The jar is full”.)