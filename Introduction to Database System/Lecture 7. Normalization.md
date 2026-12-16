# Functional Dependency

**Functional Dependency** is where a set of attributes, that is not a candidate key determines another set of attributes.
- *e.g. dept_name isn't candidate key, but it determines (building, budget) uniquely*

If there is a functional dependency, we need to <span class="blue">decompose</span> the table

## Decomposition

If we cannot construct the original employee relation with decomposed relation, this is **lossy decomposition**

### Lossy Decomposition

For example,

![A join on Kim yields two extra rows, shaded orange, after the employee table is split](figures/07-lossy-decomposition.svg)

It generates more column that is not appeared on the original table

### Lossless Decomposition

We say that if we join two decomposed table is equal to the original table, it is **lossless decomposition**

Let the relation $r$ is decomposed with a set of attributes $R_1$ and $R_2$

$$
\Pi_{R_1}(r)\bowtie \Pi_{R_2}(r)=r
$$

A lossy decomposition is:

$$
r\subset \Pi_{R_1}(r)\bowtie \Pi_{R_2}(r)
$$

---

**Normalization Theory**
Decide whether a particular relation $R$ is a not good form, that if $R$ can be losslessly decomposed with $R_1$ and $R_2$

Let $R$ be a relation schema

$$
\alpha\subseteq R,\;\beta\subseteq R
$$

The **functional dependency**

$$
\alpha\rightarrow \beta
$$

holds on if any tuples $t_1$ and $t_2$, the following establishes:

$$
t_1[\alpha]=t_2[\alpha]\Longrightarrow t_1[\beta]=t_2[\beta]
$$

**Functional dependency** is a <span class='red'>generalization of the notion of key</span> 

For keys,
- $K$ is a superkey for relation $R$ if and only if $K\rightarrow R$
- $K$ is a candidate key for $R$ if and only if
	- $K\rightarrow R$
	- for any $\alpha\subset K$, no $(K-\alpha)\rightarrow R$
	- Here, $K$ is minimal set of the element of superkey

**Functional dependency** is <span class='blue'>trivial</span> if $\alpha\supseteq \beta$
- $name\rightarrow name$
- $ID, name\rightarrow ID$
- $ID, name, salary\rightarrow salary$

## Closure of a set of Functional Dependencies

Three <span class='blue'>Armstrong's Axioms</span>:
- **Reflexivity**: if $\beta\subseteq \alpha$, then $\alpha\rightarrow \beta$
- **Augmentation**: if $\alpha\rightarrow \beta$, then $\gamma\alpha\rightarrow \gamma\beta$ (here, $\gamma$ is a new attribute)
- **Transitivity**: if $\alpha\rightarrow \beta$ and $\beta\rightarrow \gamma$, then $\alpha\rightarrow \gamma$

These rules are
- **sound** (correct) and **complete** (can generate all functional dependencies)

Additional rules hold:
- **Union**: if $\alpha\rightarrow \beta$ and $\alpha\rightarrow \gamma$, then $\alpha\rightarrow \beta\gamma$
- **Decomposition**: if $\alpha\rightarrow\beta\gamma$, then $\alpha\rightarrow\beta$ and $\alpha\rightarrow\gamma$
- **Pseudotransitivity**: if $\alpha\rightarrow\beta$ and $\gamma\beta\rightarrow \delta$, then $\alpha\gamma\rightarrow \delta$

## Dependency Preservation

Let $F_i$ bet the set of dependencies in $F^+$ for a relation $R_i$,
- A decomposition is <span class='red'>dependency preserving</span> if

$$
(F_1\cup F_2\cup \dots \cup F_n)^{+}=F^+
$$

It is different from <span class='blue'>lossless decomposition</span>!

### Boyce-Codd Normal Form (BCNF)

A relation schema R is in <span class='red'>BCNF </span>if for all functional dependencies in $F^+$ of the form $\alpha\rightarrow\beta$ follows at least one of these:
1. $\alpha\rightarrow\beta$ is trivial (*i.e.* $\beta\subseteq\alpha$)
2. $\alpha$ <span class='blue'>is a superkey for R</span>

For example, This is not a<span class='red'> BCNF</span>

![Department name determines building and budget](figures/07-department-dependency.svg)

$$
\text{dept\_name}\ \to\ (\text{building},\text{budget})
$$

- *dept_name* isn't a superkey but it determines *(building, budget)*

#### Decomposing a Schema into BCNF

If there is a non-trivial dependency $\alpha\rightarrow\beta$ causes a violation of BCNF,
We decompose R into
- $(\alpha\cup\beta)$
- $(R-(\beta-\alpha))$

So in previous example, we decompose inst_dept with:
- (dept_name, building, budget)
- (ID, name, salary, dept_name)

#### BCNF form may not be dependency preserving

Consider a schema:
	*dept_advisor(s_ID, i_ID, dept_name)*
With functional dependencies:
- $i\_ID\rightarrow dept\_name$
- $s\_ID,dept\_name\rightarrow i\_ID$

Here, $i\_ID$ is not a superkey so it decomposes into BCNF form:
- *(i_ID, dept_name)*
- *(s_ID, i_ID)*

(i_ID, dept_name) with functional dependency $i\_ID\rightarrow dept\_name$
(s_ID, dept_name) with functional dependency $\emptyset$

It can not recover the dependency $s\_ID, dept\_name\rightarrow i\_ID$
### Third Normal Form (3NF)

It allows some <u>redundancy</u>, but it is<span class='red'> lossless-join</span> and <span class='red'>dependency-preserving</span>

A relation schema R is in third normal form (3NF) if for all

$$
(\alpha\rightarrow \beta)\in F^+
$$

at least one of the following holds:
- $\alpha\rightarrow \beta$ is trivial (*i.e.* $\beta\subseteq\alpha$)
- $\alpha$ is a superkey for R
	- These two is the condition of <span class='blue'>BCNF</span>!
- <span class='red'>Each and every attribute</span> $A\in(\beta-\alpha)$ <span class='red'>is contained in a candidate key</span>
	- It called prime attribute

The third condition is a minimal relaxation of BCNF to ensure dependency preservation

With above example:
	*dept_advisor(s_ID, i_ID, dept_name)*
With functional dependencies:
- $i\_ID\rightarrow dept\_name$
- $s\_ID,dept\_name\rightarrow i\_ID$

And there are two candidate keys:
	*{s_ID, dept_name}* and *{s_ID, i_ID}*

For the first functional dependencies, *{dept_name} - {i_ID} = {dept_name}* and the attribute *dept_name* is in the candidate key (it is prime attribute)

So, the relation *dept_advisor* is in 3NF

For an instance table:

![Alice and Carol share a phone and address in the example relation](figures/07-third-normal-form.svg)

There are functional dependencies:
- *name, phone -> address*
	- Here, *{name, phone}* is superkey
- *name, address -> phone*
	- Here, *{name, address}* is superkey
- *address -> phone*
- *phone -> address*

It is not <span class='red'>BCNF</span> because:
- Functional dependency *address -> phone* but *address* is not a superkey
- Functional dependency *phone -> address* but *phone* is not a superkey

It is <span class='red'>3NF</span> because:
- *phone* is a prime attribute
- *address* is a prime attribute

What is wrong with the table?
- Repetition of information (123-4567, 10 Main St.)
- *name* can be Null

---

**Advantages** to <span class='red'>3NF</span> over<span class='red'> BCNF</span>
- It is <span class='blue'>dependency preserving</span>, without sacrificing <span class='blue'>lossless-join</span> guarantee
- Generally it provides more <span class='blue'>faster view</span> due to its <span class='blue'>dependency preserving</span> when two table are joined

**Disadvantages** to<span class='red'> 3NF</span>
- We may <span class='blue'>have to use Null values</span> to represent some of possible meaningful relationships
- Problem of <span class='blue'>repitition</span>

# Normalization

Benefits of normalization
- Less storage space
- Quicker updates
- Less data inconsistency
- Clearer data relationships
- Easier to add data
- Flexible structure

## Design Goals

Goal for a relational database design is:
- BCNF
- Lossless join
- Dependency Preservation

If we cannot achieve this, we must accept one of:
- Lack of dependency preservation (using <span class='red'>BCNF</span>)
- Redundancy due to use of <span class='red'>3NF</span>

**Overall Database Design Process**
When an<span class='blue'> E-R diagram is carefully designed</span>, the tables <span class='blue'>should not need further normalization</span>

## Denormalization for Performance

Join is the most expensive operation,

So we choose one of these:
1. Use denormalized relation containing some repetitive attributes
	- Faster lookup
	- Extra space and extra execution times for updates
	- Extra code
2. Use a materialized view (a physical table containing all the tuples of the result of the query)
	- Faster lookup
	- Extra space and extra execution times for updates
	- No extra code
