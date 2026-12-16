# Join Operations

There are three types of **join**
- Natural Join
- Inner Join
- Outer Join

## Natural Join

**Natural Join** matches tuples using all <span class='blue'>common attributes</span>

Leaves only one copy of each common column

### Join with Using and On

**using** specify what attributes it uses to join
```PostgreSQL
SELECT name, title
FROM (student NATURAL JOIN takes) JOIN course USING(course_id)
```
- It leaves only one copy of common attributes!

**on** specifies a predicate as a join condition
```PostgreSQL
SELECT *
FROM student JOIN project ON id = student_id
```

> [!note] Here, inner join is equal to join

## Outer Join

Compute the join and adds tuples that do not match any tuple

Use null values for missing attributes

There are three forms of outer join:
- Left outer join
- Right outer join
- Full outer join

**Left Outer Join**

![Left outer join of student and project with unmatched fields marked NULL](figures/04-left-outer-join.svg)

**Right Outer Join**

![Right outer join of student and project with unmatched fields marked NULL](figures/04-right-outer-join.svg)

**Full Outer Join**

![Full outer join of student and project with unmatched fields marked NULL](figures/04-full-outer-join.svg)

There are also natural left outer join, natural right outer join, natural full outer join
```PostgreSQL
student LEFT OUTER JOIN project ON id = student_id
student NATURAL LEFT OUTER JOIN project

student RIGHT OUTER JOIN project ON id = student_id
student NATURAL RIGHT OUTER JOIN project

student FULL OUTER JOIN project ON id = student_id
student NATURAL FULL OUTER JOIN project
```
- **Natural Join** combines common attributes
- **Join** does not delete common attributes (it remains both id, student_id)

# View

**view** provides a way of hiding certain data

A view is defined as:
```PostgreSQL
CREATE VIEW view_name as <select statement>
```

For example, create a view of instructors without their salary:
```PostgreSQL
CREATE VIEW faculty AS
	SELECT id, name, dept_name
	FROM instructor
```
- Can restrict for certain users do not need to know about the salary

> [!NOTE] 
> A view is purely logical; It is not a real table that stores data. Instead, it stores only the definition, change the query inline.

For add a new tuple into view:
```PostgreSQL
INSERT INTO faculty
	VALUES ('3', 'Charlie', 'Music');
```
- The original table instructor must have a value for salary
- This varies by DBMS:
	- PostgreSQL uses NULL for missing values
	- Some DBMS rejects the insert

Most DBMSs allow updates only on simple views:
- The **from** clause has only one database relation (no join or cartesian product)
- The **select** clause does not have any where predicates, aggregates, or **distinct** specification
- The query does not have a **group by** or **having** clause
- Attributes not listed in the **select** clause can be set to Null

# Transactions

A **transaction** consists of a sequence of SQL statements in <span class='blue'>an atomic work</span>
```PostgreSQL
BEGIN;
INSERT INTO student (ID, name) VALUES ('10', 'Ellie');
INSERT INTO taeks (student_id, course_id) VALUES ('10', 'swe3003');
COMMIT; -- or ROLLBACK;
```
- Here, `COMMIT` keeps changes, `ROLLBACK` roll back all
- Both way two insert statements will be either fully executed or rolled back

# Integrity Constraints

Integrity constraints protect databases

Constraints are:
- **not null**
- **primary key**
- **unique**
- **check** (P) where P is predicate

## Not Null

Declare an attribute to be **not null**
```PostgreSQL
name varchar(20) NOT NULL
budget numeric(12, 2) NOT NULL
```

## Unique

<span class='obs-blue'>Candidate Key</span> is a set of attributes that uniquely identifies each record in the table.

**Unique** $(A_1, A_2, \dots, A_m)$
- Attributes ($A_1, A_2, \dots, A_m$) of a tuple must be unique
- Candidate keys are permitted to be null
	- Null is not equal to the other null values
	- Here, null is not considered a duplicate value

**Primary Key** ($A_1, A_2, \dots, A_m$)
- <span class='obs-blue'>Primary Key</span> is the chosen candidate key
- It cannot have NULL values

## Check

**check** (P) specifies a predicate P must be satisfied

```PostgreSQL
CREATE TABLE section (
	course_id VARCHAR(8),
	sec_id VARCHAR(8),
	semester VARCHAR(6),
	year NUMERIC(4, 0),
	building VARCHAR(15),
	room_number VARCHAR(7),
	time_slot_id VARCHAR(4),
	PRIMARY KEY (course_id, sec_id, semester, year),
	CHECK (semester IN ('Fall', 'Winter', 'Spring', 'Summer')) -- can be used any boolean operation
)
```

## Referential Integrity

**Foreign key** is the primary key of another relation S
- Any values in foreign key A of R must appear in S

Foreign keys are specified in SQL **create table** statement
```PostgreSQL
FOREIGN KEY (customer_ID) REFERENCES customer
```
- By default, a foreign key references the primary-key of the referenced table

SQL allows a list of attributes of the referenced relation to be specified explicitly
```PostgreSQL
FOREIGN KEY (cust_name) REFERENCES customer(customer_name)
```

Foreign key must refer to the candidate or primary key of the reference table.

### Cascading Actions in Referential Integrity

For <span class='blue'>delete</span> or <span class='blue'>update</span>, cascade the action with:
```PostgreSQL
CREATE TABLE order (
	...
	customer_ID VARCHAR(20),
	FOREIGN KEY (customer_ID) REFERENCES customer
		ON DELETE CASCADE
		ON UPDATE CASCADE
)
```
- `ON DELETE CASCADE`: if reference foreign key deleted, corresponding tuples are deleted too.
- `ON UPDATE CASCADE`: if reference foreign key updated, corresponding tuples are updated too.

Instead of using <span class='blue'>cascade</span>, we can use
- **set null**
- **set default**

```PostgreSQL
CREATE TABLE order(
	...
	customer_ID VARCHAR(20) DEFAULT 'pending',
	FOREIGN KEY (customer_ID) REFERENCES customer
		ON DELETE SET DEFAULT -- or DELETE SET NULL
)
```

Consider:
```PostgreSQL
CREATE TABLE person (
	id CHAR(10),
	name CHAR(40),
	mother CHAR(10),
	father CHAR(10),
	PRIMARY KEY (id),
	FOREIGN KEY (father) REFERENCES person,
	FOREIGN KEY (mother) REFERENCES person
)
```
- We can insert a tuple with set father and mother to NULL initially,
	- the first ancestor must have NULL in father and mother
- We can insert it like 
```PostgreSQL
INSERT INTO person
	VALUES ('00000', 'person', NULL, NULL)
-- or
INSERT INTO person
	VALUES ('00000', 'person', '00000', '00000')	
```

## Complex Check Conditions

We can include a subquery in check:
```PostgreSQL
CREATE TABLE section (
	...
	time_slot_id VARCHAR(4),
	...
	CHECK (time_slot_id IN (
		SELECT time_slot_id
		FROM time_slot
	))
)
```
- The condition is checked every time when `section` or `time_slot` is modified

# Several Datatypes in SQL

**Built in data types** are:
- **date**: containing 4 digits year, month, date
	- *e.g. date '2005-7-27'*
- **time**: time of day, in hours, minutes and seconds
	- *e.g. time '09:00:30' or time '09:00:30.75'*
- **timestamp**: date plus time of date
	- *e.g. timestamp '2005-7-27 09:00:30.75'*
- **interval**: period of time
	- Can subtract from data/time/timestamp value from another
	- Can add to data/time/timestamp value

Large Objects are stored as:
- **blob**: binary large object (*e.g. photos, videos*)
- **clob**: character large object (*e.g. large text files*)

**create type** creates user-defined type
```PostgreSQL
CREATE TYPE Dollars AS NUMERIC(12, 2) FINAL

CREATE TABLE department (
	dept_name VARCHAR(20),
	building VARCHAR(15),
	budget Dollars
);
```
- Here, **type** creates a structure, `FINAL` keyword prevents from further modification
	- *e.g. subclassing a class, overriding a method, or reassigning a variable*

**create domain** creates user-defined domain
Can contains constraints, for example
```PostgreSQL
CREATE DOMAIN degree_level VARCHAR(10)
	NOT NULL
	CONSTRAINT degree_level_test
		CHECK (VALUE IN ('Bachelors', 'Masters', 'Doctorate'));
```
- Here, `CONSTRAINT degree_level_test` just naming the constraint

# Index Creation

It is inefficient for the system to scan the entire relation to find a record with particular value

An **index** is a data structure allows DBMS to find tuples efficiently (*e.g. B+tree, Hash Table*)
```PostgreSQL
CREATE INDEX studentID_index ON student(ID) -- B+ Tree
CREATE INDEX studentID_index ON student USING HASH (ID) -- Hash
```
- The attribute does not need to be a primary or candidate key

# Authorization

Admin can grant or control following privileges:
- **Read**
- **Insert**
- **Update**
- **Delete**
