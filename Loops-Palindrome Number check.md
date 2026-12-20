## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num = int(input("Enter a number: "))
temp = num
rev = 0
while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10
if rev == num:
    print(num, "is a palindrome.")
else:
    print(num, "is not a palindrome.")

```
## Output
<img width="1242" height="283" alt="image" src="https://github.com/user-attachments/assets/a86bdf3b-61f8-4922-bc6f-3ae450737594" />

<img width="1210" height="286" alt="image" src="https://github.com/user-attachments/assets/1a95f5c1-3a63-40ce-ab76-ac61137d7907" />

## Result
Thus, the Python program to check whether a given number is a palindrome was successfully executed, and the output was verified.
