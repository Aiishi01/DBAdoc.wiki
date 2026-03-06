## 1. AWR Report (Automatic Workload Repository)

An AWR report helps DBAs analyze database performance between two snapshots.

### Steps to Generate an AWR Report

`Step 1: Connect to the Database`

```
sqlplus / as sysdba
```

`Step 2: Navigate to the AWR Script Directory`
```
cd $ORACLE_HOME/rdbms/admin
```

`Step 3: Run the AWR Report Script`
```
@awrrpt.sql
```
<img width="657" height="246" alt="image" src="https://github.com/user-attachments/assets/164837c3-3f52-448c-94e6-fd1ddaeca12e" />

`Step 4: Select Report Type`

The system will ask for report format:

Example:
```
Enter value for report_type: html
```
**You can choose:**

* html
* text

> HTML format is easier to read.

<img width="862" height="303" alt="image" src="https://github.com/user-attachments/assets/a18c215c-e4d6-4a65-89f7-4749250ef56e" />

`Step 5: Select number of days`

Example:

```
Enter value for num_days: 2
```
<img width="627" height="392" alt="image" src="https://github.com/user-attachments/assets/029e6020-4182-4884-893a-5e7fb322df59" />

`Step 6: Select Snapshot Range`

Oracle will show available snapshots:

Enter:
```
Begin Snapshot ID: 13
End Snapshot ID: 17
```
<img width="471" height="226" alt="image" src="https://github.com/user-attachments/assets/4bbac4f3-c6f8-4aab-946c-cd5109a9f2dc" />

`Step 7: Provide Report Name`

Example:
```
awrrpt_1_13_17.html
```
The report will be generated in the current directory.

<img width="832" height="257" alt="image" src="https://github.com/user-attachments/assets/ebb849b3-6b3e-47b3-8fa8-3025d66bbc8f" />
<img width="731" height="470" alt="image" src="https://github.com/user-attachments/assets/6629e159-8054-420e-a293-f8fce578621b" />

`Step 8: To Download`

```
firefox awrrpt_1_13_17.html
```
<img width="642" height="93" alt="image" src="https://github.com/user-attachments/assets/faa2439d-ae24-4038-942a-5f1e89717f24" />
<img width="690" height="818" alt="image" src="https://github.com/user-attachments/assets/e4b11b23-777e-4c26-89c7-0a656eb6a7c6" />


***
