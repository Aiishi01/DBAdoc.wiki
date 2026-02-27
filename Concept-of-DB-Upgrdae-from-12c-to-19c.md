## 1. What is DB Upgrade

DB Upgrade means moving an existing Oracle database to a newer Oracle version without changing the database type or OS.

`Example:`

Oracle 12c → 19c on same server & same OS

***

## 2. Why Upgrade from 12c to 19c

Oracle 19c is Long Term Support (LTS)

`Main reasons:`

* Oracle support available till 2030+
* Better performance
* Improved security
* Fewer bugs, stable release
* Required for cloud & future upgrades
* Avoid risk of unsupported DB

 > Oracle 12c support is already ended → risky for production

***

## 3. Upgrade vs Migration

`Upgrade`

* Same OS
* Same server
* Same database
* Only Oracle version changes
Example: 12c → 19c

`Migration`

* OS change (Linux → RHEL / Ubuntu)
* DB change (Oracle → PostgreSQL)
* Server change
* Storage change

***
## 4. Supported Upgrade Paths

`Direct upgrade allowed:`

12.1 / 12.2 → 19c

***

## 5. Upgrade Methods

`Method :` Auto Upgrade

* **Tool:** AutoUpgrade (autoupgrade.jar)
* Safer
* Faster
* Used in production

`Modes:`

* Analyze
* Fixups
* Deploy
* Upgrade

***

# Precheck , DB Upgrade & Post upgrade Steps

### **Install Oracle Database 12cR2 software and create a database named ZOHO under /u02.**

<img width="921" height="252" alt="image" src="https://github.com/user-attachments/assets/cb8083ae-5e82-4c34-8c2f-26fa23b7fe50" />

***

<img width="843" height="108" alt="image" src="https://github.com/user-attachments/assets/720366e2-7db4-45f6-bdf3-46c3495e959d" />

***
<img width="755" height="436" alt="image" src="https://github.com/user-attachments/assets/bbd671de-63bf-4441-9e9b-1b943b94d38d" />

***
