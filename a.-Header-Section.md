This section consists of the top most area of the dialog.  This section is composed of two QLabel/QEditLine objects.  

**Profile Name:**   Every replication operation is performed via an association between two  data sources - a source (from) database and a target (to) database.  The association is linked using the profile name created by this application. By default, the QEditLine object is edit enabled. 

The default data source name - "prced100" is a composite name using the following file and database syntax of the databases operated in this associated profile. 

  `OpenVMS: _ddcu:[manman.mandb100]prcdb.roo  -- The original Oracle Codasyl DBMS database`
           `NV$DISK:[envy.100]prcdb.rdb -- the eNVy converted Oracle Rdb (SQL) Database`
           `prcdb100  -- the Microsoft SQL Server database.`

The naming convention used for the profile name is intended to associate the replication source and target, and document the locations of the OpenVMS databases related/used by the replication profile.

**Copy Profile Name:** 

Presumably, an existing profile exists for prcdb100 databases.  The Copy Profile Name, creates a new replication for an identical schema (example above - _ddcuL[manman.mandb999]prcdb.roo / nv$disk:[envy.999]prcdb.rdb).  All objects and property settings created for prcdb100 are copied to a new profile named prcdb999.

Copyright (C) 2018, Timothy Peer - All Rights Reserved - Worldwide.