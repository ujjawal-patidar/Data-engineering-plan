**SELECT, WHERE, ORDER BY — the foundation of every query**

***SELECT***
SELECT column_name
FROM table_name;

SELECT name, salary
FROM employees;

SELECT *
FROM employees;

***WHERE***
SELECT columns
FROM table
WHERE condition;

SELECT *
FROM employees
WHERE salary > 60000;


**ORDER BY**

SYNTAX:-

SELECT columns
FROM table
ORDER BY column ASC|DESC;


example:-

SELECT name, salary
FROM employees
ORDER BY salary DESC;

Sorts by:
1. City
2. Salary inside each city

SELECT *
FROM employees
ORDER BY city, salary DESC;

SELECT customer_id, revenue
FROM sales
WHERE purchase_date = '2026-01-01'
ORDER BY revenue DESC;







FROM        -> which table
WHERE       -> remove unwanted rows
SELECT      -> remove unwanted columns
ORDER BY    -> any column, but if you have used distinct then you can order by only selected columns



**JOINS**
A JOIN connects tables using a related column.

How JOINS internally works:
1. Step 1 — Load Tables
2. Step 2 — Choose Join Algorithm
    - Nested Loop Join    , check whole table B for one row of table A  - O(n^2)
    
    - Hash Join      , O(1) look up
        - take smaller table 
        - create it hash   key -> value
        - Now scan bigger table can check the match in hash and output the rows   
    
    - Merge Join    , O(n)
        - when join column is sorted in both tables

*INNER JOIN*
👉 Only matching rows from BOTH tables.

SELECT name, amount
FROM customers
INNER JOIN orders
ON customers.id = orders.customer_id;


*LEFT JOIN*
👉 Keep ALL rows from LEFT table
👉 Match from right if possible

SELECT name, amount
FROM customers
LEFT JOIN orders
ON customers.id = orders.customer_id;

*RIGHT JOIN*
👉 Keep ALL rows from RIGHT table
👉 Match from left if possible

SELECT name, amount
FROM customers
RIGHT JOIN orders
ON customers.id = orders.customer_id;


**FULL JOIN**
👉 Keep ALL rows from RIGHT table and left also

SELECT *
FROM customers
LEFT JOIN orders
ON customers.id = orders.customer_id

UNION

SELECT *
FROM customers
RIGHT JOIN orders
ON customers.id = orders.customer_id;



**Aggregate Functions**
👉 They scan multiple rows and produce a single value

SELECT SUM(salary)
FROM employees;


**GROUP BY**
👉 GROUP BY = split rows into buckets
👉 Then apply aggregates per bucket

SELECT dept, SUM(salary)   *NULL ignored*
FROM employees
GROUP BY dept;

SELECT count(*)      *NULL counted*
from emp

SELECT AVG(Salary)      *NULL ignored*
from emp

**HAVING**
What happens:
- GROUP BY runs first
- Aggregates computed
- HAVING filters groups

So HAVING is like:
👉 WHERE for groups

SELECT dept, SUM(salary)
FROM employees
GROUP BY dept
HAVING SUM(salary) > 2000;

*Note: if you use where first the unwanted row will filter out then grouping happens*
*Also for optimization give index to the column by which you will group by, also use where for optimization*
*Also use count(*) instead of count(column)*

**Difference b/w Count(*) and count(column)**
👉 COUNT(*) just counts rows                 -> it counts null values, faster as it just count rown not check for value
👉 COUNT(column) must also check for NULLs   -> checking overhead, it not count the NULL values






**NULL handling: IS NULL, COALESCE, NULLIF — nulls break everything if you don’t handle them**

=> Because NULL is not a value its a state so we need special syntax

*to check for NULL (you can't is = NULL to check)*
WHERE salary IS NULL

WHERE salary IS NOT NULL

**COALESCE**
Returns the first NON-NULL value.

SELECT COALESCE(salary, 0)
FROM employees;

COALESCE(bonus, salary, 0)
if bonus is null, "", false
else salary null
else 0


COALESCE(price,0) * COALESCE(quantity,0)   instead of price * quantity which can produce NULL if anyone NULL


**NULLIF**
Returns NULL if two values are equal.
Otherwise returns the first value.

SELECT revenue / NULLIF(cost, 0)
FROM finance;

*means if cost is 0 it gets divide by NULL and will give result NULL not error, if not 0 cost the simply divide by cost*


**CASE Statement**
if-else contition

CASE column
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ELSE result
END


example:

SELECT name,
CASE dept
    WHEN 'IT' THEN 'Tech'
    WHEN 'HR' THEN 'People'
    ELSE 'Other'
END AS dept_group
FROM employees;




SUBQUERY  VS  CTE

🔹 Subquery
A query inside another query.

SELECT name
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);


CTE - Common table expression
A named temporary result defined with WITH.

WITH avg_sal AS (
    SELECT AVG(salary) AS a
    FROM employees
)
SELECT name
FROM employees
WHERE salary > (SELECT a FROM avg_sal);

