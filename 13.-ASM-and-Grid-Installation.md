# Oracle 19c Installation on Linux with ASM in Standalone database

### Overview

**This document describes the step-by-step installation of Oracle 19c on Oracle Linux 7.9 using ASM (Automatic Storage Management) for a standalone database.**
**Installation oracle Linux 7.9 (OLE7.9.iso)**

### `Steps`

1. Prerequisites
2. Configure Oracle ASM
3. Install Grid Software
4. Configure ASM Diskgroups
5. Install Oracle Software
6. DBCA Create Database on ASM

### 1. Prerequisites

**1.1 Install Required Packages**

`Login as root user` and install the required OS packages

```
yum install -y oracle-database-preinstall-19c
yum -y install oracleasm*
yum -y install kmod-oracleasm*
```
<img width="1600" height="693" alt="image" src="https://github.com/user-attachments/assets/7451740d-e672-428b-905e-6b0942e74fe8" />
<img width="1600" height="656" alt="image" src="https://github.com/user-attachments/assets/b4356adc-0d38-42a0-8ca8-b86993245606" />



**1.2 Create Required OS Groups**

as `root` create the required Oracle and ASM groups

```
groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin
```
<img width="778" height="173" alt="image" src="https://github.com/user-attachments/assets/b2c52203-7048-493a-9dcf-0ccdc70be4bb" />


**1.3 Add `asmdba` Group to Oracle User**
```
usermod -a -G asmdba oracle
```
<img width="671" height="27" alt="image" src="https://github.com/user-attachments/assets/628a37e2-1578-4f70-b1b5-9bd2f12121a2" />


**1.4 Create Grid User**

`Create the grid user` for Grid Infrastructure installation
```
useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid
```
<img width="1289" height="31" alt="image" src="https://github.com/user-attachments/assets/5967ee63-4d4b-458f-bd6a-4940b73558bd" />

**1.5 Set Passwords**

Set or change passwords for both `oracle` and `grid` users

```
passwd oracle
passwd grid
```

<img width="1068" height="112" alt="image" src="https://github.com/user-attachments/assets/925c64bd-e7ac-4f15-9d2d-1e303173c415" />


**1.6 Create Oracle Base Directories**

`Create directories for Oracle Database` installation.

```
mkdir -p /u01/app/oracle
mkdir -p /u01/app/oracle/product/19.3.0/dbhome_1
chwon -R oracle:oinstall /u01
```

<img width="962" height="177" alt="image" src="https://github.com/user-attachments/assets/711bd684-4cdc-4279-a15b-a31f134c4ff6" />

**1.7 Create Grid Infrastructure Directories**

`Create directories for Oracle Grid` Infrastructure.

```
mkdir –p  /u01/app/grid
mkdir –p  /u01/app/grid/product/19.3.0/grid_home
chown -R grid:oinstall  /u01/app/grid
chmod-R 775 /u01
```

<img width="945" height="123" alt="image" src="https://github.com/user-attachments/assets/92dac801-34cc-4101-a333-ebc035ceacdd" />

### 2. Configure Oracle ASM

**2.1 Initialize Oracle ASM**

Configure and initialize `Oracle ASM`

```
oracleasm configure -i
```
* Default user to own the driver interface []: `grid`
* Default group to own the driver interface []: `oinstall`
* Start Oracle ASM library driver on boot (y/n) [n]: `y`
* Scan for Oracle ASM disks on boot (y/n): `y`
* Writing Oracle ASM library driver configuration: `done`

<img width="917" height="376" alt="image" src="https://github.com/user-attachments/assets/6f08cc36-d397-4995-909e-cd0330dc0ec5" />

**2.2 Load ASM Kernel Modules**

`Load and verify` Oracle ASM kernel modules

```
oracleasm init
init 0
```

<img width="478" height="68" alt="image" src="https://github.com/user-attachments/assets/97883979-c3bd-47e6-8b41-f900047f5064" />

**2.3 Add Storage Disk**

`Add a 20 GB virtual hard disk` to the VM

<img width="973" height="1026" alt="image" src="https://github.com/user-attachments/assets/5e221c11-b28f-479e-b7ab-a188161ab2d2" />
<img width="992" height="666" alt="image" src="https://github.com/user-attachments/assets/2120a47a-abc5-497b-b294-d28b0660a8f9" />
<img width="962" height="797" alt="image" src="https://github.com/user-attachments/assets/bf142e37-0f1a-48d4-b666-271b1d91822b" />
<img width="985" height="817" alt="image" src="https://github.com/user-attachments/assets/bb5184fb-b6ed-477b-b622-3ab5862849d6" />
<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/0b07676b-e727-428d-99ef-a33bc3729539" />
<img width="977" height="816" alt="image" src="https://github.com/user-attachments/assets/af248255-81fa-42e2-b776-47781326fe22" />
<img width="976" height="652" alt="image" src="https://github.com/user-attachments/assets/95fa7abf-9c87-4010-846b-49111badc0b4" />
<img width="987" height="1017" alt="image" src="https://github.com/user-attachments/assets/67665034-2aba-4d81-bfd4-035dc6188a61" />

**2.4 Partition the Disk**

* `Start` the virtual machine
* Login as `root`
* `Identify the new disk` (/dev/sdb)
* `Create two partitions` on /dev/sdb

```
fdisk -l
```

<img width="712" height="883" alt="image" src="https://github.com/user-attachments/assets/08dfbbca-19e8-4520-a67b-b28448e028bf" />

**In the above output the/dev/sdb is not yet formatted. Let's create 2 partitions on sdb**

```
fdisk /dev/sdb
```
<img width="524" height="151" alt="image" src="https://github.com/user-attachments/assets/dbe02cbc-c113-4953-8425-2c82e533810b" />
<img width="933" height="746" alt="image" src="https://github.com/user-attachments/assets/efa7ea92-ce42-4c2e-90d1-e9030b00a40f" />


### 3. Create ASM Disks

`Create separate ASM disks for each partition`

```
oracleasm createdisk DATA1 /dev/sdb1
oracleasm createdisk FRA1 /dev/sdb2
```

<img width="888" height="343" alt="image" src="https://github.com/user-attachments/assets/e2452b67-0a0a-4f75-93d7-7aed73bb938f" />

`Verify ASM Disks`

```
oracleasm listdisks
```
<img width="793" height="215" alt="image" src="https://github.com/user-attachments/assets/3dae7168-8336-47e2-9643-41d078134817" />

### 4. Install Grid Infrastructure Software

**4.1 Configure Grid User Environment**

* `Login as grid user`
* Take a backup of .bash_profile
* Edit .bash_profile with required environment variables

```
su – grid
 cd $HOME
cp .bash_profile .bash_profile.orig
vi .bash_profile
```
<img width="566" height="157" alt="image" src="https://github.com/user-attachments/assets/0e5cb42c-eee3-4d1a-8fc6-584e054fb7b6" />


> `Paste below contents`

```
if [ -f ~/.bashrc ]; then
. ~/.bashrc
fi
ORACLE_SID=+ASM; export ORACLE_SID
ORACLE_BASE=/u01/app/grid; export ORACLE_BASE
ORACLE_HOME=/u01/app/grid/product/19.3.0/grid_home; export ORACLE_HOME
ORACLE_TERM=xterm; export ORACLE_TERM
JAVA_HOME=/usr/bin/java; export JAVA_HOME
TNS_ADMIN=$ORACLE_HOME/network/admin; export TNS_ADMIN

PATH=.:${JAVA_HOME}/bin:${PATH}:$HOME/bin:$ORACLE_HOME/bin
PATH=${PATH}:/usr/bin:/bin:/usr/local/bin
export PATH

umask 022

```
<img width="692" height="887" alt="image" src="https://github.com/user-attachments/assets/d4752b18-a2d3-4318-adf0-efd4d84a4e5a" />

> Save and source the profile, then verify environment variables

```
. .bash_profile
env|grep ORA

```

<img width="507" height="135" alt="image" src="https://github.com/user-attachments/assets/465badeb-61be-49a6-90df-21555d2ec96e" />

**4.2 Unzip Grid Software**

Login as `root user` and `unzip Oracle 19c Grid Infrastructure software` into the Grid home.
```
df -h
```
<img width="996" height="628" alt="image" src="https://github.com/user-attachments/assets/2828d3fe-ec22-4687-9f32-112db476ac14" />

> Unzip 19c grid software under grid home

```
cd /media/sf_Downloades
ll
unzip LINUX.X64_193000_grid_home.zip -d /u01/app/grid/product/19.0.0/grid_home
chown -R grid:oinstall grid
```
<img width="1352" height="652" alt="image" src="https://github.com/user-attachments/assets/8148140f-51a8-4b33-889c-0b6033ecfb60" />
<img width="637" height="56" alt="image" src="https://github.com/user-attachments/assets/c7969f3a-9d27-4690-8944-07128d04a72f" />


**4.3 Run Grid Installer**

`Step 1: Login as grid User`

```
cd  /u01/app/grid/product/19.0.0/grid_home
ls -lrt gridSetup.sh
./gridSetup.sh
```

<img width="662" height="393" alt="image" src="https://github.com/user-attachments/assets/2cbf5395-00b6-4ed8-8cd8-dc0377e8232f" />
<img width="565" height="42" alt="image" src="https://github.com/user-attachments/assets/aa9ca918-4164-4c23-9bf9-e160d36c5ae3" />

> Follow the GUI installer steps to complete Grid Infrastructure installation

`Step 2: Select Installation Option`

<img width="823" height="632" alt="image" src="https://github.com/user-attachments/assets/71a5de73-3524-48b9-b2eb-e3c204dd7613" />

`Step 3: Create ASM disk group`

<img width="831" height="626" alt="image" src="https://github.com/user-attachments/assets/7da6ab20-f77c-4331-b0ab-566c994a2f00" />

`Step 4: Select ASM Disk Group`

<img width="821" height="621" alt="image" src="https://github.com/user-attachments/assets/396ce288-4096-4197-be0c-09b2e3ebdd50" />

`Step 5: Specify ASM Password`

<img width="820" height="630" alt="image" src="https://github.com/user-attachments/assets/5259fc76-c675-4989-abc6-2e778bc7b7aa" />
<img width="822" height="627" alt="image" src="https://github.com/user-attachments/assets/569c5cf1-632e-4524-93fe-e7f352d3afcd" />

<img width="821" height="631" alt="image" src="https://github.com/user-attachments/assets/a5273722-e285-44a8-bc7c-e10c2b99993c" />
<img width="817" height="630" alt="image" src="https://github.com/user-attachments/assets/aa877277-0383-461d-8469-4bf1b4dcd71e" />
<img width="820" height="637" alt="image" src="https://github.com/user-attachments/assets/ee7af5e4-3814-44f0-8a9c-e89e344f61ce" />
<img width="823" height="628" alt="image" src="https://github.com/user-attachments/assets/fc4b7756-76c4-4165-9003-1281b05b3a0b" />
<img width="826" height="632" alt="image" src="https://github.com/user-attachments/assets/5acc045f-cb3f-4292-a958-00ebc1e16bfd" />
<img width="821" height="628" alt="image" src="https://github.com/user-attachments/assets/aaf93306-34c6-4246-8626-e9343404ee07" />
<img width="818" height="632" alt="image" src="https://github.com/user-attachments/assets/f3b91d7b-d4a8-4a76-b9ab-429d9c93f831" />
<img width="831" height="632" alt="image" src="https://github.com/user-attachments/assets/3b80c0d4-dbc5-418a-a6f2-f53535f41293" />
<img width="812" height="625" alt="image" src="https://github.com/user-attachments/assets/7f39b37e-6b29-42d1-b7c3-071486e187fe" />
<img width="1040" height="713" alt="image" src="https://github.com/user-attachments/assets/3244215f-3c02-4788-b1ba-dad5d5aceb63" />
<img width="1121" height="642" alt="image" src="https://github.com/user-attachments/assets/7e7f2097-925e-405a-aa19-30dc691998d0" />
<img width="822" height="632" alt="image" src="https://github.com/user-attachments/assets/5190340c-0f0f-4ef1-9ca3-52ecfaed9d7e" />

### Verify ASM

Login as grid:
```
asmcmd lsdg
```

> You should see:
```
DATA diskgroup mounted
```

**4.4 Configure ASM Diskgroups**

> During Grid installation, only one disk group (DATA) can be created.

`From Grid User`

Start ASM Configuration Assistant:
```
cd /u01/app/grid/product/19.0.0/grid_home/bin
asmca
```

<img width="923" height="113" alt="image" src="https://github.com/user-attachments/assets/f80665d3-aa8d-4098-975d-cf0195af0166" />

<img width="973" height="627" alt="image" src="https://github.com/user-attachments/assets/a20f1d44-6e31-42c1-be36-1adc9dd36a29" />
<img width="981" height="625" alt="image" src="https://github.com/user-attachments/assets/c097b7f7-4d2a-4551-b79b-87e19af30321" />
<img width="978" height="625" alt="image" src="https://github.com/user-attachments/assets/9cf3f382-c6d3-402a-a4d2-b7ac9254812f" />
<img width="965" height="617" alt="image" src="https://github.com/user-attachments/assets/791662b4-ea39-4c07-ae5f-182cb45c091a" />
<img width="972" height="616" alt="image" src="https://github.com/user-attachments/assets/9b52fa0f-0d37-4712-adaa-cf89f803b266" />


### 5. Install Oracle Database Software

**5.1 Configure Oracle User Environment**

Login as `oracle user`.

Edit .bash_profile and add required Oracle environment variables.

```
cd $HOME
cp .bash_profile .bash_profile.orig
vi .bash_profile
```
`**paste**`

```
if [ -f ~/.bashrc ]; then
. ~/.bashrc
fi
ORACLE_HOSTNAME=localhost.localdomain; export ORACLE_HOSTNAME
ORACLE_SID=orcl; export ORACLE_SID
ORACLE_UNQNAME=orcl; export ORACLE_UNQNAME
ORACLE_BASE=/u01/app/oracle; export ORACLE_BASE
ORACLE_HOME=/u01/app/oracle/product/19.3.0/dbhome_1; export ORACLE_HOME
ORACLE_TERM=xterm; export ORACLE_TERM

JAVA_HOME=/usr/bin/java; export JAVA_HOME
NLS_DATE_FORMAT="DD-MON-YYYY HH24:MI:SS"; export NLS_DATE_FORMAT
TNS_ADMIN=$ORACLE_HOME/network/admin; export TNS_ADMIN
PATH=.:${JAVA_HOME}/bin:${PATH}:$HOME/bin:$ORACLE_HOME/bin
PATH=${PATH}:/usr/bin:/bin:/usr/local/bin
export PATH

LD_LIBRARY_PATH=$ORACLE_HOME/lib
LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:$ORACLE_HOME/oracm/lib
LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/lib:/usr/lib:/usr/local/lib
export LD_LIBRARY_PATH

CLASSPATH=$ORACLE_HOME/JRE:$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib:$ORACLE_HOME/network/jlib
export CLASSPATH

TEMP=/tmp ;export TMP
TMPDIR=$tmp ; export TMPDIR

umask 022

```
`**Execute the profile:**`

```
. .bash_profile
Env |grep ORA
```
<img width="485" height="165" alt="image" src="https://github.com/user-attachments/assets/8dc9268c-1cfa-4b08-93b0-d9e0fc60809b" />

**5.2 Unzip Oracle Database Software**

`Login as root user` and unzip Oracle 19c database software into Oracle home

```
df -h
cd /media/sf_Downloades
ll
unzip unzip LINUX.X64_193000_database.zip -d /u01/app/oracle/product/19.0.0/dbhome_1
chown -R oracle:oinstall /u01/app/oracle
```

### 5.3 Run Oracle Installer

`Login as oracle user` and start the Oracle installer

```
cd /u01/app/oracle/product/19.0.0/dbhome_1
./runInstaller
```
<img width="1177" height="397" alt="image" src="https://github.com/user-attachments/assets/484fa2e4-5e47-4804-b73b-abcba8d43366" />
<img width="957" height="521" alt="image" src="https://github.com/user-attachments/assets/4613f568-0cc2-45e5-9cb0-edec17ea7918" />
<img width="845" height="642" alt="image" src="https://github.com/user-attachments/assets/fbe799d0-ff52-4f5d-aee5-cacb5dbf0ff7" />
