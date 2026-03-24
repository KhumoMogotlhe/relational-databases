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
    