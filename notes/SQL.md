### What is SQL? 

SQL - Structured Query Langauge
A programming language used for storing and managing data in relational databases. 

You can add, change, delete, find and retrieve data from a relational database with SQL. 

It enforces data intergrity and includes many security fetaures like support for user authentication and data encryption.

It is based on commands kn own as SQL staments/ queries. 

##### Commands 

###### create the database 
CREATE DATABASE my_database; 
###### create tables 
CREATE TABLE products (
  id SERIAL,
  name VARCHAR(255)
);

The standard naming convention for table and column names is snake case, writing words in lowercase and separating them with an underscore (_). For example: delivery_orders

#### WHat are basic data types in SQL? 

To define a table in SQL, you need to specify the data type of each column

##### There are six popular categories of data types in SQL:

- Numeric, such as INTEGER, FLOAT, SERIAL, and DECIMAL.
- Date and time, such as TIMESTAMP, DATE, and TIME.
- Character and string. These include CHAR, VARCHAR, and TEXT.
- Unicode, including NTEXT, and NVARCHAR. These are used to make sure that text will be stored and retrieved correctly, regardless of the characters' origin.
- Binary, used to store non-textual data, like images, audio, and video files.
- And other miscellaneous data types, such as XML and TABLE.

For numeric values, we have INTEGER data type: 

 ___units_sold INTEGER___ - we basically assign this data type to a unit_sold column

 We can also create colums using the __SERIAL__ keyword - 
 ___id SERIAL___

 While it's not a true data type, the column will and integer type, will not allow NULL, and automatically increment when rows are added. 

 In MySQL we use __AUTO_INCREMENT__ attribute
 ___id INT AUTO_INCREMENT___

 Sometime , you might need to represent text or sequence of characters. For this you can use __VARCHAR__ type. This data type is used for a variable string length, and you can set the maximum character length in the parenthesis: 

 ___name VARCHAR(50)___
Here we define a name colummn, where the values can be up to 50 characters long.

But if you need to store strings of any length you can use: 
___name TEXT___

In addidtion to numbers and strings, it's common to store dates and times. 

For example, you want to store date of each event in a specific format. You want to first start with the date 
___event_date DATE___
Then time
___start_time TIME___
The __TIMESTAMP__ data type combines both of them
___ecent_timestamp TIMESTAMP___
ANd finally, if you need to store a boolean 
___is_active BOOLEAN___

#### How Do You Insert and View Data in a Table?

To insert anything into a table, you first need to create the table 

```
CREATE TABLE dogs(
  id SERIAL,
  name VARCHAR(100),
  age INTEGER
);

```

We use INSERT INTO statement . This is the safest option because you specify the columns explicitly and you can also add multiple records

```
INSERT INTO dogs (name, age)
VALUES ('Gino', 3),
    ('Khumo', 7);

```

If you need to query all the information from the dogs tables, you need to write SELECT, followed by an sdterisk then FROM and the name of the table. The * represents 'all columns' and you will get all the data in the table

```
SELECT *
FROM dogs;
```

To query specific columns, you can write the names of the columns in the command. Below, you will only get the name and age columns


```
SELECT name, age
FROM dogs;
```

Sometimes you have conditions. This will only show the results of dogs who are less than 3 years old and you can use different operators for different conditions

```
SELECT *
FROM dogs
WHERE age < 3;
```

If you are just trying to find the age of 'Gino', you can use the equals (=) comparison operator:

```
SELECT age
FROM dogs
WHERE name = 'Gino';
```

#### What Are Primary and Foreign Keys in SQL, and How Do They Work?
 
 In SQL, primary keys and foreign keys are used to establish relationships between tables.

A table can only have one primamry key. 
Values in the primary key cannot be NULL
And you just need to add PRIMARY KEY after the data type
To make a column the primary key of your table, add PRIMARY KEY after the data type 
```
CREATE TABLE students (
  student_id SERIAL PRIMARY KEY,
  name VARCHAR(100)
);
```
A composite primary key is for when a table doesn't have a single unique column to identify the row. In this case, you can use a combination of two or more columns as the primary key that, together, are unique.

```
CREATE TABLE table_name (
  column1 data_type column_constraint,
  column2 data_type column_constraint,
  column3 data_type column_constraint,
  ...
  PRIMARY KEY (column1, column2)
);
```

Now, __FOREIGN KEYS__ are a set of columns in a table taht references the primary key of another table. 

```
CREATE TABLE customers (
  customer_id SERIAL PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  ...
);

CREATE TABLE orders (
  order_id SERIAL PRIMARY KEY,
  customer_id INTEGER,
  ...
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

The primary key of the customers table is customer_id and the primary key of the orders table is order_id.

But notice that there is also a customer_id column in the orders table.

Why are we storing customer information in the orders table?

We do this to create a relationship between the customers and orders tables. Each order will store the ID of the customer who submitted it.

To create the relationship between the tables, we will make the customer_id column in the orders table a foreign key that references the customer_id column in the customers table:

```
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
```

#### What Are the Different Types of Relationships in a Relational Database?

FIVE MAIN TYPES OF RELATIONS:

- one-to-one
    - when each record in the first table can be associated with at most one record in the second table and vice versa.
- one-to-many
    - when one record in a table can be related to one or more records in another table
- many-to-one
    - like many orders can be related to one person 
- many-to-many
    - when a record in a table can be related to multiple records in another table and vice versa.
    - Implementing this type of relationship is a little bit more complex because the relational model at its core doesn't support many-to-many relationships directly.

        To handle this, you would usually create an intermediate table, also known as a junction table.

        This table solves these initial limitations by transforming the many-to-many relationship into two one-to-many relationships.
        It creates a one-to-many relationship between the first table and the junction table and a one-to-many relationship between the second table and the junction table.
- and self-referencing relationships(recursive relationships)

#### What Are the Different Ways to Join Tables?

There are several variants of the JOIN operation, including:

- INNER JOIN - filters the result to include only rows where the values in the joining columns that you specify are equal in both tables. 
- FULL OUTER JOIN - returns all rows from both tables.
- LEFT OUTER JOIN - used to get all the records from the left table and the matching information from the right table for each row of the left table.
- RIGHT OUTER JOIN - we get all the records from the right table and the matching information from the left table for each row of the right table.
- SELF JOIN - allows you to join the table with itself. You can think of it as joining two copies of the same table. This is helpful for comparing different rows within the same table.
- CROSS JOIN - joins every row from the first table with every row of the second table. Therefore, it generates all possible row combinations. This operation doesn't need any conditions to join the tables.