2020-01-25

A database is simply a collection of organized data. 
Software which is used to manage a digital database is called a **Database Management System (DBMS)**.
**SQL** stands for **Structured Query Language**.  It is a language for interacting with databases

While DBMS’s differ in the command subset they provide, the classifications below are typically common to all of them.<br>
• **Data Definition Language (DDL)** : _CREATE TABLE, ALTER TABLE, DROP TABLE etc._<br>
	These commands allow you to create or modify your database structure.<br>
• **Data Manipulation Language (DML)** : _INSERT, UPDATE, DELETE_<br>
	These commands are used to manipulate data stored inside your database.<br>
• **Data Query Language (DQL)** : _SELECT_<br>
	Used for querying or selecting a subset of data from a database.<br>
• **Data Control Language (DCL)** : _GRANT, REVOKE etc._<br>
	Used for controlling access to data within a database, commonly used for granting user privileges.<br>
• **Transaction Control Commands** : _COMMIT, ROLLBACK etc._<br>
	Used for managing groups of statements as a unit of work.<br><br>
Besides these, your database management system may give you other sets of commands to work more efficiently or to provide extra features. 

A table in a relational database is nothing but a matrix of data where the _**columns describe the type of data**_ and the _**row contains the actual data to be stored**_. 

The formal term for a column in a database is a _**field**_ and a row is known as a _**record**_.

Just like programming languages, SQL also has _**data types**_ to define the kind of data that will be stored in its fields. 

In SQL, the _**database schema**_ is what describes the structure of each table, and the datatypes that each column of the table can contain. This _fixed structure_ is what allows a database to be efficient, and consistent despite storing huge numbers of rows (records).

When UPDATING or DELETING content in a TABLE, take extra care because _the changes cannot be undone!_ One helpful tip is to _**always write the constraint first**_ and _**test it in a SELECT query**_ to make sure you are updating the right rows, and only then writing the column/value pairs to update. It may take a little longer, but not as long as trying to rebuild the data lost!

Well, that's a brief overview of some of the "(data)Basics"!  Happy Coding!
