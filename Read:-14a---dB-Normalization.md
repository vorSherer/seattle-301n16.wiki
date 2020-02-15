2020-02-14

### RESOURCES:
**Database Normalization (Explained in Simple English)** <br>
https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/ <br>
**Learn about the First Normal Form and Database Design** <br>
https://www.essentialsql.com/get-ready-to-learn-sql-8-database-first-normal-form-explained-in-simple-english/ <br>
**Database Second Normal Form Explained in Simple English** <br>
https://www.essentialsql.com/get-ready-to-learn-sql-10-database-second-normal-form-explained-in-simple-english/ <br>
**Database Third Normal Form Explained in Simple English** <br>
https://www.essentialsql.com/get-ready-to-learn-sql-11-database-third-normal-form-explained-in-simple-english/ <br>

### DEFINITION:
Database normalization is a process used to organize a database into tables and columns. <br>
A table should be about a specific topic, with only supporting topics included. By limiting a table to one purpose you reduce the number of duplicate data contained within your database. This eliminates some issues stemming from database modifications.

#### Reasons for Database Normalization: 
There are three main reasons to normalize a database; <br>
1. to minimize duplicate data, 
1. to minimize or avoid data modification issues, and 
1. to simplify queries. 

#### Data Duplication and Modification Anomalies:
Duplicated information presents two problems: <br>
1. It increases storage and decrease performance.
1. It becomes more difficult to maintain data changes.

There are three modification anomalies that can occur: <br>
_**Insert Anomalies**_ - In a database that has not been normalized, trying to add a new record with only partial information must await having information for all of the fields in the table (most especially the field connected to the Primary Key of the table) before it can be accomplished. <br>
_**Update Anomalies**_ - If duplicate data appears in various rows (records) throughout the Table and that information changes, if those changes don't get applied to all instances (i.e., on all affected records), then inconsistencies occur in the database. <br>
_**Deletion Anomalies**_ - In a database that has not been normalized, deleting a record could remove information that doesn't exist elsewhere in the database, but should.

#### Search and Sort Issues:
If the same data value can exist in more than one field of a record, one must search multiple fields to find all matching records.  This leads to more complex queries, extra processing time, as well as lost space due to the duplication of data.

#### The Definition of Database Normalization: 
Fundamentally, there are **three common forms of database normalization: 1st, 2nd, and 3rd normal form.** They are also abbreviated as **1NF, 2NF,** and **3NF** respectively. Other forms exist, but most are advanced and specialized. 
The forms are _**progressive**_, meaning that to qualify for 3rd normal form a table must first satisfy the rules for 2nd normal form, and 2nd normal form must adhere to those for 1st normal form. 

#### 1NF, 2NF and 3NF Defined:
_**First Normal Form**_ – The information is stored in a _**relational table**_ with each column containing _**atomic values**_. There are no repeating groups of columns. <br>
Tables _cannot contain sub-columns_ in the first normal form. That is, you cannot list multiple cities in one column and separate them with a semi-colon. <br>
_When a value is **atomic**, the values cannot be further subdivided._  For example, the value “Chicago” is atomic; whereas “Chicago; Los Angeles; New York” is not. <br>
Related to this requirement is the concept that a table _should not contain repeating groups of columns_ such as Customer1Name, Customer2Name, and Customer3Name.

_**Second Normal Form**_ – The table is in first normal form _**and**_ _all the columns depend on the table’s **primary key**._ <br>
The reason we place tables in 2nd normal form is to narrow them to a single purpose. <br>
This stems from the _**primary key**_ identifying the main topic at hand, such as identifying buildings, employees, or classes, and the columns, serving to add meaning through descriptive attributes. An EmployeeID isn’t much on its own, but add a name, height, hair color and age, and now you’re starting to describe a real person. <br>
The **primary key** provides a means to uniquely identify each row in a table. When we talk about _columns depending on the primary key_, we mean, that in order to find a particular value, such as what color is Kris’ hair, you would first have to know the primary key, such as an EmployeeID, to look up the answer. <br>
Once you identify a table’s purpose, then look at each of the table’s columns and ask yourself, _**“Does this column serve to describe what the primary key identifies?”**_ <br>
If you answer “yes,” then the column is dependent on the primary key and belongs in the table. <br>
If you answer “no,” then the column _should be moved different table_.

_**Third Normal Form**_ – the table is in second normal form _**and**_ _all of its columns are not transitively dependent on the primary key_. What does non-transitively dependent mean? 
#### Transitive
When something is _**transitive**_, then a meaning or relationship is _the same in the middle as it is across the whole_.  The prefix trans means “across.”  When something is transitive, then if something applies from the beginning to the end, it also applies from the middle to the end.  In general, if **A** is greater than **B**, and **B** is greater than **C**, then it follows that **A** is greater than **C**. <br>
#### Dependence
**_An object has a dependence on another object when it relies upon it._**  In the case of databases, when we say that a column has a dependence on another column, we mean that the value can be derived from the other.  For example, my age is dependent on my birthday.  Dependence also plays an important role in the definition of the second normal form. <br>
#### Transitive Dependence
Think of transitive dependence to mean **_a column’s value relies upon another column through a second intermediate column._** This can be generalized as being three columns:  **A**, **B** and **PK**.  If the value of **A** relies on **PK**, and **B** relies on **PK**, and **A** also relies on **B**, then you can say that **A** relies on **PK** though **B**.  That is **A** is transitively dependent on **PK**. <br>
#### Non-Transitive Dependence
To be non-transitively dependent, then, means that **all the columns are dependent on the primary key** (a criteria for 2nd normal form) **and no other columns in the table.**
