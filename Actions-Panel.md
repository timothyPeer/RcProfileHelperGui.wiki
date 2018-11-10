The actions panel contains QButton control which execute specific operations to create the Profile's C++ source code. 

* **Check** - Select the SQL text file from the Windows' disk/directory/folder. This option reads the file and parses the contents and loads the elements each table's field and properties such as data type and size into a QMultiHash collection. 

* **Generate** - All tables and respective fields are loaded into the QMultiHash collection, iterate through the collection and generate the C++ ".h/.cpp" files along with helper/enumerations used by the Replication application.  This step also creates the CRU[F]etch - note the syntax for the fetch SQL may be different from the insert/create table/update SQL syntax.

* **Commit** - Update the eNVy SQL Server "repository" database.