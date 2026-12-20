# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

a = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])

b = np.array([10, 20, 30])

c = np.delete(a, 1, axis=1)
d = np.insert(c, 1, b, axis=1)

print("Original Array:")
print(a)

print("Updated Array:")
print(d)
```
## Output
<img width="172" height="247" alt="image" src="https://github.com/user-attachments/assets/030a96b6-03fa-4081-ba20-d054128f85cb" />

## Result
Thus, the NumPy program to delete the second column and insert a new column at the same position was executed successfully.
