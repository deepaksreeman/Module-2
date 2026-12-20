# Module 2 - Python Programs

This README brings together five programs on built-in functions, functions, lambda expressions, loops, and patterns.

## Contents

1. [Binary Conversion](#1-binary-conversion)
2. [Modulo Calculator](#2-modulo-calculator)
3. [Lambda Addition](#3-lambda-addition)
4. [Pascal's Triangle](#4-pascals-triangle)
5. [Palindrome Number Check](#5-palindrome-number-check)

---

## 1. Binary Conversion

### Aim

To convert the number `16` into its binary representation using Python's built-in `bin()` function.

### Procedure

1. Assign `16` to variable `a`.
2. Convert `a` to binary using `bin()`.
3. Print the result.

### Program

```python
a = 16
binary_value = bin(a)
print(binary_value)
```

### Output

```text
0b10000
```

### Result

The program executes successfully and produces the expected output.

---

## 2. Modulo Calculator

### Aim

To define a function that accepts two values and prints their modulo using the `%` operator.

### Procedure

1. Define `result(a, b)` to calculate and print `a % b`.
2. Read two integers from the user.
3. Call `result()` with the input values.

### Program

```python
def result(a, b):
    print(a % b)


a = int(input())
b = int(input())
result(a, b)
```

### Output

```text
Input:
17
5

Output:
2
```

### Result

The program executes successfully and produces the expected output.

---

## 3. Lambda Addition

### Aim

To use a lambda function that accepts two values and returns their sum.

### Procedure

1. Read two integers from the user.
2. Define a lambda function that adds its two arguments.
3. Call the function and print the sum.

### Program

```python
a = int(input())
b = int(input())

add = lambda x, y: x + y
print(add(a, b))
```

### Output

```text
Input:
4
6

Output:
10
```

### Result

The program executes successfully and produces the expected output.

---

## 4. Pascal's Triangle

### Aim

To generate Pascal's Triangle for a number of rows provided by the user.

### Procedure

1. Read the number of rows.
2. For each row, begin with the coefficient `1`.
3. Calculate each next coefficient from the previous one.
4. Print the coefficients with leading spaces to form a triangle.

### Program

```python
rows = int(input())

for row in range(rows):
    print(" " * (rows - row - 1), end="")
    value = 1

    for column in range(row + 1):
        print(value, end=" ")
        value = value * (row - column) // (column + 1)

    print()
```

### Output

```text
Input:
5

Output:
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```

### Result

The program executes successfully and produces the expected output.

---

## 5. Palindrome Number Check

### Aim

To check whether a number is a palindrome using a loop.

### Procedure

1. Read a number and save a copy of it.
2. Reverse its digits using a `while` loop.
3. Compare the reversed number with the original.
4. Print whether it is a palindrome.

### Program

```python
num = int(input())
temp = num
rev = 0

while temp > 0:
    rev = 10 * rev + temp % 10
    temp //= 10

if rev == num:
    print("Palindrome")
else:
    print("Not Palindrome")
```

### Output

```text
Input:
121

Output:
Palindrome
```

### Result

The program executes successfully and produces the expected output.
