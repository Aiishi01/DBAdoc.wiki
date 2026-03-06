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

## 2. ADDM Report (Automatic Database Diagnostic Monitor)

The Oracle Database Automatic Database Diagnostic Monitor (ADDM) automatically analyzes AWR data and provides recommendations to improve database performance.

**Steps to Generate an ADDM Report**

`Step 1: Login to the Database as SYSDBA`

Open the SQL*Plus session.
```
sqlplus / as sysdba
```

`Step 2: Go to the Oracle Admin Script Directory`

Oracle keeps diagnostic scripts inside the rdbms/admin folder.
```
cd $ORACLE_HOME/rdbms/admin
```
Verify the script exists:
```
ls addmrpt.sql
```
`Step 3: Run the ADDM Script`

Execute the ADDM report script.
```
@addmrpt.sql
```
Oracle will begin an interactive questionnaire.

<img width="677" height="290" alt="image" src="https://github.com/user-attachments/assets/5abc58ae-f6db-4bd1-b78d-97599ae30c59" />

<img width="497" height="558" alt="image" src="https://github.com/user-attachments/assets/fa5945cc-ee56-4650-a013-40f738d8dc75" />

`Step 4: Select Database ID (DBID)`

Oracle displays the DBID automatically.
```
Enter value for begin_snap: 20
Enter value for end_snap: 21
```
<img width="471" height="226" alt="image" src="https://github.com/user-attachments/assets/1024bf6e-2f1f-40a9-af54-ec9252e38751" />

`Step 7: Provide Report Name`

Oracle asks for the report file name.

Example:
```
Enter value for report_name: addm_report_20_21.txt
```

<img width="663" height="198" alt="image" src="https://github.com/user-attachments/assets/fa53a650-a315-499e-97c3-c7ea425eabe7" />

or simply press Enter to accept the default.

`Step 8: View the Report`

Display it using:
```
cat addm_report_13_17.txt
```
<img width="580" height="632" alt="image" src="https://github.com/user-attachments/assets/9843710b-a452-427a-833f-5d9ca24d92a5" />

***

## 3. ASH Report (Active Session History)

Active Session History (ASH) captures information about active sessions in the database every second. It helps analyze short-term performance issues.

Steps to Generate ASH Report

Connect to the database:
```
sqlplus / as sysdba
```
Navigate to the script directory:
```
cd $ORACLE_HOME/rdbms/admin
````
Run the ASH report script:
```
@ashrpt.sql
```

***
