## Feature requirements for DB platform

### Must haves

* ability to add new columns at any point (strongly suggests NoSQL)
* good JSON support
* authentication 
* permissions (i.e., authorization)
* Python bindings actively under development

### Preferred

* ability to sync local <-> master
* web interface with CRUD operations
* git-like history (i.e. easy to roll back or diff commit1...commit2)
* ability to preview changes before syncing (I (james) think this is a must have, or at least to build the tooling to show this before updating the DB)

### Open questions

* REST API layer for CRUD operations? Or done through direct DB connections (via scripts and web client)?

## Software packages

### Databases

* [RethinkDB](https://rethinkdb.com/) --- 
  * _NoSQL database_
  * robust, awesome api, friendly query language
  * backup / restore exists
  * doesn't sync, but [thinker](https://github.com/internalfx/thinker) adds sync functionality to rethink
  * [Provides database- and table-level permissions](https://rethinkdb.com/docs/permissions-and-accounts/)
  * [Officially-supported Python bindings](https://www.rethinkdb.com/docs/guide/python/)
  * [nice guide to implementing a REST API with Rethink + Express](https://medium.com/@brucelim/creating-a-rest-api-with-rethinkdb-nodejs-express-81ed12f01e59)
* [CouchDB](http://couchdb.apache.org/)
  * _NoSQL database_
  * main feature is sync, probably the most mature platform with sync
  * [built-in web interface (fauxton)](http://couchdb.apache.org/fauxton-visual-guide/)
  * SQL-style declarative API
  * No well-maintained Python bindings
  * [Limited control over permissions](http://docs.couchdb.org/en/2.1.0/intro/security.html#authorization): Supports authorization classes for "members" and "admins" both of which allow read/write on any document in the database
* [MongoDB](https://docs.mongodb.com/)
  * _NoSQL database_
  * SQL-style declarative API
  * sync by dump/import or by [cloning](https://docs.mongodb.com/manual/reference/command/clone/#dbcmd.clone)
  * web interfaces through community projects like [mongo-express](https://github.com/mongo-express/mongo-express)
  * [built-in Python bindings (PyMongo)](http://api.mongodb.com/python/current/tutorial.html)
  * [Database- and collection-level permissions](https://docs.mongodb.com/manual/core/collection-level-access-control/) implemented through user roles with ability to restrict users to specific set of commands on a specific collection
  * [Document validation](https://docs.mongodb.com/manual/core/document-validation/) to enforce a minimal schema
* [Dat](https://datproject.org/) --- _distributed datastore_, does distributed sync really well, low-level (HTTP rather than HTML)
* [noms](https://github.com/attic-labs/noms/) --- _distributed database_, higher level than dat, deals with structured data, syncs database base instances, importantly, query system has not yet been built / is experimental
* [gun](https://github.com/amark/gun) --- _distributed database_, similar in spirit to noms, great looking API
* [datomic](http://www.datomic.com/) --- _distributed, transactional, immutable, queryable_, Would run on DynamoDB. Written in Clojure. Datalog query language (may be a steep learning curve). Git like history. Free for open source, else $5000/year. Flexible schema. Probably too advanced for us.
* chado

### Backend / API

* [Eve](https://github.com/pyeve/eve) --- Python REST API framework

### Other useful pieces

* [Passport](http://passportjs.org/) --- really nice looking library for managing authentication
* [Horizon](https://github.com/rethinkdb/horizon) --- _JavaScript backend_, access RethinkDB database from the browser, manages sessions, auth, React-friendly