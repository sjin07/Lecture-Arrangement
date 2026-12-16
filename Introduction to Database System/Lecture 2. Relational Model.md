# Relation

## Relation

Relation is a kind of **table**

It contains a set of **attributes** (or columns) and **tuples** (or rows or records)

## Domain

**Domain** is the set of allowed values for each attribute
- data type + constraints

Attribute values need to be **atomic**

The special value **null** is a member of every domain
- it means undefined

---

$A_1, A_2, \cdots, A_n$ are **attributes**
$R = (A_1, A_2, \cdots, A_n)$ is a **relation schema**
*e.g. instructor = (ID, name, dept_name, salary)*

A **relation** is an instance

Order of tuples is irrelevant

## Database

A database consists of multiple relations

## Key

**Key** attribute(s) uniquely identify a record in a table

Let $K\subseteq R$

K is a **superkey** of R if values of K are sufficient to identify a unique tuple in relation R
- *e.g. {ID} and {ID, name} are both superkeys of instructor*

Minimal superkey is called **candidate key**
- *e.g. {ID} is a candidate key for instructor*

One of the candidate keys is selected to be the **primary key**

## Relational Query Languages - Relational Algebra

**Relational Operators**
- Union ($\cup$)
- Selection ($\sigma$)
- Projection ($\prod$)
- Cartesian Product ($\times$)
- Set Difference ($-$)

## Union ($\cup$)

Binary Operator

Union two relations

![Set union of relations r and s, which share the tuple (α, 2)](figures/02-set-union.svg)

## Set Difference ($-$)

Binary Operator

Set Difference two relations

![Set difference of relations r and s, which share the tuple (α, 2)](figures/02-set-difference.svg)

### Selection ($\sigma$)

Unary Operator

Selection picks rows with a predicate (condition)

With $\sigma_{A=B\wedge D>5}(r)$ among relation $r$, 

![Selection keeps the first and fourth rows of r](figures/02-selection.svg)

### Projection ($\prod$)

Unary Operator

Projection picks columns and removes duplicates

With relation $r$, $\prod_{A, C}(r)$ becomes

![Projection onto A and C collapses the two copies of (α, 1)](figures/02-projection.svg)

### Cartesian Prouct ($\times$)

Binary Operator

Cartesian Product generates all possible pairs

For relation $r, s$, $r\times s$ becomes:

![Every pairing of two rows in r with four rows in s](figures/02-cartesian-product.svg)

---

The five above operators are 5 fundamental relational operators, enough to write any query.

But for convenience, there are some derived operators.

### Set Intersection ($\cap$)

For relation $r, s$,

![Set intersection of relations r and s, which share the tuple (α, 2)](figures/02-set-intersection.svg)

### Natural Join ($\bowtie$)

$$
R \bowtie S = \pi_{R.a,\, R.b,\,\ldots}\!\left(\sigma_{R.a=S.a\,\land\, R.b=S.b\,\land\,\cdots}(R\times S)\right)
$$

Match on every common attribute and keep one copy of each shared column along with the unshared columns.

### Rename ($\rho$)

It changes the table's name:

$$
\rho_{\text{AFTER}}(\text{BEFORE})
$$

It is useful when the same table is used multiple times

Let there is a table $\text{PC}$:

![Parent and child pairs in PC](figures/02-parent-child.svg)

To find the grand-parents of 'Tom' with given PC, we have to use the table PC twice:

$$
\sigma_{\text{PC1.child}=\text{PC.parent}}(\rho_{\text{PC1}}(\text{PC})\times \text{PC})
$$

![PC1.child matches PC.parent at Mary, so Peter is Tom’s grandparent](figures/02-self-join.svg)

### Division ($\div$)

Binary Operator

Useful for expressing queries like:
- *Find students who have taken **all** CS courses*

For example, to find ID of students who take all 'Comp. Sci' courses,

![Students 20 and 30 took both Computer Science courses](figures/02-division.svg)

$$
\begin{aligned}
C &= \pi_{\text{c\_id}}\!\left(\sigma_{\text{dept\_name}=\text{“Comp. Sci.”}}(\text{Course})\right)\\
\text{Take}\div C &= \{(20),(30)\}
\end{aligned}
$$

Division $\div$ is reverse of cartesian product

It can be derived from fundamental operators:

$$
r\div s = \Pi_{(R - S)}(r)-\Pi_{(R-S)}[(\Pi_{(R-S)}(r)\times s) - r]
$$

### Aggregate Operation and Group By (G)

Unary Operator

For example,

$$
_{\text{dept\_name}}G_{\text{avg(salary)}}(\text{instructor})
$$

- Choose dept_name and calculate average salary for each dept name in instructor
- Leaves only attribute dept_name, avg(salary)

$$
G_{\text{count(ID)}}(\text{instructor})
$$

- Calculate the number of ID on whole table
- Remains only count(ID) (which is scalar)
