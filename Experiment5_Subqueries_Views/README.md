# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
<img width="1505" height="717" alt="image" src="https://github.com/user-attachments/assets/07e3e768-ff77-47b5-b92c-7b14a093dc71" />

```
SELECT * 
FROM CUSTOMERS 
WHERE SALARY < 2500;
```

**Output:**

<img width="1332" height="587" alt="image" src="https://github.com/user-attachments/assets/b51934be-a324-4c6a-bc92-6f25becb2240" />

**Question 2**
---
<img width="1487" height="617" alt="image" src="https://github.com/user-attachments/assets/7dac49f3-7743-49be-9d87-0529acff543a" />


```
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    WHERE phone IS NOT NULL
    GROUP BY phone
    HAVING COUNT(*) = 1
);

```

**Output:**

<img width="1330" height="571" alt="image" src="https://github.com/user-attachments/assets/a4a64550-85ab-4838-974e-a0f58b38ad50" />


**Question 3**
---
<img width="1487" height="667" alt="image" src="https://github.com/user-attachments/assets/57e388b4-e7a2-4962-acbc-76c4a068f2ef" />


```
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 1000000
);

```

**Output:**

<img width="1325" height="547" alt="image" src="https://github.com/user-attachments/assets/3ff24704-ba4c-4d94-92fc-d98f973306d6" />


**Question 4**
---
<img width="1490" height="602" alt="image" src="https://github.com/user-attachments/assets/ce8e4f78-0dee-4d97-b79f-ec0361d1a876" />


```
SELECT name, city
FROM customer
WHERE city IN (
    SELECT city
    FROM customer
    WHERE id IN (3, 7)
);
```

**Output:**

<img width="1337" height="580" alt="image" src="https://github.com/user-attachments/assets/8940aa7a-cb8a-4f1d-8a7d-cf5504ef8462" />


**Question 5**
---
<img width="1482" height="711" alt="image" src="https://github.com/user-attachments/assets/3ca26c65-6fa8-42ff-acac-1d3297b5e5e0" />


```
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 250000
);
```

**Output:**

<img width="1327" height="640" alt="image" src="https://github.com/user-attachments/assets/e48f533c-2d63-40a3-8f11-972451a967ad" />


**Question 6**
---
<img width="1485" height="762" alt="image" src="https://github.com/user-attachments/assets/cda31348-a15b-4e6d-ad9c-21c5412ae0cb" />


```
SELECT * 
FROM CUSTOMERS 
WHERE AGE < 30;
```

**Output:**

<img width="1362" height="702" alt="image" src="https://github.com/user-attachments/assets/57aeb74b-b860-4284-a7e6-be2181b7b904" />


**Question 7**
---
<img width="1481" height="761" alt="image" src="https://github.com/user-attachments/assets/39446e7d-d048-4300-b6ce-f87c019a650d" />


```
SELECT * 
FROM CUSTOMERS 
WHERE SALARY > 1500;

```

**Output:**

<img width="1332" height="712" alt="image" src="https://github.com/user-attachments/assets/88067cea-ac0a-4aba-baf9-5d3e9003cfa0" />

**Question 8**
---
<img width="1482" height="656" alt="image" src="https://github.com/user-attachments/assets/2eaa9dbd-fac2-495f-9d1e-071bda64b098" />


```
SELECT *
FROM GRADES
WHERE (subject, grade) IN (
    SELECT subject, MAX(grade)
    FROM GRADES
    GROUP BY subject
);

```

**Output:**

<img width="1332" height="562" alt="image" src="https://github.com/user-attachments/assets/05b1e749-0adf-465c-ad48-1ef52dd798ca" />


**Question 9**
---
<img width="1486" height="756" alt="image" src="https://github.com/user-attachments/assets/2199aed9-9dae-4439-ac6c-eb960bb67275" />


```
SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(c.customer_id) > 1;
```

**Output:**

<img width="1327" height="587" alt="image" src="https://github.com/user-attachments/assets/bf3d2156-57df-4fd0-a1f3-3ea4e1c48fbf" />


**Question 10**
---
<img width="1482" height="616" alt="image" src="https://github.com/user-attachments/assets/17c953f1-9c6e-4314-96fe-63e7ff00646b" />


```
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM orders
    WHERE customer_id = 3007
);
```

**Output:**

<img width="1322" height="562" alt="image" src="https://github.com/user-attachments/assets/d668c4a4-fd01-4b8a-ad77-2a69705a7092" />


## GRADE

<img width="1405" height="77" alt="image" src="https://github.com/user-attachments/assets/c9220be0-db00-4b6e-ae86-537d6e12e6ab" />


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
