### How to create a database and open connection

In your database manager class create a property of type SFSQLite:

![SFSQLiteObject](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/CreateDbOpenConn/00_SFSQLiteObject.PNG)

Now instantiate the object and as parameter set the database name. 

After this, call the method OpenConnection:

![OpenConn](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/CreateDbOpenConn/01_OpenConn.PNG)

The method OpenConnection will create the database file if not exists and open a connection to the database.
