To insert a new record in a table is necessary the creation of an object of the type of the table that we want to insert and fill the object:

`Author author = new Author();`

`author.AuthorId = 1;`

`author.BirthDate = new DateTime(1970,3,3);`

`author.Name = "John Adams";`

After this, call the follow code and pass as argument the created object:

`this.DbTest.InsertRow(author);`

In this example, will be inserted a new record in the table Author:

![InsertRegister](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/InsertRegister.PNG)