## Listener and TNS

### Oracle Database Connectivity Concept

Connectivity = How a client system communicates with the Oracle database server over a network.

* Managed by two key components:
    * Listener → Works on the server side.
    * TNS (Transparent Network Substrate) → Works on the client side.

Together, they ensure secure, verified connections between users and the database.

### 1. Listener

 > What is a Listener?

 *   A background process running on the database server.
 *   It listens for incoming client connection requests.
 *   After verifying the request, it creates a dedicated server process for the user.
 *   Once connection is established, the client communicates directly with the server process.

 > Listener Configuration File

Location of Listener File ~
```
$ORACLE_HOME/network/admin/listener.ora
```
* Contains:
    * Server IP Address
    * Database SID or Service Name
    * port Number (default: 1521)
    * ORACLE_HOME and ORACLE_BASE paths

Example:
```
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.200)(PORT = 1521))
    )
  )
```

>  Ways to Configure the Listener

  1. Manually
     Edit the listener.ora file directly.
  2. Using Tools
     Net Manager (netmgr)

Net Configuration Assistant (netca)

 
> Steps to Configure Using netmgr

1. Set Oracle environment:
```
. oraenv
```
(Select SID, e.g., prod)


2. Run:
```
netmgr
```

* Inside Net Manager:

    * Listener name → LISTENER
    * Host/IP → 192.168.1.200
    * Database → prod
    * Port → 1521
    * SID → prod

Save the configuration → updates *listener.ora* file.

* Listener Control Commands
   * lsnrctl start <listener_name>    → Start the listener
   * lsnrctl stop <listener_name>     → Stop the listener
   * lsnrctl status <listener_name>   → Check status
   * lsnrctl reload <listener_name>   → Reload config
   * lsnrctl services <listener_name> → Show registered services

If environment is already set using *. oraenv* simply type:

```
lsnrctl
```
to open the listener prompt.

>  Checking Listener Process from OS
```
ps -ef | grep tns
ps -ef | grep inherit
```

### 2. TNS (Transparent Network Substrate)

 >  What is TNS?

  * Defines how a client connects to the Oracle database.
  * Uses tnsnames.ora file (stores network aliases and connection info).

 >  TNS Configuration File

Location of tnsnames.ora
```
$ORACLE_HOME/network/admin/tnsnames.ora
```

Example Entry:
```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.220)(PORT = 1526))
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )
```
> Configure TNS Using netmgr

1. Set environment:
```
. oraenv
```

2. Run:
```
netmgr
```
3. Add a new service name:

   * TNS Name: orcl
   * Host/IP: 192.168.1.220
   * Port: 1526
   * Service Name: orcl

4. Save configuration → updates *tnsnames.ora* file.

 > Test TNS Connection

```
tnsping orcl
```
Displays connection status and response time if successful.


### 3. How a Database Connection is Established

> Step 1 – Client Request

The client starts the connection using SQL*Plus or another tool.

Example command:
```
sqlplus username/password@orcl
```
This tells Oracle to connect to the database alias “orcl”.

>  Step 2 – TNS Resolution

* Oracle looks inside the tnsnames.ora file for the alias orcl.
* It finds the Host (IP address), Port number, and Service Name of the database server.
* This tells the client where to connect.

>  Step 3 – Listener Verification

* The Listener (running on the database server) receives the request on the given IP and Port.
* It checks whether the Service Name or SID matches a valid database.
* If valid → connection request is accepted.

>  Step 4 – Server Process Creation

* The Listener starts (spawns) a dedicated server process for the client.
* A PGA (Program Global Area) is allocated to store session-related data.
* After this, the Listener hands over the connection to the new server process.

>  Step 5 – User Authentication

* The server process checks the username and password in the Data Dictionary.
* If the credentials are correct → the user is authenticated.

>  Step 6 – Session Creation

* Once authentication succeeds:
* A new Session ID (SID) is created.
* The user gets access to the SQL prompt.
* Now the client is successfully connected and can run SQL commands.
