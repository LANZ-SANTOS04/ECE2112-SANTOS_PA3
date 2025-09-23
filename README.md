# ECE2112 PA3
This repository belongs to Lanz Jeremy M. Santos of 2ECE-C, and it contains the Performance Assessment 3 for Advanced Computer Programming and Algorithms course.

# EXPERIMENT 3 - PYTHON DATA ANALYSIS (PANDAS)
<br />
Write a Python script/code in the Jupyter Notebook to do the given problems
<br />

# PROBLEM 1

Using knowledge obtained from the experiment and demonstrations:

a. Load the corresponding .csv file into a data frame named cars using pandas

b. Display the first five and last five rows of the resulting cars.

<br />
<br />

The first thing to do when coding pandas is to import the pandas library. The next task is to download a csv file and load it into the notebook.
<br />
<br />

**CODE**
```python
import pandas as pd #import the pandas library for python data analysis access throughout the code
df = pd.read_csv('cars.csv') #accesses the file name "cars.csv" and loads it into the notebook
```
<br />
<br />

**RESULT:**
<br />

<img width="569" height="847" alt="image" src="https://github.com/user-attachments/assets/7842853f-54e6-463c-9372-0dd6d8eb2e4e" />

<br />
<br />

Next thing said on the instruction is to display the first and last five rows of the resulting cars. This can be done by using the codes head() and tail()

<br />

Since we loaded the file to df dataframe, we will use it to display the requirements of the experiment

<br />

**CODE**

```python
df.head() #displays the first five rows of the resulting cars.
```
<br />
<br />

**RESULT**

<br />

<img width="705" height="236" alt="image" src="https://github.com/user-attachments/assets/3081bfbc-e314-4f7f-9907-9f35e91bcd19" />

<br />
<br />


``` python
df.tail() #displays the last five rows of the resulting cars.
```

<br />
<br />

**RESULT**

<br />

<img width="680" height="227" alt="image" src="https://github.com/user-attachments/assets/c475410c-c725-4e77-9b76-414765052869" />

<br />
<br />

The codes 'df.head()' & 'df.tail()' are used to display the first and last five rows of a given table.

<br />
<br />

# PROBLEM 2

Using the dataframe cars in problem 1, extract the following information using subsetting, slicing and
indexing operations.

a. Display the first five rows with odd-numbered columns (columns 1, 3, 5, 7...) of cars.

b. Display the row that contains the ‘Model’ of ‘Mazda RX4’.

c. How many cylinders (‘cyl’) does the car model ‘Camaro Z28’ have?

d. Determine how many cylinders (‘cyl’) and what gear type (‘gear’) do the car models ‘Mazda RX4
Wag’, ‘Ford Pantera L’ and ‘Honda Civic’ have.

<br />
<br />

The first task for this problem is to display the first five rows with odd-numbered columns. As shown above, the first five rows with odd numbered columns are:

"Model"	"cyl"	"hp"	"wt"	"vs"

using df.iloc , we will locate these first five rows.

<br />
<br />

```python
df.iloc[:4, ::2] #locates the said condition where [n:n, n::n] is [row range, column range]
```

<br />

**RESULT**

<br />

<img width="357" height="226" alt="image" src="https://github.com/user-attachments/assets/9e3f58c5-3ad7-480a-a11d-409ade1bb8e8" />

<br />
<br />
<br />

The next task is to display the row that contains the ‘Model’ of ‘Mazda RX4’.
Since the row that contains the condition is at the first row, we simply use the code df.iloc again but only putting row number.

<br />
<br />

```python
df.iloc[[1]] #locates the said condition using [[n]] where n is the row. 
```
<br />

**RESULT:**

<br />

<img width="693" height="74" alt="image" src="https://github.com/user-attachments/assets/afc08d8f-c737-4de3-9be3-3c435fd957b5" />

<br />
<br />
<br />

The next task is to display how many cylinders (‘cyl’) does the car model ‘Camaro Z28’ have.
We will use the code "df.loc" to locate the row using [row, column name]

<br />

```python
df.loc[[23], ('Model', 'cyl')] #locates the row using [row, column name]
```
<br />

**RESULT**

<br />

<img width="186" height="76" alt="image" src="https://github.com/user-attachments/assets/aca478ea-a459-4723-a8d9-35fcf7f72118" />

showing that the car has 8 cylinders.

<br />
<br />

The last task is to determine how many cylinders (‘cyl’) and what gear type (‘gear’) do the car models ‘Mazda RX4 Wag’, ‘Ford Pantera L’ and ‘Honda Civic’ have.

We use df.set_index('sample').loc to set the 'Model' name as an index to replace the numerical value in the index.


```python
df.set_index('Model').loc[['Mazda RX4 Wag', 'Ford Pantera L', 'Honda Civic'], ['cyl', 'gear']] #same as df.loc where indexes are [[row], [column]]
```

['Mazda RX4 Wag', 'Ford Pantera L', 'Honda Civic'] was used instead of a numerical value for 'row' because we set the 'Model' as an index.

<br />

**RESULT**

<br />

<img width="255" height="189" alt="image" src="https://github.com/user-attachments/assets/fbc17f5c-3e75-4808-b3ae-c48bef74bfde" />

<br />

# END

**Thank you for reading my README file! If you want to see my jupyter notebook code, just access it through the attached file "SANTOS_PA3.ipynb" in the same repository as this README file.**

<br />

**VERSION HISTORY**

first version: Sep 16, 2025

current version: Sep 23, 2025

(changed whole readme and changed format into more detailed line by line explanation)
