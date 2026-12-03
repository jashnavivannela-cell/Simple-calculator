# Simple Calculator

A small browser-based calculator built with HTML, CSS, and JavaScript.

## Run
1. Extract the project folder.
2. Open `index.html` in a web browser.
3. Enter two numbers and click `+`, `−`, `×`, or `÷`.

## Features
- Two numeric inputs.
- Separate JavaScript functions for addition, subtraction, multiplication, and division.
- Validation for blank/invalid input.
- Clear division-by-zero message.
- Responsive layout and accessible result announcements.

## Five test examples

| Test | First number | Second number | Operation | Expected result |
|---|---:|---:|---|---|
| 1 | 12 | 8 | Add (+) | 20 |
| 2 | 15 | 6 | Subtract (−) | 9 |
| 3 | 7 | 5 | Multiply (×) | 35 |
| 4 | 20 | 4 | Divide (÷) | 5 |
| 5 | 9 | 0 | Divide (÷) | Error: Cannot divide by zero |

Also verify that leaving either field blank shows: `Please enter both numbers.`

## What I changed
I created a simple calculator interface with two number fields and four operation buttons. I added separate functions for each calculation and validation messages for missing or invalid values and division by zero.

## What I learned
I learned how to read values from HTML inputs, convert them to numbers, call JavaScript functions from button clicks, and validate user input before calculating.
