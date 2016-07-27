# Config

## connections.js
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

## models.js
```
connection: 'someMongodbServer',
```