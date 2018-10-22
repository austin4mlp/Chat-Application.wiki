### Libraries and Services Used:
* Graphics Magick
* NPM
* NodeJS
* Grunt
* MongoDB

This project uses npm and grunt to setup the dependencies for this project. Before running the project, make sure you have installed the dependencies using npm and run grunt to minify the files for the project. 
i.e in cmd in directory 
```
npm install
```
You also must setup a environment which stores variables in a .env file inside the main server directory. Here is an example of the environment file. Please note that my project does not require read/write authorization for MongoDB.
```
DB_URI = mongodb://localhost:27017/dbName

SESSION_KEY = 3ncrypt3dk3y

REDIS_HOST = 127.0.0.1

REDIS_PORT = 6379

COOKIE_MAXAGE = 259200000

SECRET_KEY = 99AA22FE33RG43
```