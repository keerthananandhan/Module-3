# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
# Define a tuple x with some letters and numbers
x = ("p", "y", "t", "h", "o", "n", 4, 8, 12)

# Check if the string 'n' exists within the tuple
has_n = "n" in x

# Check if the integer 8 exists within the tuple
has_8 = 8 in x

# Print the results
print("Does 'n' exist in the tuple?", has_n)
print("Does 8 exist in the tuple?", has_8)
```

## Output
```
Does 'n' exist in the tuple? True
Does 8 exist in the tuple? True
```
## Result
The Python program defines tuple x containing letters and numbers, uses the in operator to check for 'n' and 8, and prints True for both checks.
