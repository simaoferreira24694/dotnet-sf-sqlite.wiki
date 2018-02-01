### How to activate/deactivate API logs

To activate the API logs, call the follow code:

`SFSQLite.ActivateLogs();`

- With this will be created a folder "**SFSQLiteLogs**" and daily log files with the name "**SFSQLiteLog_yyyyMMdd.log**".
- Will be logged SQLite queries and possible API exceptions.
- **If an API exception occurs, please submit an [issue](https://github.com/spaf94/SFSQLiteApi/issues/new/).**

To deactivate the API logs, call the follow code:

`SFSQLite.DeactivateLogs();`
