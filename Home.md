Welcome to the RcProfileHelperGui wiki!

The RcProfileHelper/Generator application is an application which generates well formed C++ (Qt Framework Syntax) source code generated after parsing an Oracle Rdb Extract SQL file. 

The application reads the SQL file from a Windows directory, parses the table elements, generates - writes the C++ .H and .CPP source files to match the Oracle Rdb Schema. 

The tool is dependent on the following technologies and libraries:

* Microsoft Windows 
* Microsoft ODBC Library 3.0 and above.
* NVLibQ - An eNVy Systems Class library for ODBC  3.0
* Qt Framework.  This application was written on QT 5.4 and recently compiled on 5.11.
* Visual Studio 2015.  This application was written on Visual Studio 2012 and recently compiled on 5.11.

The development time to implement subsequent schemas requires just a few minutes to run the app, generate the source and, compile link in SQL Server.  The classes are loaded into the NVLibQ library as an external source.

The Replication tool utilizes ODBC Column-wise "static" binding to the associated Rdb schema template. 
As such, data replication performance is actually quite good.