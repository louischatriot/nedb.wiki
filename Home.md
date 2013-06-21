<img src="http://i.imgur.com/GdeQBmc.png" style="width: 25%; height: 25%; float: left;">

**Embedded persistent database for Node.js, in pure Javascript, with no dependency** (except npm
modules of course). The API is a subset of MongoDB's. You can use it as a persistent or an in-memory only datastore.

## Installation, tests
Module name on npm is `nedb`.
```javascript
npm install nedb --save   // Put latest version in your package.json

npm test   // You'll need the dev dependencies to test it
```

## API
It's a subset of MongoDB's API (the most used operations). The current API will not change, but I will add operations as they are needed. Summary of the API:  

* <a href="https://github.com/louischatriot/nedb/wiki/Creating-loading-the-database">Creating/loading a database</a>
* <a href="https://github.com/louischatriot/nedb/wiki/Inserting-documents">Inserting documents</a>
* <a href="https://github.com/louischatriot/nedb/wiki/Finding-documents">Finding documents</a>
* <a href="https://github.com/louischatriot/nedb/wiki/Updating-documents">Updating documents</a>
* <a href="https://github.com/louischatriot/nedb/wiki/Removing-documents">Removing documents</a>
* <a href="https://github.com/louischatriot/nedb/wiki/Indexing">Indexing</a>