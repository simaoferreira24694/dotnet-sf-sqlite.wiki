### How to create a database and open connection

In your database manager class create a property of type SFSQLite:

`private SFSQLite DbTest { get; set; }`

Now instantiate the object and as parameter set the database name. 

After this, call the method OpenConnection:

`this.DbTest = new SFSQLite("TestDB");`

`this.DbTest.OpenConnection();`

The method OpenConnection will create the database file if not exists and open a connection to the database.
