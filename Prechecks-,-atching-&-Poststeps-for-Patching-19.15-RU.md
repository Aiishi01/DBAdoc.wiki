## Step 1. Download Software

Download Patch and OPatch from My Oracle Support

* `Patch:` p37952354_190000_Linux-ARM-64.zip
* `OPatch:` p6880880_190000_LINUX.zip

***

## Step 2. Check Existing OPatch Version
```
cd $ORACLE_HOME/OPatch
ls -ltrh
./opatch version
./opatch lsinventory
```
<img width="440" height="103" alt="image" src="https://github.com/user-attachments/assets/6c088926-776d-4e15-9b7c-5b78a41155a5" />

***
<img width="1241" height="443" alt="image" src="https://github.com/user-attachments/assets/9490b853-6935-4485-807e-cfe10632b8f6" />

***
## Step 3. Backup Existing OPatch

Take a backup of the current OPatch directory under `$ORACLE_HOME`
```
cd ..
pwd
ls -ltrh | grep OPatch
mv OPatch bkp_OPatch
ls -ltrh | grep OPatch
```

<img width="582" height="226" alt="image" src="https://github.com/user-attachments/assets/2fba39ee-3547-47e3-8da1-f816879a241d" />

***
## Step 4. Unzip Patch Software

<img width="708" height="292" alt="image" src="https://github.com/user-attachments/assets/ea900770-44fa-42bd-841f-0fae66badcbb" />

***
<img width="791" height="56" alt="image" src="https://github.com/user-attachments/assets/eec60768-8a3e-41f9-94e1-c25ef71d8f8d" />

***

<img width="812" height="66" alt="image" src="https://github.com/user-attachments/assets/7d62214b-6f55-4182-bea3-6c8147766278" />

## Step 5. Prepare for OPatch Upgrade

Validate extracted directories and patch structure

<img width="531" height="162" alt="image" src="https://github.com/user-attachments/assets/eb81be37-533a-41ae-8120-d23d742c3fd2" />

***

## Step 6. Unzip New OPatch Utility

<img width="1088" height="47" alt="image" src="https://github.com/user-attachments/assets/0fff3d30-3735-4238-a7e4-c4cebf5495dc" />

***
Validate extracted directories

<img width="546" height="87" alt="image" src="https://github.com/user-attachments/assets/63d0b05a-6b3d-472d-9869-50ffc77d37e0" />


***

## Step 7. Verify Ownership

Ensure OPatch ownership is `oracle:oinstall`

<img width="677" height="63" alt="image" src="https://github.com/user-attachments/assets/b8f89fe0-46d0-4f11-9ffa-ec9bd9d0063b" />

***
<img width="547" height="82" alt="image" src="https://github.com/user-attachments/assets/a9386733-dc05-42f1-a230-11bcc4c5749c" />

***

## Step 8. Validate OPatch

<img width="418" height="106" alt="image" src="https://github.com/user-attachments/assets/818276b9-7225-4b3f-80df-43f07aeb7572" />

***
<img width="672" height="206" alt="image" src="https://github.com/user-attachments/assets/106de546-c8ad-434c-ae73-aefd0f2621c8" />
<img width="612" height="191" alt="image" src="https://github.com/user-attachments/assets/4912ffd6-a31d-46ec-b330-6c394e7f0295" />
<img width="601" height="157" alt="image" src="https://github.com/user-attachments/assets/0b48f79c-a997-4e94-a4d9-6a38d8890df7" />

***

## Step 9. Run Prerequisite Conflict Checks

<img width="1226" height="357" alt="image" src="https://github.com/user-attachments/assets/242fd1b0-5c0d-4bca-b0ba-0229b53ce5fe" />
<img width="1210" height="355" alt="image" src="https://github.com/user-attachments/assets/267bbe37-90ab-4c73-b7cd-522f315c5308" />

***

## Step 10. Perform System Space Check

1. Create patch list file:
```
vi /tmp/patch_list_dbhome.txt
```
<img width="492" height="47" alt="image" src="https://github.com/user-attachments/assets/fa0a9744-004c-4aa8-9f88-732d12591e9f" />

***

<img width="505" height="788" alt="image" src="https://github.com/user-attachments/assets/b7f0ceb6-923c-4ddf-8955-69e67d9d7d09" />

***
2. Execute space check:
```
$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt
```
<img width="1042" height="432" alt="image" src="https://github.com/user-attachments/assets/1ef11962-81d8-4daa-9de1-e64fa1963abd" />

***

## Step 11. Shutdown Database and Listener

```
srvctl stop database -d prod
lsnrctl stop
```
<img width="496" height="96" alt="image" src="https://github.com/user-attachments/assets/bae79554-a185-4d6c-a0ca-bc310f2a3973" />

***

<img width="683" height="177" alt="image" src="https://github.com/user-attachments/assets/657b6f84-069b-43fa-8fd7-2f5727d4be6a" />

***

<img width="648" height="107" alt="image" src="https://github.com/user-attachments/assets/b6a05a83-90e0-468c-94fc-7dc934e59799" />

***

## Step 12. Apply Patches

`First sub-patch`

```
$ORACLE_HOME/OPatch/opatch apply /u04/33859214/33803476/33815596
```

***

`Second sub-patch`

```
$ORACLE_HOME/OPatch/opatch apply /u01/33859214/33803476/33806152
```

<img width="1011" height="290" alt="image" src="https://github.com/user-attachments/assets/462c69e0-64cf-4e51-bd54-ec7ca8fdbb79" />

***

<img width="812" height="216" alt="image" src="https://github.com/user-attachments/assets/1990ba88-b3fd-4bc4-a771-882e7486c367" />

***

<img width="1600" height="388" alt="image" src="https://github.com/user-attachments/assets/45c3abd3-f7db-404b-92df-bcade21a31b4" />

***

<img width="1025" height="271" alt="image" src="https://github.com/user-attachments/assets/b8ea2d5c-fb26-4954-8a69-ba5475d7054d" />

***

`Verify:`

```
$ORACLE_HOME/OPatch/opatch lsinventory | grep -i desc
```
<img width="705" height="98" alt="image" src="https://github.com/user-attachments/assets/fde6b9eb-e501-44bf-806d-13f344ce47b0" />


***
## Step 13. Start Database and Listener
```
srvctl start database -d prod
srvctl status database -d prod
```
<img width="522" height="115" alt="image" src="https://github.com/user-attachments/assets/eee6c613-0cd6-4b63-ae96-1cb7ead7d765" />

***
```
lsnrctl start listener
```
<img width="812" height="512" alt="image" src="https://github.com/user-attachments/assets/e9cd1f2b-7b3f-4f4a-bf24-8edbc975e4ce" />

***

## Step 14. Run Datapatch (Verbose)
```
.oraenv

SELECT patch_id, patch_type, action, action_time,
       source_version, target_version, description
FROM dba_registry_sqlpatch
ORDER BY action_time;

./datapatch -verbose
```
<img width="696" height="461" alt="image" src="https://github.com/user-attachments/assets/1b608afb-89a6-467a-93b6-b7ba78cabe67" />

***
<img width="605" height="326" alt="image" src="https://github.com/user-attachments/assets/afeb8ac9-3b9e-4630-badd-d973bf184cce" />

***
<img width="1132" height="642" alt="image" src="https://github.com/user-attachments/assets/5909acdf-4394-4ac8-925f-63730e152eda" />

***

## Step 15. Recompile Invalid Objects
```
sqlplus / as sysdba
@?/rdbms/admin/utlrp.sql
```
<img width="603" height="698" alt="image" src="https://github.com/user-attachments/assets/a3dcd3de-06f9-442a-b7d5-422d8beb53bf" />

***

<img width="556" height="695" alt="image" src="https://github.com/user-attachments/assets/8d352916-68cc-4082-9b3c-f8f0b74cd9f3" />

***
## Step 16. Final Validation
```
SELECT patch_id, patch_type, action, action_time,
       source_version, target_version, description
FROM dba_registry_sqlpatch
ORDER BY action_time;
```
<img width="1600" height="673" alt="image" src="https://github.com/user-attachments/assets/efd7271d-e30b-482a-82e3-2d78d69a5472" />

***
