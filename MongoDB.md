# Setup
## Windows 
1. Download MongoDB Community Server from [here](https://www.mongodb.com/download-center/community)
2. Run the installer.
3. Add '\<install path\>\MongoDB\Server\4.0\bin' to the PATH environment variable.
4. Create a directory for storing the database files.
5. Run 'mongod --dbpath \<path from step 4\>' in a command line interface to start the MongoDB server.   

6. (In the code)make sure your `.env` has the following lines:
```
DB_CONNECTION=mongodb
DB_HOST=localhost
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_DATABASE=jasper
```