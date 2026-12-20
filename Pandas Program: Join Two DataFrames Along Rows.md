# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3'],
    'name': ['Anna', 'James', 'John'],
    'marks': [85, 90, 78]
}

student_data2 = {
    'student_id': ['S4', 'S5'],
    'name': ['Emily', 'David'],
    'marks': [88, 95]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0)

print(df3)
```
## Output
<img width="340" height="172" alt="image" src="https://github.com/user-attachments/assets/faa01666-59fa-4e42-9fc7-c3b2d9da81f1" />

## Result
Thus, the Pandas program to join two DataFrames along rows using pd.concat() was executed successfully.
