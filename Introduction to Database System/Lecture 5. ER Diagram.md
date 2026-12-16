# Modeling

A database can be modeled as:
- A collection of entities
- Relationships among entities

An **entity** is an object distinguishable from other objects

Entities have **attributes**

An **entity set** is a set of entities of the same type share the same properties
- equivalent of relation (table)

A **relationship** is an association among several entities

A **relationship set** is a mathematical relation among $n\ge 2$ entities, each taken from entity sets

$$
\left\{(e_1, e_2, \dots, e_n)|e_1\in E_1, e_2\in E_2, \dots, e_n\in E_n\right\}
$$

A relationship set can have **attributes**

![Dates attached to instructor–student pairs, including two distinct advising relationships for Katz](figures/05-advisor-dates.svg)

# Entity-Relationship Diagram

**Binary relationship**
- involve two entity sets (or degree of two)
- Most relationships are binary

## Attributes

An entity is represented by a set of attributes

**Domain**: the set of permitted values for each attribute

Types of attribute
- **simple** and **composite**
	- **simple**: a single data
	- **composite**: a set of data; *e.g. address is composite of city, postal code, road number, ..*
- **single valued** and **multivalued**
	- **single valued**: unique value among entities
	- **multivalued**: allow several same values among entities
- **derived**: can be computed from other attributes

## Mapping Cardinality

Binary relationship must follow one of the following types:
- One to One
- One to Many
- Many to One
- Many to Many

> [!NOTE] Some elements in A and B may not be mapped to any elements in the other set!

## Keys

**key** is a set of attributes that uniquely identifies a record
- **super key** is a set of attributes that uniquely determines each entity
- **candidate key** is a minimal super key
- One of the candidate keys is selected to be the **primary key**

The combination of primary keys forms a super key of a relationship set

## E-R diagrams

Each shape represents:
- **Rectangles** represent entity sets
- **Diamonds** represent relationship sets
- **Attributes** listed inside entity rectangle
- **Underline** indicates primary key attributes

![Instructor attributes with nested name and address fields, a multivalued phone number and derived age](figures/05-instructor-attributes.svg)

For E-R diagrams,
- Indented attributes are elements of composite attribute
	- super attribute is **Composite Attribute**
	- child attributes are **Simple Attributes**
- Curly bracketed `{}` attribute allows multi value
	- **Multivalued Attribute**
- Attribute with () can be derived from another
	- **Derived Attribute**

So, for ignoring multivalued, flatten composite attribute, omit derived attributes,
The full schema is:
instructor(ID, first_name, middle_initial, last_name, street_number, street_name, apt_number, city, state, zip, date_of_birth) -> 11 attributes

### Roles 

Entity sets of a relationship need not be distinct, an entity sets can be used twice with itself

The each labels "course_id" and "prereq_id" are called **roles**

![Course plays two roles in the prerequisite relationship](figures/05-course-roles.svg)

### Cardinality Constraints

We express cardinality constraints by line types
- directed line ($\longrightarrow$), signifying "one"
- undirected line ($\overline{\phantom{\_\_\_\_}}$), signifying "many"

#### One To One

For one-to-one relationship, we don't need to store additional **relation** table; we can only store another entity set's primary key in the entity set additionally

![One instructor per student and at most one student per instructor](figures/05-one-to-one.svg)

Here, 
- An instructor is associated with at most one student via advisor
- A student is associated with at most one instructor via advisor

#### One To Many

For one-to-many relationship, we can just store **one-side** of entity set's primary key on **many-side** table

![The instructor ID is stored on the student side](figures/05-one-to-many.svg)

Here,
- An instructor is associated with several (including 0) students via advisor
- A student is associated with at most one instructor via advisor

#### Many to Many

For Many-to-Many relationship, we need a new table

![A separate advisor table links instructors and students](figures/05-many-to-many.svg)

Here,
- An instructor is associated with several (including 0) students via advisor
- A student is associated with several (including 0) instructors via advisor

---

**Total Participation** (indicated by double line):
- Every entity in the entity set participates in at least one relationship
- *e.g. participation of student in advisor is total*
	- Every student must have an advisor
- Partial Participation: the opposite of total participation

![Every student must participate in the advisor relationship](figures/05-total-participation.svg)

For **ternary** relationship or **greater degree**, **no more than one arrow is allowed.**
- For example, there exists a case with arrow (one-side) towards B and C can be ineterpreted:
	1. Each A entity is associated with a unique entity from B and C
	2. Each pair of entities from (A, B) is associated with a unique C, each pair (A, C) is associated with a unique B

# Weak Entity Sets

An  entity set that does not have a primary key is a **weak entity set**

Weak entity set depends on **identifying entity set**
- It relates to the identifying entity set via a total, one-to-many relationship set
- **identifying relationship** depicted using a double diamond

The **discriminator** (partial key) of a weak entity set is the set of attributes that distinguishes an entity of a weak entity set
- If it combined with primary key, it can determine unique entity in weak entity set

We underline the discriminator of a weak entity set with a dashed line

We put the identifying relationship of a weak entity in a double diamond

So, it becomes primary key for section is: (course_id, sec_id, semester, year)

![Section depends on course via the identifying sec_course relationship](figures/05-weak-entity.svg)

> [!NOTE] Note that the primary key of the strong entity set is not included in the weak entity set, to avoid redundancy

# E-R diagram for a University Schema

![University ER diagram linking departments, instructors, students, courses, sections, classrooms and time slots](figures/05-university-schema.svg)
