# 🔺 Looping (Patterns) – Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal's Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Use a `for` loop to iterate through the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Initialize the first value as `1`.
   - Calculate the next values using the formula:
     
     `C(n, k) = n! / (k! × (n-k)!)`
5. Print all rows of Pascal's Triangle.
6. End the program.

---

## 🧪 Program

```python
n = int(input())

for i in range(n):
    print(" " * (n - i), end="")

    value = 1

    for j in range(i + 1):
        print(value, end=" ")
        value = value * (i - j) // (j + 1)

    print()
```

## 📤 Sample Output

**Example:**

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

---

## ✅ Result

Thus, the Python program to generate Pascal's Triangle using looping statements was successfully executed.
