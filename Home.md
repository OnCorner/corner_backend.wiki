# Getting Started

`git clone <ssh link>`

`git fetch` get all the branches

`git checkout dev`

`git checkout -b jae`

`sudo npm -g install sails `

`npm install`

`sails lift` make sure you see the boat.  This is your server, so leave this tab open and running.

then go through the mongo tutorials in `tutorials` file 

# Config

## config/connections.js
```
someMongodbServer: {
    adapter: 'sails-mongo',
    host: 'localhost',
    port: 27017,
    // user: 'username', //optional
    // password: 'password', //optional
    // database: 'your_mongo_db_name_here' //optional
  },
```

## config/models.js
```
connection: 'someMongodbServer',
```