
# Python Week 6 Assignment

## Assignment Title
Python Programming Week 6: Exception Handling and Safe Functions

## Project Files

1. **safe_tools.py** - Contains three safe functions: safe_divide(), safe_number(), and get_field(). These functions use exception handling to prevent common errors from crashing the program.

2. **README.md** - Provides information about the assignment, describes the Python file, and explains the importance of exception handling.

## Reflection

An if statement cannot catch "abc" on its own because the problem happens when Python tries to convert the text into an integer using int(). The conversion raises a ValueError, so I use try and except to handle the error and return a message instead of allowing the program to crash.
