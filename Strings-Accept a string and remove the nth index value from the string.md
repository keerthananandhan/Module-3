# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
def remove(text, n):
  # Initialize an empty string to store the new string
  a = ""

  # Iterate over each index of the string
  for i in range(len(text)):
    # Append the character if the current index is not equal to n
    if i != n:
      a += text[i]

  return a


# Accept input string and index from the user
string = input("Enter a string: ")
n = int(input("Enter the index to remove: "))

# Call the function and print the final result
result = remove(string, n)
print("Modified string:", result)
```

## Output
```
Enter a string: Python
Enter the index to remove: 2
Modified string: Pyhon
```
## Result
The Python program successfully defines the remove function, skips the character at index n (i != n), and returns the updated string (Pyhon when removing index 2 from Python).
