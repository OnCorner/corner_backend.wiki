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