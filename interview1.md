# Interview 1 --- Database & Backend Fundamentals

This guide covers four interview topics with explanations, examples,
comparisons, and short answers.

------------------------------------------------------------------------

## 1. ORM vs ODM

### ORM: Object-Relational Mapping

An **ORM** lets application code interact with a relational database
through models and objects instead of manually writing SQL for every
operation. Relational databases organize data into tables, rows, and
columns. An ORM maps application models to those tables and
relationships.

Common ORM tools: Prisma, Sequelize, TypeORM, Django ORM, SQLAlchemy,
Hibernate.

**Example: PostgreSQL table**

    id name       email
  ---- ---------- ----------------------
     1 Abdullah   abdullah@example.com
     2 Rahim      rahim@example.com

SQL:

``` sql
SELECT * FROM users;
```

Prisma:

``` typescript
const users = await prisma.user.findMany();
console.log(users);
```

Create a record:

``` typescript
const user = await prisma.user.create({
  data: {
    name: "Abdullah",
    email: "abdullah@example.com"
  }
});
```

The ORM translates model operations into database queries and maps
returned rows into application objects.

### ODM: Object-Document Mapping

An **ODM** lets application code interact with a document database
through application models and objects. MongoDB stores documents in BSON
format (a binary JSON-like representation). An ODM maps those documents
to application models and provides APIs to query, validate, and
manipulate them.

A common Node.js ODM for MongoDB is **Mongoose**.

MongoDB document:

``` javascript
{
  _id: ObjectId("..."),
  name: "Abdullah",
  email: "abdullah@example.com",
  skills: ["JavaScript", "Node.js", "PostgreSQL"]
}
```

MongoDB Node.js driver:

``` javascript
const users = await db.collection("users").find({}).toArray();
```

Mongoose:

``` javascript
const users = await User.find();
console.log(users);
```

Mongoose model:

``` javascript
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  skills: [String]
});

const User = mongoose.model("User", userSchema);
```

### ORM vs ODM comparison

  -----------------------------------------------------------------------
  Topic                   ORM                     ODM
  ----------------------- ----------------------- -----------------------
  Full form               Object-Relational       Object-Document Mapping
                          Mapping                 

  Commonly used with      Relational databases    Document databases

  Data model              Tables, rows, columns   Collections and
                                                  documents

  Mapping                 Objects to relational   Objects to documents
                          tables                  

  Relationships           Foreign keys, joins,    References and/or
                          relational mappings     embedded documents

  Examples                Prisma, Sequelize,      Mongoose
                          Django ORM, Hibernate   

  Databases               PostgreSQL, MySQL,      MongoDB
                          SQLite                  
  -----------------------------------------------------------------------

**Important:** An ORM or ODM is not a database. It is an
application-side abstraction/tooling layer.

-   PostgreSQL = database; Prisma = ORM.
-   MongoDB = database; Mongoose = ODM.

**Interview answer:** An ORM maps application objects to relational
database tables, while an ODM maps application objects to documents in a
document database. Prisma and Django ORM are ORM examples; Mongoose is a
common ODM for MongoDB.

------------------------------------------------------------------------

## 2. Redis uses data structures. Does MongoDB also use data structures?

**Yes, but Redis and MongoDB organize and expose data differently.**

A data structure is a way of organizing and storing data so it can be
accessed and modified.

### How Redis stores data

Redis is an **in-memory data structure store**. It supports:

-   Strings
-   Lists
-   Sets
-   Sorted sets
-   Hashes
-   Streams
-   Bitmaps and bitfields
-   Geospatial indexes

Redis is often called a key-value store because values are accessed by
keys. But a value can be more than a simple string: it can be a list,
set, hash, sorted set, stream, or another supported type.

**String:**

``` redis
SET username "Abdullah"
GET username
```

Conceptually:

``` text
Key:   username
Value: "Abdullah"
```

**List:**

``` redis
LPUSH recent_users "Abdullah"
LPUSH recent_users "Rahim"
LRANGE recent_users 0 -1
```

A list stores an ordered sequence of values.

**Set:**

``` redis
SADD skills "JavaScript" "Node.js" "Python"
SMEMBERS skills
```

A set stores unique members.

**Hash:**

``` redis
HSET user:1 name "Abdullah" email "abdullah@example.com"
HGETALL user:1
```

A hash stores field-value pairs, useful for object-like records.

### How MongoDB stores data

MongoDB is a **document-oriented NoSQL database**. It stores BSON
documents inside collections.

-   Database contains collections.
-   Collection contains documents.
-   Document contains fields and values.

Example:

``` javascript
{
  _id: ObjectId("..."),
  name: "Abdullah",
  age: 25,
  skills: ["JavaScript", "Node.js", "Python"],
  address: {
    city: "Chattogram",
    country: "Bangladesh"
  }
}
```

This document contains: - String: `"Abdullah"` - Number: `25` - Array:
`["JavaScript", "Node.js", "Python"]` - Embedded document:
`{ city: "Chattogram", country: "Bangladesh" }`

MongoDB supports BSON types such as strings, numbers, booleans, dates,
arrays, embedded documents, ObjectIds, and binary data.

### The important distinction

-   **Redis** exposes purpose-built data structures such as lists, sets,
    sorted sets, and hashes as first-class value types, with commands
    designed around their operations.
-   **MongoDB** organizes data primarily as documents in collections.
    Documents can contain arrays and nested objects, and MongoDB
    provides query and update operations for them.

Example storing skills:

Redis Hash:

``` redis
HSET user:1 name "Abdullah"
HSET user:1 email "abdullah@example.com"
HSET user:1 primary_skill "Node.js"
```

MongoDB document:

``` javascript
{
  _id: 1,
  name: "Abdullah",
  email: "abdullah@example.com",
  skills: ["Node.js", "PostgreSQL", "React"]
}
```

### Redis vs MongoDB

  --------------------------------------------------------------------------
  Topic                   Redis                      MongoDB
  ----------------------- -------------------------- -----------------------
  Main model              Key-value/data-structure   Document database
                          store                      

  Organization            Keys mapped to typed       Collections containing
                          values                     BSON documents

  Common structures       Strings, lists, sets,      Documents, arrays,
                          hashes, sorted sets,       embedded documents
                          streams                    

  Typical strengths       Caching, counters, queues, Persistent application
                          sessions, real-time        data, flexible
                          operations                 documents, querying

  Access pattern          Key access and             Query documents by
                          type-specific commands     fields, indexes, and
                                                     filters
  --------------------------------------------------------------------------

**Interview answer:** Yes, MongoDB stores structured data too. However,
Redis exposes data structures such as lists, sets, and hashes as
first-class value types, while MongoDB primarily stores BSON documents
containing fields, arrays, and nested documents. Both organize data, but
they use different data models and serve different use cases.

------------------------------------------------------------------------

## 3. Disadvantages of PostgreSQL

PostgreSQL is a powerful, open-source relational database management
system (RDBMS), known for reliability, SQL support, extensibility, and
advanced features. Like every database, it has trade-offs.

### 1. Operational and configuration complexity

PostgreSQL has configuration options for memory, connections, storage,
query planning, replication, and maintenance. Understanding and tuning
them can take time.

**Example:** A production application with many concurrent connections
may need connection pooling, such as PgBouncer, and suitable connection
limits.

### 2. Resource usage

PostgreSQL uses memory and CPU for query execution, caching,
connections, indexes, and background processes.

**Example:** Complex analytical queries running alongside many
transactions on a small server can cause resource contention. This is
not unique to PostgreSQL; every database needs resource planning.

### 3. Horizontal scaling can require more planning

PostgreSQL supports replication and multiple scaling approaches, but
distributing a relational database across multiple writable nodes or
shards can add architectural and operational complexity.

**Example:** Read replicas can help with read traffic. Distributing
writes across shards requires decisions about shard keys, cross-shard
queries, transactions, and data movement.

PostgreSQL can scale significantly; horizontal scaling may simply need
more planning than adding another application server.

### 4. Schema changes need planning

PostgreSQL uses a relational schema with defined columns, data types,
and constraints. Changes to large production tables can sometimes
require locks, table rewrites, or careful migration steps, depending on
the change and version.

**Example:** Adding a required column to a large table may need a staged
migration:

1.  Add the column in a compatible way.
2.  Backfill existing rows.
3.  Update application code.
4.  Add or validate the required constraint.

### 5. Query optimization can be challenging

A poorly written query or unsuitable index can perform badly, even in a
capable database.

Example:

``` sql
SELECT *
FROM orders
WHERE LOWER(customer_email) = 'abdullah@example.com';
```

A normal index on `customer_email` may not efficiently support this
expression. An expression index may help:

``` sql
CREATE INDEX idx_orders_lower_email
ON orders (LOWER(customer_email));
```

Use `EXPLAIN` or `EXPLAIN ANALYZE` to inspect query plans.

### 6. Not always the simplest choice for document-first workloads

PostgreSQL supports JSON and JSONB, but a document database such as
MongoDB may offer a more natural model for some applications whose data
is deeply nested and frequently changing.

**Example:** A product catalog where each category has very different
attributes could be modeled as documents. PostgreSQL can also handle
this with JSONB or relational tables; the right choice depends on
requirements.

### 7. High availability requires setup

PostgreSQL provides replication, but production-grade high availability
requires configuration, monitoring, failover planning, backups, and
recovery testing.

**Example:** A team may configure a primary server, standby replicas,
automated failover tooling, and backup retention.

### Does this mean PostgreSQL is bad?

No. These are trade-offs, not proof that PostgreSQL is a bad database.

PostgreSQL is an excellent choice when an application needs: - ACID
transactions. - Strong relational integrity and constraints. - Complex
SQL queries and joins. - Reliable data consistency. - Advanced indexing
and extensibility.

**Interview answer:** PostgreSQL's possible disadvantages include
operational and tuning complexity, resource requirements under heavy
workloads, and additional planning for horizontal scaling, high
availability, and large schema migrations. It may be less natural than a
document database for some document-first workloads. These are
trade-offs; PostgreSQL is highly capable and is often an excellent
choice for transactional and relational applications.

------------------------------------------------------------------------

## 4. SQL vs MySQL vs PostgreSQL

The first important point:

**SQL, MySQL, and PostgreSQL are not three competing databases. They
refer to different things.**

### What is SQL?

**SQL (Structured Query Language)** is a language used to communicate
with relational database management systems.

SQL is used to: - Create databases and tables. - Insert, retrieve,
update, and delete records. - Define constraints and relationships. -
Manage permissions and transactions.

Example:

``` sql
SELECT *
FROM users
WHERE id = 1;
```

This asks a relational database to retrieve the user whose ID is 1.

SQL is a language, not a database server.

### What is MySQL?

**MySQL** is a relational database management system (RDBMS) that uses
SQL. It stores data in tables consisting of rows and columns.

Create a table:

``` sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

Insert:

``` sql
INSERT INTO users (name, email)
VALUES ('Abdullah', 'abdullah@example.com');
```

Retrieve:

``` sql
SELECT * FROM users;
```

### What is PostgreSQL?

**PostgreSQL** is also an open-source relational database management
system (RDBMS) that uses SQL. It supports relational data, transactions,
constraints, complex queries, extensibility, and features such as JSONB.

Create a table:

``` sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150) UNIQUE
);
```

Insert:

``` sql
INSERT INTO users (name, email)
VALUES ('Abdullah', 'abdullah@example.com');
```

Retrieve:

``` sql
SELECT * FROM users;
```

The syntax is similar, but MySQL and PostgreSQL differ in supported
syntax, functions, data types, constraints, indexing, and behavior.

### SQL vs MySQL vs PostgreSQL

  -----------------------------------------------------------------------
  Topic             SQL               MySQL             PostgreSQL
  ----------------- ----------------- ----------------- -----------------
  What is it?       Query language    RDBMS             RDBMS

  Purpose           Communicate with  Store/manage      Store/manage
                    relational        relational data   relational data
                    databases                           

  Is it a database  No                Yes               Yes
  system?                                               

  Uses SQL?         It is SQL         Yes               Yes

  Stores data?      Not by itself     Yes               Yes

  Examples          `SELECT`,         MySQL Server      PostgreSQL Server
                    `INSERT`,                           
                    `UPDATE`                            
  -----------------------------------------------------------------------

### Visual relationship

``` text
                 SQL
          (Query Language)
                  |
        ---------------------
        |                   |
      MySQL             PostgreSQL
       RDBMS                RDBMS
        |                   |
   Stores data         Stores data
   in tables            in tables
```

You write SQL queries to interact with either MySQL or PostgreSQL.

### MySQL vs PostgreSQL

  -----------------------------------------------------------------------
  Topic                   MySQL                   PostgreSQL
  ----------------------- ----------------------- -----------------------
  Type                    Relational DBMS         Object-relational DBMS

  License                 Open-source, GPL;       Open-source PostgreSQL
                          commercial offerings    License
                          also exist              

  SQL support             SQL with MySQL-specific SQL with
                          syntax and behavior     PostgreSQL-specific
                                                  extensions and behavior

  Transactions            Supports transactions   Strong transaction
                          with transactional      support
                          storage engines such as 
                          InnoDB                  

  Data types              Common relational types Broad range, including
                          and JSON                JSONB, arrays, ranges,
                                                  and custom types

  JSON                    Supports JSON data      Supports JSON and JSONB
                                                  with rich querying and
                                                  indexing

  Extensibility           Plugins and             Strong extension system
                          storage-engine          and custom
                          architecture            types/functions

  Typical strengths       Widely used web         Complex queries,
                          applications and        advanced data modeling,
                          conventional relational extensibility,
                          workloads               transactional workloads
  -----------------------------------------------------------------------

Avoid saying one is universally faster or better. Performance depends on
workload, schema, indexes, configuration, hardware, and query design.

### Same SQL idea in both databases

Retrieve all users:

``` sql
SELECT * FROM users;
```

Filter by name:

``` sql
SELECT *
FROM users
WHERE name = 'Abdullah';
```

Insert a user:

``` sql
INSERT INTO users (name, email)
VALUES ('Abdullah', 'abdullah@example.com');
```

These examples work in both systems, although details such as
auto-generated IDs, data types, functions, and advanced syntax can
differ.

### When should you choose MySQL or PostgreSQL?

**MySQL may be a good fit when:** - Your team already uses and operates
MySQL. - Your application has conventional relational data
requirements. - You need compatibility with an existing MySQL ecosystem.

**PostgreSQL may be a good fit when:** - You need advanced SQL
capabilities. - You rely on complex queries, constraints, or specialized
data types. - You want JSONB alongside relational data. - You need
PostgreSQL's extension ecosystem.

Choose based on application requirements and the team's operational
experience, not on a claim that one is always superior.

**Interview answer:** SQL is a language used to query and manage
relational databases. MySQL and PostgreSQL are relational database
management systems that understand SQL. In short, SQL is the language,
while MySQL and PostgreSQL are database systems that use that language.

------------------------------------------------------------------------

# Final Quick Revision

  -----------------------------------------------------------------------
  Question                            Short answer
  ----------------------------------- -----------------------------------
  ORM vs ODM                          ORM maps objects to relational
                                      tables; ODM maps objects to
                                      documents.

  Does MongoDB use data structures?   Yes. MongoDB stores BSON documents
                                      containing fields, arrays, and
                                      embedded documents.

  Redis vs MongoDB                    Redis exposes typed data structures
                                      as values; MongoDB organizes BSON
                                      documents in collections.

  PostgreSQL disadvantages            Possible operational complexity,
                                      resource needs, and planning for
                                      horizontal scaling, migrations, and
                                      high availability.

  SQL vs MySQL vs PostgreSQL          SQL is a query language; MySQL and
                                      PostgreSQL are RDBMSs that use SQL.
  -----------------------------------------------------------------------

## Five short answers to memorize

1.  **ORM:** Maps application objects to relational database tables.
2.  **ODM:** Maps application objects to documents in a document
    database.
3.  **Redis and MongoDB:** Both organize data using structured types,
    but Redis exposes lists, sets, and hashes as first-class values,
    while MongoDB stores BSON documents containing fields, arrays, and
    embedded documents.
4.  **PostgreSQL disadvantages:** It can require operational expertise
    and careful planning for tuning, scaling, migrations, and high
    availability.
5.  **SQL vs MySQL vs PostgreSQL:** SQL is a language; MySQL and
    PostgreSQL are database management systems that use it.

## Study tip

For an interview, do not memorize only definitions. Be ready to
explain: - Which database model is involved. - What the application code
looks like. - What the database stores. - When you would choose one
approach over another. - What trade-offs the choice introduces.
