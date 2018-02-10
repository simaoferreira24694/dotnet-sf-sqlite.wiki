To update a record in a table is necessary the creation of an object of the type of the table that we want to update and fill the object:

`Author author = new Author();`

`author.AuthorId = 1;`

`author.BirthDate = new DateTime(1975,5,5);`

`author.Name = "John Adams Updated";`

After this, call the follow code and pass as argument the created object:

`this.DbTest.UpdateRow(author);`

This method have an optional parameter, that is a where clause, that can be used like the follow code:

`string where = "AuthorId = 1";`

`this.DbTest.UpdateRow(author, where);`

In this examples, will be updated a record of the table Author:
![UpdateRecord](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/UpdateRecord.PNG)