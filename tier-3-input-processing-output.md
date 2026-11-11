# TIER 3 — PRACTICAL EXERCISE: INPUT → PROCESSING → OUTPUT

## 1. Introduction

A computer receives information, processes that information according to specific instructions, and produces a result.

This relationship is known as:

**INPUT → PROCESSING → OUTPUT**

For this exercise, I will design the logic of a simple calculator that performs four mathematical operations using the numbers 20 and 5:

1. Addition
2. Subtraction
3. Multiplication
4. Division

The calculator must also validate user inputs and handle errors appropriately.

## 2. Understanding Input

Input refers to the information supplied to a computer before processing begins.

Our calculator receives three inputs:

| Input | Example | Purpose |
|---|---|---|
| First number | 20 | First value for the calculation |
| Second number | 5 | Second value for the calculation |
| Operation | Addition | Determines the calculation to perform |

The calculator needs all three inputs before it can perform the requested operation.

For example, if a user enters 20 and 5 but does not select an operation, the calculator cannot determine what calculation to perform.

It should display:

"Please choose an operation."

The calculator must also validate its numerical inputs. If a user enters text such as "twenty" instead of a valid number, or leaves a required field empty, the calculator should reject the input and request a valid value.

## 3. Understanding Processing

Processing is the stage where the computer performs an operation on the supplied inputs.

The calculator must first identify the selected operation and then follow the appropriate calculation path.

### A. Addition

Input:
- First number: 20
- Second number: 5
- Operation: Addition

Processing:

20 + 5

Output:

**25**

### B. Subtraction

Input:
- First number: 20
- Second number: 5
- Operation: Subtraction

Processing:

20 - 5

Output:

**15**

### C. Multiplication

Input:
- First number: 20
- Second number: 5
- Operation: Multiplication

Processing:

20 × 5

Output:

**100**

### D. Division

Input:
- First number: 20
- Second number: 5
- Operation: Division

Processing:

20 ÷ 5

Output:

**4**

### Summary of Calculations

| First Number | Second Number | Operation | Processing | Output |
|---:|---:|---|---|---:|
| 20 | 5 | Addition | 20 + 5 | 25 |
| 20 | 5 | Subtraction | 20 - 5 | 15 |
| 20 | 5 | Multiplication | 20 × 5 | 100 |
| 20 | 5 | Division | 20 ÷ 5 | 4 |

The calculator must perform only the operation selected by the user.

## 4. Input Validation and Error Handling

A well-designed calculator should not blindly process every input. It must check whether the supplied information is valid before performing the requested operation.

### A. Invalid Numerical Input

If the user enters text instead of a number, or leaves a required input empty, the calculator should:

- Reject the invalid input.
- Display "Invalid input. Please enter a valid number."
- Ask the user to enter the value again.

It should not attempt to calculate using invalid numerical data.

### B. Division by Zero

Division by zero is mathematically undefined.

For example:

20 ÷ 0

The calculator cannot perform this operation because there is no number that, when multiplied by zero, produces 20.

If the computer attempts this operation, it encounters a division-by-zero error.

The calculator must check the second number before performing division.

If:
- Operation = Division
- Second number = 0

Then it must:

1. Stop the calculation.
2. Display "Cannot divide by zero. Please enter a second number that is not zero."
3. Allow the user to enter another number or select a different operation.

The calculator must not return zero or crash.

Returning zero would be misleading because 20 divided by zero is not zero.

### C. Zero in Other Mathematical Operations

Zero is not invalid for every mathematical operation.

For example:

- 20 + 0 = 20
- 20 - 0 = 20
- 20 × 0 = 0

These are valid calculations.

Therefore, the calculator should only reject zero as the second number when the selected operation is division.

The correct condition is:

**IF operation is Division AND second number is zero, display a division-by-zero error.**

Otherwise, the calculator should continue with the selected valid operation.

### D. Unsupported Operations

The calculator is designed to support only four operations:

- Addition
- Subtraction
- Multiplication
- Division

If a user enters an unsupported operation, such as square root or power, the calculator should not guess what the user intended.

It should:

1. Reject the unsupported operation.
2. Display "Operation not supported. Please choose Addition, Subtraction, Multiplication, or Division."
3. Ask the user to select a supported operation.

This error is different from division by zero and should have its own message.

## 5. Understanding Output

Output is the information or result produced after the computer has processed the input.

When a calculation is successful, the calculator should display the complete mathematical expression and its result.

For example:

- 20 + 5 = 25
- 20 - 5 = 15
- 20 × 5 = 100
- 20 ÷ 5 = 4

Displaying the complete equation is clearer than displaying only the result because the user can understand which calculation produced it.

If an error occurs, the calculator should display an appropriate error message instead of an incorrect result.

## 6. Complete Calculator Algorithm

```text
START

1. Request the first number.

2. Validate the first number.
   IF invalid:
       Display "Please enter a valid number."
       Request the first number again.

3. Request the second number.

4. Validate the second number.
   IF invalid:
       Display "Please enter a valid number."
       Request the second number again.

5. Ask the user to select an operation.

6. Check whether the selected operation is supported.

   IF operation is Addition:
       RESULT = first_number + second_number

   ELSE IF operation is Subtraction:
       RESULT = first_number - second_number

   ELSE IF operation is Multiplication:
       RESULT = first_number * second_number

   ELSE IF operation is Division:
       IF second_number = 0:
           Display "Cannot divide by zero.
                    Please enter another number."
           Return to the input stage.
       ELSE:
           RESULT = first_number / second_number

   ELSE:
       Display "Operation not supported.
                Please choose a valid operation."
       Return to operation selection.

7. Display the complete equation and result.

8. Ask:
   "Do you want to perform another calculation? Yes / No"

9. IF Yes:
       Clear the previous result.
       Return to Step 1.

10. IF No:
        Display "Thank you for using the calculator."
        END.

END
```

## 7. IPO Representation

The entire calculator can be represented using the three stages:

| Stage | What happens | Example |
|---|---|---|
| Input | User supplies two numbers and an operation. | 20, 5, Addition |
| Processing | Computer validates inputs and performs the selected operation. | 20 + 5 |
| Output | Computer displays the result. | 25 |

For an invalid division:

| Stage | What happens | Example |
|---|---|---|
| Input | User supplies two numbers and an operation. | 20, 0, Division |
| Processing | Computer checks whether the second number is zero and stops before calculating. | Division by zero detected |
| Output | Computer displays an appropriate error message. | Cannot divide by zero. |

## 8. Programming Concepts Demonstrated

This exercise introduces several important programming concepts.

| Concept | Example from the calculator | Explanation |
|---|---|---|
| Input | First number, second number and operation | Information supplied by the user. |
| Variables | `first_number`, `second_number`, `operation` | Store information for processing. |
| Data validation | Checking whether inputs are valid numbers | Prevents invalid data from being processed. |
| Conditional statements | `IF operation == "Addition"` | Allows the computer to make decisions. |
| Arithmetic operators | `+`, `-`, `*`, `/` | Perform mathematical calculations. |
| Error handling | Checking for division by zero | Prevents invalid operations from being executed. |
| Output | Displaying the equation and result | Communicates the processing result. |
| Loop | Asking whether the user wants another calculation | Allows the calculator to repeat its process. |

## 9. Conclusion

This exercise demonstrates how a computer receives information, processes it according to instructions and produces an output.

The calculator does not simply receive two numbers and automatically know what to do. It needs a selected operation and clear instructions explaining how to process the supplied values.

It must also validate inputs and handle exceptional situations, such as division by zero and unsupported operations.

A particularly important lesson is that zero is not always an invalid input. Its validity depends on the operation being performed.

**Objective achieved:** I have demonstrated how the Input → Processing → Output model works and how validation, conditional logic and error handling help a computer process information correctly.
