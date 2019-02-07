# Setup
1. Download [the database file](https://github.com/TunaButter/jasper_db/blob/master/jasper_dev.db?raw=true) and place it under the `/database` folder.

2. Make sure your `.env` has the following lines:
```
DB_CONNECTION=sqlite
DB_DATABASE=jasper_dev
```

# Migration
* Run `adonis migration:run` to generate the tables. 
* Run `adonis migration:rollback` to purge the tables.