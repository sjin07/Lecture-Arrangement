# SQL basics

## Common psql command line options

`-d name, --dbname name`: connect to the name of database
`\l`: list existing databases
`\c db_name`: connect to a database name
`\d`: list all tables
`\d table`: show information about a table
`\i file_name`: read file into query buffer
`\q`: quit the program
`\! Command`: execute the linux command

## Data Definition Language

Data-Definition Language(DDL) is used to create, delete, modify the structure of database objects.
- The **schema** for each relation
- The **domain of values** associated with each attribute
- **Integrity constants**
- Set of **indices** maintained for each relations
- **Security and authorization** information
- **Physical storage structure** for each relation on disk

### Domain Types in SQL

**char(n)**: character string, with fixed length n
**varchar(n)**: variable length string, with maximum length n
- If a string exceeds the limit, it only stores front n bytes

**int**: integer
**smallint**: small integer
**numeric(p, d)**: fixed point number
- with precision of p digits, with d digits to the right of decimal point
- *e.g. numeric(5, 2) can hold 123.45*

**real**: floating point number
**float(n)**: floating point number with user-specified precision of at least n digits

## Create Table

```SQL
CREATE TABLE instructor(
	ID char(5),
	name varchar(20) not null, --constraint
	dept_name varchar(20),
	salary numeric(8, 2)
);
```

### Integrity Constraints in Create Table

**Types**
- not null
- primary key ($A_1, \dots, A_n$)
- foreign key ($A_m, \dots, A_n$) references $r$

```SQL
CREATE TABLE takes(
	ID varchar(5),
	course_id varchar(8) not null --constraint,
	sec_id varchar(8),
	semester varchar(6),
	year numeric(4, 0),
	grade varchar(2),
	primary key (ID, course_id, sec_id, semester, year),
	foreign key (ID) references student,
	foreign key (course_id, sec_id, semester, year) references section
);
```
- `primary key (ID, course_id, sec_id, semester, year)` means a pair of ID, course_id, sec_id, semester, year determines unique relation
- `foreign key (ID) references student` means takes ID must include in student ID
- `foreign key (course_id, sec_id, semester, year) references section` means the combination of (course_id, sec_id, semester, year) must exist in section pair

```SQL
CREATE TABLE course(
	course_id varchar(8) primary key, --can declare primary key inline
	...
)
```

## Drop and Alter Table constructs

```SQL
DROP TABLE student
```
- deletes the table schema and its contents

```SQL
DELETE FROM student
```
- This is not DDL, it is DML
- Deletes all contents of table, but remains table schema

```SQL
ALTER TABLE r add A D
```
- A is the name of the attribute to be added to relation r
- D is the domain of A
- All existing tuples in the relation get *null* for the new attribute

```SQL
ALTER TABLE r DROP A
```
- Drop the attribute A from relation r

## Data Manipulation Language

Data Manipulation Language (DML) contains:
- Select \/ Insert \/ Update \/ Delete
- Set operations
- Ordering
- Aggregate functions
- Nested subqueries

A typical SQL query is like:
```SQL
select A1, A2, ..., An
from r1, r2, ..., rm
where P
```
- Select $A_1, \dots, A_n$ attributes
- From $r_1, \dots, r_m$ relations
- In predicate $P$

> [!note] SQL is case insensitive

### Select Clause

The select clause corresponds to the projection operation $\Pi$

Allows duplicates in relations, to eliminate duplicates, use **distinct** keyword after select
```SQL
SELECT DISTINCT dept_name
FROM instructor
```

Keyword **all** allows duplicates
```SQL
SELECT ALL dept_name
FROM instructor
```

An asterisk (\*) denotes "all attributes"
```SQL
SELECT *
FROM instructor
```

Select clause allows arithmetic expressions
```SQL
SELECT ID, name, salary/12
FROM instructor
```

## Where clause

**where** specifies conditions the result satisfy:
- boolean operators
- comparison operators
- ...

To find all instructors in Comp. Sci. dept with salary > 80000:
```SQL
SELECT name
FROM instructor
WHERE dept_name = 'Comp. Sci.' and salary > 80000
```

### From clause

**from** clause corresponds to the cartesian product ($\times$)
```SQL
SELECT *
FROM instructor, teaches --generates cartesian product of instructor and teaches relation
```

### Join ($\bowtie$)

With **where** clause, we can do join.
```SQL
SELECT name, course_id
FROM instructor, teaches -- cartesian product
WHERE instructor.ID = teaches.ID -- predicates -> select only common attributes are same
```

### Natural Join

Natural join joins two relation with all of those common attributes

Natural join retains only one copy of common columns

```SQL
SELECT *
FROM instructor NATURAL JOIN teaches
```
- If instructor has **ID** and teaches has **ID** column, the result only contains **one ID column**

#### Danger in Natural Join

We should be aware of unrelated attributes with same name can be a predicate of natural join

### Rename ($\rho$) operation

**as** clause renames relations and attributes

```SQL
SELECT ID, name, salary/12 AS monthly_salary
FROM instructor
```

Keyword **as** is optional and can be omitted
```SQL
instructor AS T
instructor T
```

### String Operations

String-matching operators is **like**
- `%` matches any substring
- `_` matches any single character

For example,
Find the names of all instructors whose name includes the substring "dar"
```SQL
SELECT name
FROM instructor
WHERE name LIKE '%dar%'
```

Match the string "100 %"
```SQL
WHERE string LIKE '100 \%' ESCAPE '\'
```

Important properties are:
- Patterns are case sensitive
- Pattern matching examples:
	- `'intro%'` matches any string beginning with "intro"
	- `%Comp%` matches any string containing "Comp"
	- `'___'` matches any string of exactly three characters
	- `'___%'` matches any string of at least three characters

SQL supports string operations:
- Concatenation (`||`)
- Converting from upper to lower, lower to upper
	- `UPPER(), LOWER()`
- Finding string length, extracting substrings
	- `LENGTH(), SUBSTRING(str, position, length)`

### Order by

List in lexicographical & numeric order
```SQL
SELECT name
FROM instructor
ORDER BY name -- ascending order by default
```

**asc** for ascending, **desc** for descending
```SQL
SELECT name
FROM instructor
ORDER BY name DESC
```

Can sort on multiple attributes (lexicographical order)
```SQL
SELECT dept_name, name
FROM instructor
ORDER BY dept_name, name
```

![Sorting by department and then name places Charlie first, followed by Alice and Bob](figures/03-order-by.svg)

### Range Query and Tuple Comparison

SQL supports **between** comparison:
- Check if an attribute is in range $[A, B]$ with `BETWEEN A AND B`

For example, with salary between \$90,000 and \$100,000 (includes both boundary)
```SQL
SELECT name
FROM instructor
WHERE salary BETWEEN 90000 AND 100000
```

Tuple comparison
```SQL
SELECT name, course_id
FROM instructor, teaches
WHERE (instructor.ID, dept_name) = (teaches.ID, 'Biology')
```

### Set Operations

Set operations are **union**, **intersect**, and **except**

To retain all duplicates, use **union all**, **intersect all**, **except all**

For example,
```PostgreSQL
(SELECT c_id FROM course WHERE semester = 'Fall' AND year = 2024)
UNION
(SELECT c_id FROM course WHERE semester = 'Spring' AND year = 2025)
```

```PostgreSQL
(SELECT c_id FROM course WHERE semester = 'Fall' AND year = 2024)
INTERSECT
(SELECT c_id FROM course WHERE semester = 'Spring' AND year = 2025)
```

```PostgreSQL
(SELECT c_id FROM course WHERE semester = 'Fall' AND year = 2024)
EXCEPT
(SELECT c_id FROM course WHERE semester = 'Spring' AND year = 2025)
```

### Null Values

**null** signifies **unknown** value or a value does not exist.

The result of any arithmetic expression involving *null* is *null*

The predicate **is null** can be used for checking null values
For example, find all instructors whose salary is null
```PostgreSQL
SELECT name
FROM instructor
WHERE salary IS NULL
```

Any comparison with *null* returns *unknown* = *null*
- `5 < NULL`, `NULL <> NULL`, `NULL = NULL` is null

Three-valued logic using null -> if we can not know the result (depend on what the null value was), the result is null.
- OR:
	- `(NULL or True)` = True
	- `(NULL or False)` = null
	- `(NULL or NULL)` = null
- AND:
	- `(NULL and True)` = null
	- `(NULL and False)` = False
	- `(NULL and NULL)` = null
- NOT:
	- (NOT NULL) = null

Result of **where** clause perdicate is treated as false if it evaluates to unknown

`P IS UNKNOWN` returns true if predicate P evaluates to unknown or null.

### Aggregate Functions

These functions operate on the multiset of values, return a value
- **avg**: average -> ignore null
- **min**: minimum -> ignore null
- **max**: maximum -> ignore null
- **sum**: sum of values -> ignore null
- **count**: number of values -> not ignore null

With **group by**,
For example find the average salary of instructors in each department,
```PostgreSQL
SELECT dept_name, AVG(salary)
FROM instructor
GROUP BY dept_name
```
- Here, departments with no instructor will not be shown

Attributes in **select** clause outside of aggregate functions must appear in **group by** list
```SQL
SELECT dept_name, ID, AVG(salary)
FROM instructor
GROUP BY dept_name -- ID must be in here, it raises error.
```

#### Having Clause

Predicates in the **having** clause are applied after the formation of groups, predicates in the **where** clause are applied before forming groups

For example, find the names and average salaries of all departments whose average salary is greater than 42000,
```PostgreSQL
SELECT dept_name, AVG(salary)
FROM instructor
-- WHERE AVG(salary) > 42000 -- generates error, where preicate doesn't allow aggregate function
GROUP BY dept_name
HAVING AVG(salary) > 42000
```

### Nested Subquery

**subquery** is a **select-from-where** expression within another query

Commonly used for:
- set membership test (IN, NOT IN)
- set comparisons (SOME, ALL)
- set cardinality

For example, find Ids of students who take DB class:
```SQL
SELECT student_id
FROM takes
WHERE course_id IN (
	SELECT course_id
	FROM courses
	WHERE title = 'DB'
)
```

Find IDs of students who do not take DB class:
```SQL
SELECT name
FROM student
WHERE student_id NOT IN (
	SELECT student_id
	FROM takes
	WHERE course_id IN (
		SELECT course_id
		FROM courses
		WHERE title = 'DB'
	)	
)
```

Find total number of distinct students take course taught by the instructor with ID 10101
```SQL
SELECT COUNT (DISTINCT id)
FROM takes
WHERE course_id IN (
	SELECT course_id
	FROM teaches
	WHERE teaches.id = 10101
)
```

Find names of instructors with salary greater than some (at least one) instructor in the Biology department:
```SQL
SELECT name
FROM instructor
WHERE salary > SOME (
	SELECT salary
	FROM instructor 
	WHERE dept_name = 'Biology'
)
```

F \<comp\> **some** r means:

$$
\exists t\in r\quad s.t.\;\;F\;\text{<comp>}\;t
$$

$$
\begin{aligned}
(5 <\ \text{SOME}\ \{0,5,6\}) &= \text{TRUE} \\
(5 <\ \text{SOME}\ \{0,5\}) &= \text{FALSE} \\
(5 =\ \text{SOME}\ \{0,5\}) &= \text{TRUE} \\
(5 \ne\ \text{SOME}\ \{0,5\}) &= \text{TRUE}
\end{aligned}
$$

> [!note]
> a$\neq$some R is **not equal** to a not in R!
- *e.g. 5 not in (0, 5) = False*

Find the names of all instructors whose salary is greater than the salary of **all** instructors in the Biology department:
```PostgreSQL
SELECT name
FROM instructor
WHERE salary > ALL (
	SELECT salary
	FROM instructor
	WHERE dept_name = 'Biology'
)
```

F \<comp\> all r means:

$$
\forall t\in r\quad s.t.\;\; F\text{<comp>}t
$$

$$
\begin{aligned}
(5 <\ \text{ALL}\ \{0,5,6\}) &= \text{FALSE} \\
(5 <\ \text{ALL}\ \{6,10\}) &= \text{TRUE} \\
(5 =\ \text{ALL}\ \{4,5\}) &= \text{FALSE} \\
(5 \ne\ \text{ALL}\ \{4,6\}) &= \text{TRUE}
\end{aligned}
$$

> [!note]
> A = all r is **not equal** to A in R!

### Exists

**exists** returns value **true** if the argument subquery is non-empty
**not exists** returns value **true** if the argument subquery is empty

### Correlation Variables

**correlated subquery** is a subquery depends on outer query for its value
- Unlike **regular subquery**, a **correlated subquery** is executed once for each row in the outer query

So, both two queries are equal
```PostgreSQL
SELECT DISTINCT name
FROM student NATURAL JOIN takes

SELECT DISTINCT name
FROM student AS s
WHERE EXISTS (
	SELECT 1
	FROM takes AS t
	WHERE s.id = t.id
)
```

Find all students who have taken **all** courses offered in the CS department
- use **not exists**!
```PostgreSQL
SELECT DISTINCT s.id, s.name
FROM student AS s
WHERE NOT EXISTS (
	(
		SELECT course_id
		FROM courses
		WHERE dept_name = 'Comp. Sci.'
	)
	EXCEPT
	(
		SELECT t.course_id
		FROM takes as t
		WHERE s.id = t.id --here, s is correlation variable
	)
) 
```

### Test for Absence of Duplicate Tuples

**unique** keyword returns true if the argument subquery is empty or only one tuple

For example,
Find all courses that were offered at most once in 2009
```PostgreSQL
SELECT t.course_id
FROM course AS t
WHERE UNIQUE (
	SELECT r.course_id
	FROM section AS r
	WHERE t.course_id = r.course_id AND r.year = 2009
)
```

### Subqueries in the From Clause

SQL allows a subquery expression in **from** clause:
For example, 
Finding the average instructors' salaries of those departments where the average salary is greater than \$42,000:
```PostgreSQL
SELECT dept_name, avg_salary
FROM (
	SELECT dept_name, avg(salary) AS avg_salary
	FROM instructor
	GROUP BY dept_name
)
WHERE avg_salary > 42000


SELECT dept_name, avg_salary
FROM (
	SELECT dept_name, avg(salary)
	FROM instructor
	GROUP BY dept_name
) AS dept_avg(dept_name, avg_salary)
WHERE avg_salary > 42000
```

### with Clause

**with** clause provides a way of defining a temporary view whose definition is available only to the query in which **with** clause occurs

For example,
Find all departments with the maximum budget:
```PostgreSQL
WITH max_budget(value) AS (
	SELECT MAX(budget)
	FROM department
) -- provides temporary view
SELECT budget
FROM department, max_budget -- cartesian product
WHERE department.budget = max_budget.value
```

Find all departments where the total salary is greater than the average of the total salary at all departments:
```PostgreSQL
WITH dept_total(dept_name, value) AS (
	SELECT dept_name, SUM(salary)
	FROM department
	GROUP BY dept_name
), -- define new macro
dept_total_avg(value) AS (
	SELECT AVG(value)
	FROM dept_total
)
SELECT dept_name
FROM dept_total_salary, dept_total_avg
WHERE dept_total.value >= dept_total_avg.value
```

### Scalar Subquery

Scalar subquery is used where a single value is expected -> can be used on arithmetic operation

If subquery returns more than one result tuple, it raises runtime error

### Delete From

Delete all instructors
```PostgreSQL
DELETE FROM instructor
```
- Remains table, removes all elements

Delete all instructors from the finance department
```PostgreSQL
DELETE FROM instructor
WHERE dept_name = 'Finance'
```

Delete all instructors whose salary is less than the average salary of instructors
```PostgreSQL
DELETE FROM instructor
WHERE salary < (
	SELECT AVG(salary)
	FROM instructor
)
```

### Insert into

Add a new tuple to course
```PostgreSQL
INSERT INTO course
	VALUES ('CS-437', 'Database Systems', 'Comp. Sci', 4) -- the order must be matched with table declaration
```

or equivalently,
```PostgreSQL
INSERT INTO course (course_id, title, dept_name, credits) -- defining order
	VALUES ('CS-437', 'Database Systems', 'Comp. Sci', 4) -- the order must be matched with defined above
```

Add a new tuple to student with *tot_creds* set to null
```PostgreSQL
INSERT INTO student
	VALUES ('3003', 'Green', 'Finance', null)
```

Add all instructors to the student relation with *tot_creds* set to 0
```PostgreSQL
INSERT INTO student
	SELECT id, name, dept_name, 0
	FROM instructor
```

### Update Set

With **update**, we can alter the tuples in the table

Increase salaries of instructors whose salary is over \$100,000 by 3%, all others receive a 5% raise
```PostgreSQL
UPDATE instructor
	SET salary = salary * 1.03
	WHERE salary > 100000;
	
UPDATE instructor
	SET salary = salary * 1.05
	WHERE salary <= 100000;
```
- If order is reversed, a person can receive both 3% and 5% increase

### Case Statement

In above, we can use **case** statement to make it more intuitive
```PostgreSQL
UPDATE instructor
	SET salary = (
		CASE
		WHEN salary <= 100000 THEN salary * 1.05
		ELSE salary * 1.03
		END
	)
```

Compute and update tot_creds value for all students:
```PostgreSQL
UPDATE student s
	SET tot_cred = (
		SELECT (
			CASE
			WHEN SUM(credits) IS NOT NULL THEN SUM(credits)
			ELSE 0
			END
		)
		FROM takes NATURAL JOIN course
		WHERE s.id = takes.id AND takes.grade <> 'F' AND taeks.grade IS NOT NULL
	)
```
- For chance that sum(credits) is NULL, we can use case statement
