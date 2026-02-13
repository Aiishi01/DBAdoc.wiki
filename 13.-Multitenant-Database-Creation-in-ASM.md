# Configuration of Multitenant Architecture

### Overview

By looking at the information below, the PROD database is already configured.

<img width="1366" height="643" alt="VirtualBox_Primary_VM_13_02_2026_18_16_32" src="https://github.com/user-attachments/assets/3aeb8e2d-9c2f-4e5a-8b54-c8d4042f611c" />


In this setup, we need to create another database using Oracle Multitenant Architecture, consisting of:

* Container Database (CDB): `CDB`
* Pluggable Database (PDB): `pdb`

### Objective

_Create a new Container Database (CDB) with a Pluggable Database (PDB) using the DBCA (Database Configuration Assistant)._

## Steps to Create Multitenant Database

### `Step 1:` Navigate to Oracle Bin Directory

`Move to the Oracle bin location and execute the DBCA command`

```
cd /u01/app/oracle/product/19.0.0/dbhome_1/bin
./dbca 
```
<img width="910" height="103" alt="image" src="https://github.com/user-attachments/assets/19190b34-aad7-415d-a120-0fce732c512c" />

---

### `Step 2:` Select Database Operation

`Choose Create a Database`

<img width="812" height="627" alt="image" src="https://github.com/user-attachments/assets/09b3c19f-d45c-41ee-a6f3-64c22c86cabc" />

---

### `Step 3:` Select Database Creation Mode

`Choose Advanced Configuration (recommended for multitenant setup)`

<img width="816" height="630" alt="image" src="https://github.com/user-attachments/assets/63965490-ae36-488a-889b-3307d7aec347" />

---

### `Step 4:` Deployment Type

`Select Oracle Single Instance Database`

<img width="813" height="622" alt="image" src="https://github.com/user-attachments/assets/d27f4883-cdb7-4b7a-bf21-a09581c7bf01" />

---

### `Step 5:` Specify Database Identification Details

* Global Database Name: `CDB`
* SID: `CDB`
* Create as Container Database: `Yes`
* Pluggable Database Name: `pdb`

<img width="817" height="633" alt="image" src="https://github.com/user-attachments/assets/4562ef98-e518-415d-a5a5-0fe2280b3b8d" />

---

### `Step 6:` Storage Option

`Choose the appropriate storage option:`

<img width="822" height="622" alt="image" src="https://github.com/user-attachments/assets/8f4942c1-06d9-4a05-af2e-2147ea97da75" />
<img width="1227" height="747" alt="image" src="https://github.com/user-attachments/assets/b88adef5-0241-471b-a7c7-61c53adcf32e" />
<img width="818" height="618" alt="image" src="https://github.com/user-attachments/assets/66652b9b-2868-4387-8902-db6615b50471" />

---

### `Step 7:` Fast Recovery Option

`Configure Fast Recovery Area (FRA) if required`

<img width="1331" height="787" alt="image" src="https://github.com/user-attachments/assets/4f9e5f31-e258-424d-aa2b-afb3e0292a87" />
<img width="832" height="632" alt="image" src="https://github.com/user-attachments/assets/1f13ba96-fef9-4c66-abd2-9144f0d54a9c" />

---

### `Step 8:` Network Configuration

`Select the required listener`

<img width="817" height="623" alt="image" src="https://github.com/user-attachments/assets/8da3b6be-464c-4840-b7cf-d8a07ce749ba" />

---

### `Step 9:` Data Vault Option

`Enable or disable Oracle Data Vault based on requirement`

<img width="817" height="627" alt="image" src="https://github.com/user-attachments/assets/23d95e86-a403-4426-8d91-ad9022d7481e" />

---

### `Step 10:` Configuration Option

<img width="820" height="630" alt="image" src="https://github.com/user-attachments/assets/2361d13f-a948-43a7-817a-cc90bc4d0fae" />
<img width="821" height="623" alt="image" src="https://github.com/user-attachments/assets/af5415e5-2754-4d09-8b1f-c614a8e12073" />

---

### `Step 11:` Management Options

<img width="822" height="632" alt="image" src="https://github.com/user-attachments/assets/c1b64d38-d1de-4564-b3ad-051022978b13" />

---

### `Step 12:` User Credentials

`Provide passwords for:`

* SYS
* SYSTEM
* PDB Admin User

<img width="981" height="632" alt="image" src="https://github.com/user-attachments/assets/c34edb00-9a0c-4bc2-9001-becf3c453e4d" />

---

### `Step 13:` Creation Option

`Select Create Database`

<img width="826" height="640" alt="image" src="https://github.com/user-attachments/assets/2c7d2074-f85f-4a55-a808-d45f142341be" />

---

### `Step 14:` Progress Page

`Database creation progress will be displayed`

<img width="826" height="625" alt="image" src="https://github.com/user-attachments/assets/18835288-b81e-4532-a064-046cde245520" />
<img width="827" height="630" alt="image" src="https://github.com/user-attachments/assets/08ae5bf7-0683-43c9-9a90-91bb38c94a6b" />

---

### `Step 15:` Finish

`Database creation completed successfully`

<img width="878" height="342" alt="image" src="https://github.com/user-attachments/assets/2c005d10-e4c0-44d3-912f-9875b9777e2e" />

---

### `Container Database created`

<img width="962" height="538" alt="image" src="https://github.com/user-attachments/assets/61dfe1d4-3d86-4477-bb77-98a7fed0a68b" />

---
