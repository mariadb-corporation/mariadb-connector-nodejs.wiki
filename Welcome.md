MariaDB node.js connector is 100% javascript and [mysql](https://www.npmjs.com/package/mysql) compatible driver, used to connect applications developed in Java to MariaDB and MySQL databases. MariaDB Connector/J is LGPL licensed.

## Install

Using npm : 
```script
npm install mariadb --save
```

## Getting started

Creating a connection, and execute a query
```script
const mariadb = require('mariadb');
const connection = mariadb.createConnection();

const res = await connection.query('SELECT ? as msg', ['Welcome !']);
console.log(res.rows[0].msg) // Welcome !
client.end()
```