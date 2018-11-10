This tab section contains pages of which contain information / properties about the source databases. 

1.  Source tab (page) - contains the fully qualified ODBC data source string to connect to the source database. For Oracle Rdb the DSN could look similar to this:

`DRIVER={Oracle RDB Driver};SERVER=192.168.201.97@generic@179152311@W;SERVER=192.168.201.97;UID=someuser;PWD=somepass;TLO=0;SVR=192.168.201.97;CLS=generic;DATABASE=attach 'filename nv$disk:[envy.100]prcdb';XPT=2=tcp/ip;CSO=1;`

2. Target tab (page) - contains the fully qualified ODBC data source string to connect to the source database. For Microsoft SQL Server the DSN could look similar to this:

`DRIVER=SQL Server;UID=someuser;PWD=somepass;APP=Replicator Console ;WSID=SCG1S006;DATABASE=prcdb100;SERVER=192.168.201.60`

3. Properties tab (page) - contains the properties which should be used when configuring/preparing a profile for replication. 
* **Description:** -  The user-descriptive information about the profile. 
* **Network Packet Size:** :  The size of the Network Packet to be configured by the ODBC HBC connection handle.  The network packet size could significantly improve performance of data transfers. 
* **Commit Throttle: ** : The throttle performs a commit every countof rows inserted.  The default value is 1000.
* **Drop Target** : The DDL operation which should be performed prior to every insert.  Supported operations are (drop, truncate and delete from).
* **Logging Level** : The default logging level to be used.  Support for Info/debug/trace/warn - critical messages are always logged.
* **Profile Enabled** - is this profile enabled.
* **AutoCommit Enabled** - Should an autocommit be performed after every insert. This should be deprecated as commit throttle of 0 should enable auto commit - I suppose this is a to-do opportunity.
* **Max Execution Threads** - The number of simultaneous threads to launch when processing a profile's list of tables. The Replication operation is performed as a multithreaded operation via a QThreadPool.
* `**Log File Name**` - The name of the log file that is updated for this replication profile operation. 


 