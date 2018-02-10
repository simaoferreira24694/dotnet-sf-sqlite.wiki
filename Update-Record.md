To update a record in a table is necessary the creation of an object of the type of the table that we want to update and fill the object:

![CreateObject](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/UpdateRecord/00_CreateObject.PNG)

After this, call the follow code and pass as argument the created object:

![UpdateRow](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/UpdateRecord/01_UpdateRow.PNG)

This method have an optional parameter, that is a where clause, that can be used like the follow code:

![UpdateRow2](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/UpdateRecord/02_UpdateRow2.PNG)

In this examples, will be updated a record of the table Author:

![UpdatedRecord](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/UpdateRecord/03_UpdatedRecord.PNG)