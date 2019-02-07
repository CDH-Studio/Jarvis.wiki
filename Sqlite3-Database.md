# Setup
1. Download [the database file](https://github.com/TunaButter/jasper_db/blob/master/jasper_dev.db?raw=true) and place it under the `<App root directory>/database` folder.

2. Make sure your `.env` has the following lines:
```
DB_CONNECTION=sqlite
DB_DATABASE=jasper_dev
```

# Migration
* Run `adonis migration:run` to generate the tables. 
* Run `adonis migration:rollback` to purge the tables.

# Sqlite shell (Optional)
## Windows(64-bit)
1. Download [the binaries](https://sqlite.org/2018/sqlite-dll-win64-x64-3260000.zip) and [the command line tool](https://sqlite.org/2018/sqlite-tools-win32-x86-3260000.zip) and place them under `C:\Windows\System32`
2. Open a command line tool from the `<App root directory>/database` and run `sqlite3 jasper_dev.db`

### Sqlite3 commands reference: https://www.sitepoint.com/getting-started-sqlite3-basic-commands/