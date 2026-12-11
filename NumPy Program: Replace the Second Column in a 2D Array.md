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

```python
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the elements row by row:")
elements = []
for _ in range(rows):
    row = list(map(int, input().split()))
    elements.append(row)

arr = np.array(elements)

print("Enter the new column elements:")
new_col = list(map(int, input().split()))

deleted_arr = np.delete(arr, 1, axis=1)
updated_arr = np.insert(deleted_arr, 1, new_col, axis=1)

print("Original 2D Array:")
print(arr)
print("Updated 2D Array (Second Column Replaced):")
print(updated_arr)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row by row:
1 2 3
4 5 6
7 8 9
Enter the new column elements:
20 50 80
Original 2D Array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]
Updated 2D Array (Second Column Replaced):
[[ 1 20  3]
 [ 4 50  6]
 [ 7 80  9]]
```
## Result
