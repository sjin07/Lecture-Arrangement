# Database

## Database vs. Database Management Systems

What is Database?
- A database is a collection of data

What is DMBS (Database Management System)?
- System software that manages database

## Data Abstraction

3 Levels of Data Abstraction in DBMS
- View
- Conceptual Level
- Physical Level

### Conceptual Level

Describes how the record looks like
- fields of specific type
- not specifying how the record is stored

### Physical Level

How the record is stored
- *e.g. Array, Hash Table, Tree Structures, etc...*

---

We abstract data with models
*e.g. Map*

## Relational Model (Entity-Relationship Data Model)

**Entity**
- an object that is distinguishable from other objects by a specific set of attributes

**Relationship**
- an association among multiple entities

**Entity set**: set of all entities of the same type
**Relationship Set**: set of all relationships of the same type
**Mapping Cardinalities**: describes how many entities of one entity set can be associated with entities of another entity set
- *e.g. One-to-One, One-to-Many, Many-to-One, Many-to-Many*

Each shape represents:
- **Rectangles**: entity sets
- **Ellipses**: entity attributes
- **Diamonds**: relationships among entity set
- **Lines** link attributes to entity sets & entity sets to relationships

### Schema and Instance

**Schema**
- Structure of the database
- logical schema: logical structure of the database
	- *e.g. tables - students (ID, name, major), department (...)*
- physical schema: physical structure of the database
	- *e.g. B+Tree table, Hash Table, ...*

**Instance**
- Actual content of the database
- *e.g. (Alice, 30124, CS), (Bob, 30125, EE), ...*

**Physical Data Independence**: the ability to modify the physical schema without changing the logical schema
- *e.g. changing B+ Tree into Hash Table without changing any table instances or attributes*

## SQL

**SQL** is Structured Query Language
- Consist of
	- **DML** (Data Manipulation Language) and **DDL** (Data Definition Language)

**Declarative** language (user do not specify how to get data)

### Data Definition Language (DDL)

Used to define database schema

Table definitions are stored in data dictionary in DBMS

### Data Manipulation Language (DML)

Used to access and update the data

*e.g. a simple SQL query*
```SQL
select name
from instructor
where dept_name = 'Comp. Sci.'
```

Also known as **query language**

Usually embedded in some higher-level language (*e.g. C, C++*)

## Why do we use DBMS rather than a file system?

**Uniform Access & control of the data**
- No proprietary file formats needed

**Control of redundancy**
- don't need to store student names many times

**Integrity**
- we can add constraint on data

**Data Independence**
- storage structure has no effect on the functionality

else..
- **Concurrency Control**
- **Recovery Guaranteed**
- **Security**
- **Consistency**

|                         | DBMS (Abstraction & Automation)     | File System (Flexibility & Control)     |
| ----------------------- | ----------------------------------- | --------------------------------------- |
| **Purpose**                 | Structured data management          | General file storage                    |
| **Data Access**             | SQL queries, indexing, transactions | Direct file operations (read \/ write)  |
| **Flexibility**             | Fixed schema, query optimiztaion    | Any file format, user-defined structure |
| **Concurrency & Integrity** | ACID compliance, automatic handling | Manual concurrency control needed       |
| **Performance**             | Optimized for complex queries       | Faster for simple I/O operations        |

# Quick Concept Checks

> [!Question] What is the difference between a database and a DBMS?
> **Database** is a collection of data
> **DBMS** is a system manages database

> [!question] What is the difference between the conceptual level and the physical level of a database?
> **Conceptual Level** of database determines what data the database contains and how the data is logically related
> **Physical Level** of database determines how the data is stored

> [!question] What is the difference between a database schema and a database instance?
> Database **Schema** describes the database's structure
> - **Physical Schema**: how the data is stored into data structure, such as B+ Tree or Hash Table
> - **Logical Schema**: specifies the logical structure of data
> 
> Database **Instance** is the actual data stored at a particular moment

> [!question] What does physical data independence mean?
> **Physical data independence** means the ability to change physical schema without changing logical schema

> [!question] What is an entity? What is a relationship?
> **Entity** is a set of attributes distinguishable from other entities
> **Relationship** is an association between two entities

> [!question] Why can't we simply store all of our data in files instead of using a DBMS?
> These are why we use DBMS over file system
> - Reducing data redundancy and inconsistency
> - Supporting concurrent access
> - Enforcing integrity constraints
> - Providing security / access control
> - Supporting transactions
> - Providing crash recovery
> - Providing efficient querying
> - Providing data independence
> 
> That are difficult to implement reliably using ordinary files
