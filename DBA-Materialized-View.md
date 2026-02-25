## What is a Materialized View?

**A Materialized View is a database object that stores the result of a query physically.**

Unlike a `normal view`, which is just a stored SQL statement, a materialized view contains data and occupies storage.

## Why Materialized Views Are Needed

`In large databases:`

* Queries on huge tables
* Complex joins
* Aggregations (SUM, COUNT, GROUP BY)

can be slow and resource-heavy.

`A materialized view:`

* Precomputes the result
* Stores it physically
* Returns results much faster

This makes it ideal for reporting, analytics, and data warehousing.

***

## Creating Materialized View step by step

**1. Environment Setup**
```
. oraenv
prod
sqlplus scott/tiger
```

Formatting for better output:
```
set lines 200
set pages 200
```

**2. Base Table Verification**

`Check the base table:`
```
select * from emp;
```

This table (EMP) will be used to demonstrate views and materialized views.

**3. Normal View vs Base Table**

`Base Table`
```
select * from emp_t;
```

`View`
```
select * from emp_t_v;
```
`To verify view details:`
```
desc dba_views;
```

`Check owner and definition:`
```
select owner, view_name, text from dba_views where view_name = 'EMP_T_V';
```

**4. Creating a Materialized View**

`Grant Required Privilege`

**If you get a privilege error:**
```
grant create materialized view to scott;
```

`Reconnect:`
```
conn scott/tiger
Create Materialized View create materialized view emp_t_m as select * from emp;
```

`Verify creation:`
```
select * from emp_t_m;
desc emp_t_m;
```

**5. Testing Data Consistency**

`Update Base Table`
```
update emp set sal = 5000;
commit;
```

`Check base table:`
```
select * from emp;
```

`Check materialized view:`
```
select * from emp_t_m;
```

**Observation:**

* The materialized view still shows old values.
* This proves that a materialized view stores physical data, unlike a normal view.

**6. Refreshing the Materialized View**

`Manual refresh using DBMS package:`
```
exec dbms_mview.refresh('EMP_T_M');
```

`Verify after refresh:`
```
select * from emp_t_m;
```

Now the materialized view reflects the updated data.
***
