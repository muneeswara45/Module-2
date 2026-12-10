# Functions – Modulo Operation Using a User-Defined Function in Python

## 🎯 Aim

To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm

1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, calculate the modulo using `a % b`.
3. Return the calculated result.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.
6. Print the returned result.

## 🧾 Program

```python
def result(a, b):
    return a % b

a = int(input())
b = int(input())

print(result(a, b))
```

## 📤 Output

**Example:**

```text
Input:
10
3

Output:
1
```

## ✅ Result

Thus, the Python program to calculate the modulo of two numbers using a user-defined function and the `%` operator was successfully executed.


