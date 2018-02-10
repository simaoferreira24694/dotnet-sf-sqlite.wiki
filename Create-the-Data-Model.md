### Create the Data Model

To be possible the creation of tables, is necessary a data model like the follow example:

![Author](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/DataModel/00_Author.PNG)

![Book](https://github.com/spaf94/SFSQLiteApi/blob/master/Archives/Images/DataModel/01_Book.PNG)

The API have two important properties attributes:
- **TableColumn**: We should mark the properties that are table columns with this attribute
- **TableKey**: We should mark the properties that are table keys with this attribute

**Note:** The properties that are not marked with the attribute TableColumn will not be take in account in the table creation and in the sql queries and commands.
