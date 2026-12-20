# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
f = open("story.txt", "r")

count = 0

for line in f:
    if not line.startswith('T'):
        count = count + 1

f.close()

print("Number of lines:", count)
```
## Output
<img width="1302" height="488" alt="image" src="https://github.com/user-attachments/assets/b3a28b90-e653-4335-8c01-a5ed214265d8" />

## Result
Thus, the Python program to count the number of lines that do not start with the alphabet 'T' in a text file was executed successfully.
