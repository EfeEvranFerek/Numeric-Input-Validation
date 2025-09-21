# Numeric Input Validation in C++ (Embedded-Oriented)

This project demonstrates a simple **numeric input validation system** in C++.  
Although shown in a console application, the same principle is highly relevant for **embedded systems**,  
where incorrect or noisy inputs (e.g., from sensors or user interfaces) must be handled gracefully.

## 🛠️ Features
- Validates user input to ensure only correct numeric values are accepted
- Uses `cin.good()`, `cin.clear()`, and `cin.ignore()` for error handling
- Prevents crashes or undefined behavior when invalid input is entered
- Demonstrates a **robust loop mechanism** that can be adapted for embedded systems

## 📂 Files
- `numeric input validation.cpp` → Source code

## ▶️ How to Compile & Run
```bash
g++ "numeric input validation.cpp" -o validate
./validate

## Example Output
Enter an integer: abc
Incorrect input entered.
Enter an integer: 45.123
Number entered is 45.123
