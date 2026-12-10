# Loops in Python: Palindrome Number Checker

## 🎯 Aim

To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm

1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to `0` to store the reversed number.
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - Calculate `rev = (10 * rev) + temp % 10`.
     - Update `temp = temp // 10`.
5. Compare `rev` with `num`.
6. If both are equal, print `"Palindrome"`.
7. Otherwise, print `"Not a Palindrome"`.
8. End the program.

## 🧾 Program

```python
num = int(input())
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```

## 📤 Output

**Example 1:**

```text
Input:
121

Output:
Palindrome
```

**Example 2:**

```text
Input:
123

Output:
Not a Palindrome
```

## ✅ Result

Thus, the Python program to check whether a given number is a palindrome using a `while` loop was successfully executed.
