# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="1472" height="376" alt="image" src="https://github.com/user-attachments/assets/19cb886c-5ab1-4232-80b7-2ac6abe5b1e7" />


```
SELECT s.name
FROM salesman s
LEFT JOIN customer c ON s.salesman_id = c.salesman_id
WHERE c.city = 'New York';
```

**Output:**

<img width="1326" height="511" alt="image" src="https://github.com/user-attachments/assets/c6fdf97c-b6d4-4d66-9944-1f74c8f766b8" />


**Question 2**
---
<img width="1485" height="560" alt="image" src="https://github.com/user-attachments/assets/7bc77d5c-344d-453d-8e62-6bc7cc9f68ac" />


```
SELECT c.cust_name, s.commission
FROM customer c
LEFT JOIN salesman s ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1326" height="846" alt="image" src="https://github.com/user-attachments/assets/c105cb7d-4698-402d-a2ef-a62b33757c69" />

**Question 3**
---
<img width="1477" height="645" alt="image" src="https://github.com/user-attachments/assets/740aee88-5b00-4d26-a61e-67c7ec67992c" />

```
SELECT c.cust_name, c.city, c.grade, s.name AS Salesman, s.city
FROM customer c
LEFT JOIN salesman s ON c.salesman_id = s.salesman_id
ORDER BY c.customer_id ASC;
```

**Output:**

<img width="1290" height="852" alt="image" src="https://github.com/user-attachments/assets/93d1cb72-243f-4a54-bfaf-e042a98417b3" />

**Question 4**
---
<img width="1482" height="827" alt="image" src="https://github.com/user-attachments/assets/9eeecdc0-5f74-4a90-ada5-daf9f795fe59" />


```
SELECT 
    o.ord_no, 
    o.purch_amt, 
    o.ord_date, 
    c.cust_name, 
    c.city AS customer_city, 
    c.grade, 
    s.name AS salesman_name, 
    s.city AS salesman_city, 
    s.commission
FROM orders o
JOIN customer c ON o.customer_id = c.customer_id
JOIN salesman s ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1307" height="827" alt="image" src="https://github.com/user-attachments/assets/d2c51a8a-d13b-497a-99dc-3fb07cf5d311" />

**Question 5**
---
<img width="1477" height="837" alt="image" src="https://github.com/user-attachments/assets/eda57d06-92cf-47ad-b2d8-bcf87fffdde5" />


```
SELECT p.*, d.specialization AS doctor_specialization
FROM patients p
INNER JOIN doctors d ON p.doctor_id = d.doctor_id;
```

**Output:**

<img width="1331" height="680" alt="image" src="https://github.com/user-attachments/assets/bb6b3f89-04fc-43d9-8743-d774977a866c" />


**Question 6**
---
<img width="1487" height="757" alt="image" src="https://github.com/user-attachments/assets/9b920e27-1db7-4845-834f-35823ec40279" />


```
SELECT p.*
FROM patients p
INNER JOIN test_results tr ON p.patient_id = tr.patient_id
WHERE tr.test_name IN ('Blood Test', 'Blood Pressure')
  AND tr.result NOT LIKE '%Normal%';
```

**Output:**

<img width="1322" height="537" alt="image" src="https://github.com/user-attachments/assets/86f07ffa-d6e6-41c5-b2aa-0b592a97ea61" />

**Question 7**
---
<img width="1486" height="792" alt="image" src="https://github.com/user-attachments/assets/57ce26c2-a26a-4911-9ca9-f8d0c8eeb86c" />


```
SELECT 
    o.ord_no, 
    o.ord_date, 
    o.purch_amt, 
    c.cust_name AS "Customer Name", 
    c.grade, 
    s.name AS "Salesman", 
    s.commission
FROM orders o
INNER JOIN customer c ON o.customer_id = c.customer_id
INNER JOIN salesman s ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1312" height="832" alt="image" src="https://github.com/user-attachments/assets/b0452393-38c3-458f-9302-b153d58ff4e6" />


**Question 8**
---
<img width="1480" height="772" alt="image" src="https://github.com/user-attachments/assets/858c933d-ae92-4206-8ff4-6f7f004c14a7" />

```
SELECT 
    c.cust_name, 
    c.city, 
    o.ord_no, 
    o.ord_date, 
    o.purch_amt AS "Order Amount"
FROM customer c
LEFT OUTER JOIN orders o ON c.customer_id = o.customer_id
ORDER BY o.ord_date ASC;
```

**Output:**

<img width="1311" height="832" alt="image" src="https://github.com/user-attachments/assets/36f88168-d7b8-4001-953c-41f800204219" />


**Question 9**
---
<img width="1482" height="837" alt="image" src="https://github.com/user-attachments/assets/6686a9bb-560f-4917-99f1-976afad820b1" />


```
SELECT 
    c.cust_name AS "Customer Name", 
    c.city, 
    s.name AS "Salesman", 
    s.city, 
    s.commission
FROM customer c
INNER JOIN salesman s ON c.salesman_id = s.salesman_id
WHERE c.city <> s.city
  AND s.commission > 0.12;
```

**Output:**

<img width="1320" height="732" alt="image" src="https://github.com/user-attachments/assets/d33fab41-21d8-4547-bf60-aba9e328bd43" />


**Question 10**
---
<img width="1477" height="732" alt="image" src="https://github.com/user-attachments/assets/a0718dc7-920b-41f9-8b80-4c2fcfd82679" />


```
SELECT p.*
FROM patients p
INNER JOIN test_results tr ON p.patient_id = tr.patient_id
WHERE tr.test_date BETWEEN '2024-03-01' AND '2024-03-31';
```

**Output:**

<img width="1330" height="521" alt="image" src="https://github.com/user-attachments/assets/4ce2f2f5-5700-4259-b42b-8d1fd91b4f95" />


## GRADE

<img width="1387" height="77" alt="image" src="https://github.com/user-attachments/assets/61e9d491-fc03-41e9-bae8-73e1f4ebd16c" />

## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
