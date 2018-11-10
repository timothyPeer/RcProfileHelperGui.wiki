The SQL Fetch statement generates a SQL statement which matches column-by-column the source table. CRUF is a short-cut acronym for Create/Update/Fetch.

An example fetch statement:

`_select DB_ID,NVTIMESTAMP,AREA,PAGE,LINE,PC_PRTNO,PC_PRTNBFLG,PC_PRTCSTFRM,PC_PRTMSDS,PC_PRT_LASTUPD,PC_PRTACTSTAT,PC_PRTACTDATE  from PC_PRTREC`

For eNVy Warehouse Suite table formats - each table contains a composite - "descriptor" for each row in the table. 

* **PLANT_CODE** - this field is a numeric field and is a user-configured unique numeric indicator for the database source.  Some OpenVMS applications configure multiple database environments - a plant code - for a given database schema. Database environments are differentiated on the OpenVMS system by the disk/directory directory specification in which they are stored. For MANMAN/OpenVMS eNVy SQL Warehouse Suite clients, the plant code is a numeric identifier for a database environment.  This field is useful if the multiple SQL databases are converted to an eNVy SQL environment and user applications would need to access a record across all schema SQL environments. 

* **NVTIMESTAMP** - Is a quadword timestamp in OpenVMS Rdb.  This timestamp records the precise system time when the record was inserted into the Rdb table. 

* **AREA/PAGE/LINE** This is the composite-internal database key for the row. The internal Codasyl DBMS key takes the form 1:2:3 where 1 is the storage area, 2 is the database page in the storage area and 3 is the line on the page, in the storage area. 

### Insert Statement - The insert statement is a transformed variant of the fetch statement. 

In the example below - the first field, DB_ID is a reserved word in SQL Server TSQL so, the field name was renamed. Note the insert uses ODBC Parameter Markers. 

`Insert into PC_PRTREC ( [PLANT_CODE],[NVTIMESTAMP],[AREA],[PAGE],[LINE],[PC_PRTNO],[PC_PRTNBFLG],[PC_PRTCSTFRM],[PC_PRTMSDS],[PC_PRT_LASTUPD],[PC_PRTACTSTAT],[PC_PRTACTDATE]) values ( ?,?,?,?,?,?,?,?,?,?,?,?)`


Update Statement: The update statement is formatted similar to the SQL Insert statement. Note ODBC Parameter Markers are used. Also, the DBKEY (AREA,PAGE,LINE) is the database table's unique composite key.

Example:
`Update PC_PRTREC set [PLANT_CODE]=?,[NVTIMESTAMP]=?,[AREA]=?,[PAGE]=?,[LINE]=?,[PC_PRTNO]=?,[PC_PRTNBFLG]=?,[PC_PRTCSTFRM]=?,[PC_PRTMSDS]=?,[PC_PRT_LASTUPD]=?,[PC_PRTACTSTAT]=?,[PC_PRTACTDATE]=? where area=? and page=? and line=?`


### Create Table Statement: 

`create table PC_PRTREC (  PLANT_CODE  SMALLINT , NVTIMESTAMP  DATETIME , AREA  SMALLINT , PAGE  INT , LINE  SMALLINT , PC_PRTNO  VARCHAR(18) , PC_PRTNBFLG  VARCHAR(2) , PC_PRTCSTFRM  VARCHAR(20) , PC_PRTMSDS  VARCHAR(10) , PC_PRT_LASTUPD  VARCHAR(23) , PC_PRTACTSTAT  VARCHAR(5) , PC_PRTACTDATE  INT )`