# JDBC

There emerged a need to use a general-purpose programming languages (*e.g. C, C++, Java*) along with SQL
- Not all queries can be expressed in SQL
	- Some queries can be written more easily with general-purpose programming language
- Non-declarative actions cannot be done in SQL
	- *e.g. printing a report*
	- interacting with a user
	- sending the results of a query to a GUI

There are **JDBC** and **ODBC** API
- API for a program to interact with a database server
- Applications make calls to
	- Connect with the database server
	- Send SQL queries to the database server
	- Fetch tuples of result one-by-one into program variables

**ODBC**(Open Database Connectivity) works with C, C++, C#, and visual basic
**JDBC** (Java Database Connectivity) works with Java

JDBC is a Java API for SQL

Can communicate with following:
1. Open a connection
2. Create a "Statement" object
3. Execute queries using the "Statement" object to send queries and fetch results
4. Exception mechanism to handle errors

Example Code
```Java
public static void JDBCexample(String dbid, String userid, String passwd)
{
	try {
		Connection conn = DriverManager.getConnection(
			"jdbc:postgresql://localhost/db_name",
			userid, passwd
		);
		Statement stmt = connection.createStatement();
		// Here, the database is updated
		stmt.close();
		conn.close();
	} 
	catch (SQLException sqle){
		System.out.println("SQLException : " + sqle);
	}
}
```

Update to Database
```Java
try {
	stmt.executeUpdate(
		"insert into instructor \\
		values ('77987', 'Kim', 'Physics', 98000)";
	) catch (SQLException sqle){
		System.out.println("Could not insert tuple." + sqle);
	}
}
```

Execute query and fetch, print results
```Java
Resultset rset = stmt.executeQuery(
	"select dept_name, avg(salary)
	from instructor
	group by dept_name");
while (rset.next()){
	System.out.println(rset.getString("dept_name") + " " + rset.getFloat(2));
} // indices start from 1, so here, rset.getFloat(2)
```
- Here, we can get field result with `rset.getString(1)` instead of `rset.getString("dept_name")`

Dealing with Null values:
```Java
if (rset.wasNull())
	Systems.out.println("Got null value");
```
- Here, it checks if the last retrieved column was Null

## Avoiding SQL injection

If the code was written like:
```Java
ResultSet rs = 
stmt.executeQuery("SELECT dept_name FROM students " + "WHERE name='"+name+"'");
```

For SQL injection, if a user entered `"Robert'; DROP TABLE students; --"`, the resulting statement becomes: `SELECT dept_name FROM students WHERE name='Robert'; DROP TABLE students; --'`
-> The students table is deleted!

### Prepared Statement

With using **prepared statement**, we can prevent from SQL injection attack
```Java
PreparedStatement pStmt = conn.prepareStatement(
	"insert into instructor values(?,?,?,?)"
);
pStmt.setString(1, "88877");
pStmt.setString(2, "Perry");
pStmt.setString(3, "Finance");
pStmt.setInt(4, 125000);
pStmt.executeUpdate();
pStmt.setString(1, "88878");
pStmt.executeUpdate();
```
- Prepared statement internally uses escaped quotes:
- `'Robert\'; DROP TABLE students; --'`, the string always ends where programmer intended

## Metadata Features

```Java
ResultSetMetaData rsmd = rset.getMetaData();
for (int i = 1; i <= rsmd.getColumnCount(); ++i)
{
	System.out.println(rsmd.getColumnName(i))
	System.out.println(rsmd.getColumnTypeName(i));
}
```
- The index always starts from 1

```Java
DatabaseMetaData dbmd = conn.getMetaData(); // connection effectively means a database
ResultSet rset = dbmd.getColumns(null, "univdb", "department", "%");
...
```

## Transaction Control in JDBC

Can turn off automatic commit on connetion
- `conn.SetAutoCommit(False);` 
- Otherwise, every function is committed automatically

Transactions must then be committed or rolled back
- `conn.commit();`
- `conn.rollback();`

`conn.setAutoCommit(true)` turns on automatic commit again

# ODBC

Open DataBase Connectivity(ODBC) standard
- With using API,
	- open a connection with a database
	- send queries and updates
	- get back results

Opens database connection using `SQLConnect()`

Parameters for SQLConnect:
- connection handle
- the server to which to connect
- the user identifier
- password

```Java
int ODBCexample(){
	RETCODE error;
	HENV env;
	HDBC conn;
	SQLAllocEnv(&env);
	SQLAllocConnect(env, &conn);
	SQLConnect(conn, "localhost", SQL_NTS,
		"bnam", SQL_NTS, "changethis", SQL_NTS); // SQL_NTS: NULL terminated string
	// The actual working here
	SQLDisconnect(conn);
	SQLFreeConnect(conn);
	SQLFreeEnv(env);
}
```

Dynamics:
- Program sends commands to DBMS using `SQLExecDirect`
- Result tuples are fetched using `SQLFetch()`
- `SQLBindCol()` binds variables to attributes of the query result
	- When a tuple is fetched, its attribute values are stored in corresponding C variables

## Prepared Statement

**Prepared Statement**
- SQL statement prepared: Compiled at the database
- Can have placeholders

To prepare a statement: `SQLPrepare(stmt, <SQL String>);`

To bind parameters: 
```Java
SQLBindParameter(stmt, <parameter#>, ... type information and value omited for simplicity..)
```

To execute the statement: `retcode = SQLExecute(stmt);`

## Transactions in ODBC

Can turn off automatic commit on a connection
```Java
SQLSetConnectOption(conn, SQL_AUTOCOMMIT, 0);
```

Transactions must then be committed or rolled back explicitly by
```Java
SQLTransact(conn, SQL_COMMIT); // commit
SQLTransact(conn, SQL_ROLLBACK); // rollback
```

# PL/SQL

For conditional branching in applications (high-level language), it increases connection between application and DBMS significantly

To implement imperative features in SQL like
- if-then-else
- for loop
- while loop
- etc.

Stored Procedures
- Can implement and store procedures inside the database
- then execute them using **call** statement
- Run procedures inside DBMS

## Function

```plsql
CREATE (OR REPLACE) FUNCTION function_name (arguments)
RETURNS return_datatype AS $$
	DECLARE
		declaration;
		[...]
	BEGIN
		< function_body >
		[...]
		RETURN { variable_name | value }
	END;
	$$
LANGUAGE plpgsql;
```

For example,
Define a function that returns the total count of the number of students
```PLSQL
CREATE OR REPLACE FUNCTION total_students()
RETURNS INTEGER AS $$
	DECLARE
		total INTEGER;
	BEGIN
	SELECT COUNT(*) INTO total FROM STUDENT;
	RETURN total;
	END;
	$$
LANGUAGE plpgsql;
```

For usage,
```PostgreSQL
SELECT dept_name, COUNT(ID)
FROM department NATURAL JOIN student
GROUP BY dept_name
HAVING COUNT(ID) > total_students()/4;
```

## Table Function

Functions can return a relation as a result
```PLSQL
CREATE OR REPLACE FUNCTION instructors_of(dname CHAR(20)) -- function argument
RETURNS TABLE (
	id VARCHAR(5),
	name VARCHAR(20),
	dept_nae VARCHAR(20),
	salary NUMERIC(8, 2)
)AS $$
	BEGIN
		RETURN QUERY
			SELECT INS.id, INS.name, INS.dept_name, INS.salary
			FROM instructor AS INS
			WHERE INS.dept_name = instructors_of.dname;
	END;
	$$
LANGUAGE plpgsql;
```

## If-Else Statement

```PLSQL
IF <condition> THEN
	<statements>
ELSEIF <condition> THEN -- there is no blank between ELSE and IF
	<statements>
ELSE
	<statements>
END IF -- there is blank between END and IF
```

For example,
Define a function that prints about the age of students
```PLSQL
DO $$ -- for not CREATE Keyword, it is annonymous function. only one use
	DECLARE std_age INT:= 20;
	BEGIN
		IF std_age <= 18 THEN
			RAISE NOTICE 'student under 18';
		ELSEIF std_age > 65 THEN
			RAISE NOTICE 'student over 65';
		ELSE
			RAISE NOTICE 'student is working age';
		END IF;
	END;
$$;
```

## Case Statement

Syntax:
```PLSQL
CASE <expression>
	WHEN <value> THEN
		<statements>
	WHEN <value> THEN
		<statements>
	...
	ELSE
		<statements>
END CASE;

CASE
	WHEN <condition> THEN
		<statements>
	WHEN <condition> THEN
		<statements>
	...
	ELSE
		<statements>
END CASE;
```

For example,
Prints out grading from takes:
```PLSQL
DO $$
	DECLARE
		letter VARCHAR(10);
		grade_value VARCHAR(10);
	BEGIN
		FOR letter IN SELECT grade FROM takes
		LOOP
			grade_value := (
				CASE letter
					WHEN 'A' THEN '4'
					WHEN 'B' THEN '3'
					WHEN 'C' THEN '2'
					ELSE 'other'
				END;
			)
			RAISE NOTICE 'Grade: %, Value: %', letter, grade_value;
		END LOOP;
	END;
$$;
```

## Simple Loop and While Loop

Repeat the code until terminated by EXIT or RETURN
```PLSQL
-- simple loop
LOOP
	-- some computations
	IF count > 0 THEN
		EXIT;
	END IF;
END LOOP;

-- whlie loop
WHILE var1 > 0 AND var2 > 0 LOOP
	-- some computations
END LOOP;
```

## For Loop

Loop that iterates over a range of integer values
```PLSQL
DO $$
	DECLARE i INT;
	BEGIN
		FOR i IN 1..10 LOOP
			RAISE NOTICE 'i = %', i;
		END LOOP;
	END;
$$;
```

Loop that iterates through the results of a query
```PLSQL
DO $$
	DECLARE s RECORD;
	BEGIN
		FOR s IN (
			SELECT id, name
			FROM student
		) LOOP
		RAISE NOTICE 'id = %, name = %', s.id, s.name;
		END LOOP;
	END;
$$;
```

For each iterates through slices of the array
```PLSQL
CREATE OR REPLACE FUNCTION scan_rows(INT[]) -- there is no name; we can refer as $1
RETURNS void AS $$
	DECLARE
		x INT;
	BEGIN
		FOREACH x IN ARRAY $1
		LOOP
			RAISE NOTICE 'row = %', x;
		END LOOP;
	END;
$$ LANGUAGE plpgsql;
```

## Triggers

A **trigger** is a statement that is executed automatically by the system, as a side effect of a modification to the database
- For example, charge \$10 overdraft fee if an account balance drops below \$500

```PLSQL
CREATE TRIGGER trigger-name
trigger-time trigger-event ON table-name
FOR EACH ROW
	trigger-action;
```

Here,
- `trigger-time` can be {BEFORE, AFTER}
- `trigger-event` can be {INSERT, DELETE, UPDATE}
- *e.g. AFTER INSERT ON, BEFORE UPDATE ON, ...*

For example,
Create a trigger to update the budget of a department when a new instructor is hired:
```PLSQL
CREATE OR REPLACE FUNCTION update_budget()
RETURNS TRIGGER AS $$
BEGIN
	IF NEW.dept_name IS NOT NULL THEN
		UPDATE department
			SET budget = budget + NEW.salary
			WHERE dept_name = NEW.dept_name;
	END IF;
	RETURN NEW; -- new refers to the new row inserted
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_budget
AFTER INSERT ON instructor
FOR EACH ROW
	EXECUTE PROCEDURE update_budget();
```

---

Embedded DBMS runs inside an application process!
