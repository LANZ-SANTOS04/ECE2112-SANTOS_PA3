# PROBLEM 1

**Purpose:**
  - Use pandas.read_csv to load the CSV file into Python, then quickly check the data by showing the first 5 and last 5 rows to make sure everything looks right.

**Example:**
```python
import pandas as pd
df = pd.read_csv('file.csv')
df.head()
```
``` python
df.tail()
```
# PROBLEM 2

**Purpose**
It’s mainly about picking out specific data from the table.
You’ll practice:
 - Choosing certain rows or columns—for example, just the odd-numbered columns.

 - Finding particular car models and checking details like how many cylinders or which gear they have.

```python
df.iloc[:n, :n]

df.loc[[n]]

df.set_index('sample').loc[['sample', 'sample'], ['sample']]
```
