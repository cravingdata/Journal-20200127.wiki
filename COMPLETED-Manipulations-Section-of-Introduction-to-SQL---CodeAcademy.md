20200127 

Review
Congratulations! We’ve learned six commands commonly used to manage data stored in a relational database and how to set constraints on such data. What can we generalize so far?

SQL is a programming language designed to manipulate and manage data stored in relational databases.

A relational database is a database that organizes information into one or more tables.
A table is a collection of data organized into rows and columns.
A statement is a string of characters that the database recognizes as a valid command.

CREATE TABLE creates a new table.
INSERT INTO adds a new row to a table.
SELECT queries data from a table.
ALTER TABLE changes an existing table.
UPDATE edits a row in a table.
DELETE FROM deletes rows from a table.

________________________________________________________________________________________________________________
20200127 

Review
Congratulations!

We just learned how to query data from a database using SQL. We also learned how to filter queries to make the information more specific and useful.

Let’s summarize:

SELECT is the clause we use every time we want to query information from a database.
AS renames a column or table.
DISTINCT return unique values.
WHERE is a popular command that lets you filter the results of the query based on conditions that you specify.
LIKE and BETWEEN are special operators.
AND and OR combines multiple conditions.
ORDER BY sorts the result.
LIMIT specifies the maximum number of rows that the query will return.
CASE creates different outputs.

________________________________________________________________________________________________________________

MODULE COMPLETED - WRITING QUERIES

________________________________________________________________________________________________________________
PROJECT PRACTICE - "World Populations SQL Practice"

> -- This is the first query:

> SELECT DISTINCT population from population_years
> WHERE country = "Gabon"
> LIMIT 1;

> -- lowest population 
> SELECT DISTINCT country from population_years
> WHERE year = 2005
> ORDER BY population ASC
> LIMIT 10;

> -- distinct countries 
> SELECT DISTINCT country from population_years
> WHERE year = 2010 AND population > 100;

> -- word 'islands'
> SELECT DISTINCT country from population_years
> WHERE country LIKE '%Islands%';

> -- indonesia 
> SELECT population from population_years
> WHERE 
>   country = 'Indonesia' 
>   and year = 2000; 

> SELECT population from population_years
> WHERE 
>   country = 'Indonesia' 
>   and year = 2010; 

________________________________________________________________________________________________________________
20200127 

You earned an achievement!
Completed Project RPA Fraud Detection

________________________________________________________________________________________________________________
20200127 

-- CODE OF WORK
https://gist.github.com/ad7ac9ebc35cb23787a008b7b28bfd5e

________________________________________________________________________________________________________________
20200127 

You earned an achievement!
Completed Project RPA Customer Segmentation

________________________________________________________________________________________________________________
20200127 - DAVIE'S BURGER SUBWAY AD

https://gist.github.com/b9684cd89515ecd6f349fe6986ac0169

________________________________________________________________________________________________________________
20200127

Module Completed: Queries Projects and Applications

________________________________________________________________________________________________________________
20200127 - Aggregate Functions Practice 

https://gist.github.com/9991827823e3098916a3a198457a1c55

________________________________________________________________________________________________________________
20200127 

You earned an achievement!
Lesson Completed: Code Challenge: Aggregate Functions

________________________________________________________________________________________________________________
20200201

You earned an achievement!
Completed Project How to Hack Hacker News

________________________________________________________________________________________________________________
20200201

You earned an achievement!
Completed Project The Metropolitan Museum of Art

________________________________________________________________________________________________________________
20200201
You earned an achievement!
Completed Project Cryptocurrency Exchange

________________________________________________________________________________________________________________
20200202
You earned an achievement!
Lesson Completed: Multiple Tables

________________________________________________________________________________________________________________
20200202
You earned an achievement!
Milestone Completed: SQL: Intermediate

________________________________________________________________________________________________________________
20200205
You earned an achievement!
Module Completed: Go Off-Platform

________________________________________________________________________________________________________________
20200205
You earned an achievement!
Milestone Completed: Go Off-Platform with SQL

________________________________________________________________________________________________________________
20200208
You earned an achievement!
Lesson Completed: Usage Funnels