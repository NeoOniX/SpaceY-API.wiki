You can configure the Web API via the `config.js` file in your project.  
This file contains information about the route used for the request and the MongoDB database too.  

Here is an example configuration :
```js
module.exports = {
    // API
    api : {
        version: "1.0.0",   // Used in the routing, /api/<version>/
        port: 8080,         // Port the server will listen on
    },
    // Database
    database: {
        host: "<project>.mongodb.net",  // Mongo host
        user: "username",               // Connection informations
        password: "password",
        database: "database",
    }
}
```