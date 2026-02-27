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

<img width="1320" height="112" alt="image" src="https://github.com/user-attachments/assets/595fab37-81e8-458e-9fa0-61aa56145970" />

***

<img width="742" height="183" alt="image" src="https://github.com/user-attachments/assets/9195a4e8-60e6-4232-b466-e86e15dddefe" />


***
<img width="555" height="68" alt="image" src="https://github.com/user-attachments/assets/c9af3321-a576-415a-8232-6d1ba91ee092" />

***
<img width="503" height="112" alt="image" src="https://github.com/user-attachments/assets/ef829a73-e819-41ab-a289-6a5c1674b960" />

***
<img width="543" height="210" alt="image" src="https://github.com/user-attachments/assets/46394118-2a5d-4ebc-af54-feb95cf9a795" />

***
<img width="247" height="72" alt="image" src="https://github.com/user-attachments/assets/36bcde84-141e-49a2-bc61-76847c885ca7" />

***
<img width="267" height="170" alt="image" src="https://github.com/user-attachments/assets/d2a8228a-cd4e-4329-8d3f-c35e2f536bd7" />

***

<img width="475" height="227" alt="image" src="https://github.com/user-attachments/assets/e9439dd3-7821-4db2-9210-6e0f3b3942c7" />

***
<img width="377" height="158" alt="image" src="https://github.com/user-attachments/assets/7fcd74c2-ead8-494b-836b-18c2c183c42c" />

***
<img width="383" height="232" alt="image" src="https://github.com/user-attachments/assets/74bb418d-ca2e-40a9-85d8-5e6622a62454" />

***
<img width="506" height="210" alt="image" src="https://github.com/user-attachments/assets/c5e82696-8b3e-49f3-8021-aac32f282cf9" />

***
<img width="357" height="81" alt="image" src="https://github.com/user-attachments/assets/4b90f4df-1c9a-446f-a8a5-4f6065dea6da" />

***
<img width="657" height="670" alt="image" src="https://github.com/user-attachments/assets/d22f0bbb-b31d-463d-9552-44a28053d1c7" />

***
<img width="676" height="647" alt="image" src="https://github.com/user-attachments/assets/12169d88-ba2b-4c03-8d3a-1366cdce4b18" />

***
<img width="565" height="157" alt="image" src="https://github.com/user-attachments/assets/196c40f4-9b0d-4ba8-88aa-714a1ca77341" />

***
<img width="421" height="157" alt="image" src="https://github.com/user-attachments/assets/1bcf706f-0665-4eba-851c-2fd0d6596b06" />

***
<img width="542" height="163" alt="image" src="https://github.com/user-attachments/assets/a3df5e7a-876d-43fb-934c-b0fb369ed83f" />

***
<img width="453" height="376" alt="image" src="https://github.com/user-attachments/assets/639d9dd9-dd59-4b3e-91b8-cad2492f8c40" />

***
<img width="432" height="105" alt="image" src="https://github.com/user-attachments/assets/a7d95a14-f3e6-4a42-89e5-b171f636bee6" />

***
<img width="505" height="100" alt="image" src="https://github.com/user-attachments/assets/ac48fba8-9c75-4ba1-a6e5-10d6a8239abe" />

***
<img width="1563" height="88" alt="image" src="https://github.com/user-attachments/assets/49c5fb5a-da18-4694-bf81-1a0da3f52265" />

***
<img width="718" height="117" alt="image" src="https://github.com/user-attachments/assets/e3b71870-72da-40ae-869c-10540ab90715" />

***
<img width="715" height="748" alt="image" src="https://github.com/user-attachments/assets/1dc6df09-02f0-4761-ade8-c1841849b94d" />

***
<img width="1600" height="104" alt="image" src="https://github.com/user-attachments/assets/20087ab4-fb22-4eb5-8903-a293073d5778" />

***
<img width="1600" height="394" alt="image" src="https://github.com/user-attachments/assets/35d47060-d35d-426b-8f51-bae229032480" />

***
<img width="1307" height="731" alt="image" src="https://github.com/user-attachments/assets/c5a8036b-d6ce-44fe-a261-98d1ad44da3b" />

***
<img width="807" height="507" alt="image" src="https://github.com/user-attachments/assets/2af4ebdf-5761-4449-93f2-8f62f0899029" />

***
<img width="756" height="472" alt="image" src="https://github.com/user-attachments/assets/30b8a410-f02a-49b5-ac60-df2af195cae2" />

***
<img width="598" height="357" alt="image" src="https://github.com/user-attachments/assets/b6ece332-c3ad-4d47-b8ec-752e8ba72fd4" />

***
<img width="747" height="613" alt="image" src="https://github.com/user-attachments/assets/778a7c56-378d-4613-87bf-d51fbb96c184" />

***
<img width="807" height="330" alt="image" src="https://github.com/user-attachments/assets/76160b4a-a0dd-4d08-9328-6f08f92195fe" />

***
<img width="765" height="470" alt="image" src="https://github.com/user-attachments/assets/e59badb1-4326-4917-ad06-b600c3dc6874" />

***
<img width="707" height="707" alt="image" src="https://github.com/user-attachments/assets/2cfac9a0-cb28-42d3-941d-8a0ab8e6af75" />

***
<img width="566" height="622" alt="image" src="https://github.com/user-attachments/assets/b843f2f6-836f-4b81-9995-c08b6c9d6a8c" />

***
<img width="386" height="198" alt="image" src="https://github.com/user-attachments/assets/f68b7713-4dd2-4116-a1bd-68ec6c2740cf" />

***
<img width="421" height="131" alt="image" src="https://github.com/user-attachments/assets/13dfb73e-10ea-4ee5-8bbd-8d29546a3b0c" />

***
<img width="572" height="221" alt="image" src="https://github.com/user-attachments/assets/bc65dd70-16e5-4290-9d44-a80c6907fed8" />

***
<img width="602" height="481" alt="image" src="https://github.com/user-attachments/assets/3270d275-d566-4fe5-89e1-0a0ea614c8da" />

***
<img width="953" height="287" alt="image" src="https://github.com/user-attachments/assets/5ee1a06f-8666-4c4c-8488-3e1acbcf1e51" />

***
<img width="606" height="97" alt="image" src="https://github.com/user-attachments/assets/43694c07-7bc5-424e-92fd-677b24ab13c7" />

***
<img width="421" height="86" alt="image" src="https://github.com/user-attachments/assets/2e393575-8577-4e3b-89cb-6d0cfbccece9" />

***
<img width="802" height="162" alt="image" src="https://github.com/user-attachments/assets/a3dd065c-1801-4283-a35d-8dbb40dcf82c" />

***
<img width="626" height="76" alt="image" src="https://github.com/user-attachments/assets/941e7b01-c316-415e-abf7-eb4f2c181d77" />

***
<img width="495" height="317" alt="image" src="https://github.com/user-attachments/assets/565c54b9-7252-4fb0-8a63-303d589b6a5a" />

***
<img width="726" height="158" alt="image" src="https://github.com/user-attachments/assets/e9a9d14a-6fb3-47fa-a70b-06c3ca75d7e8" />
