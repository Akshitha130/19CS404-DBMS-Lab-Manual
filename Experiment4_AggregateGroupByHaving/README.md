# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
<img width="1445" height="500" alt="image" src="https://github.com/user-attachments/assets/c513e39c-6691-4602-9fdc-00af5813242d" />


```
SELECT 
    SUBSTR(Email, INSTR(Email, '@')+1) AS EmailDomain,
    COUNT(*) AS TotalPatients
FROM Patients
GROUP BY EmailDomain;
```

**Output:**

<img width="1290" height="480" alt="image" src="https://github.com/user-attachments/assets/b71b794d-5582-4571-b463-7a3c2ea796c5" />


**Question 2**
---
<img width="1427" height="646" alt="image" src="https://github.com/user-attachments/assets/42875786-78c2-4471-9b44-e4c8767a73be" />


```
SELECT
    strftime('%H', AppointmentDateTime) AS HourOfDay,
    COUNT(*) AS TotalAppointments
FROM Appointments
GROUP BY HourOfDay
ORDER BY HourOfDay;
```

**Output:**

<img width="1276" height="646" alt="image" src="https://github.com/user-attachments/assets/93b10402-247a-45bc-9be0-57b19f086cf5" />


**Question 3**
---
<img width="1432" height="510" alt="image" src="https://github.com/user-attachments/assets/e133fc6c-7563-48ac-9609-8bb46f9f0514" />


```
SELECT Gender, COUNT(*) AS TotalPatients
FROM Patients
GROUP BY Gender;
```

**Output:**

<img width="1277" height="477" alt="image" src="https://github.com/user-attachments/assets/35ad304b-a84b-410b-867f-06c8fc177781" />


**Question 4**
---
<img width="1440" height="547" alt="image" src="https://github.com/user-attachments/assets/667dff11-abd3-42d7-8f45-88108762f9e7" />


```
SELECT COUNT(*) AS employees_in_california
FROM employee
WHERE city = 'California';
```

**Output:**

<img width="1280" height="431" alt="image" src="https://github.com/user-attachments/assets/4d680564-8534-47ea-a698-cc7bb270fa2d" />


**Question 5**
---
<img width="1430" height="541" alt="image" src="https://github.com/user-attachments/assets/420f6c4a-809c-4c83-b82a-cf8568dfde85" />


```
SELECT COUNT(*) AS COUNT
FROM customer
WHERE city = 'Noida';
```

**Output:**

<img width="1296" height="430" alt="image" src="https://github.com/user-attachments/assets/e325ed02-4b2c-4a15-ba01-40adfe95a09b" />


**Question 6**
---
<img width="1420" height="497" alt="image" src="https://github.com/user-attachments/assets/d1398e88-396d-4f24-88f3-6df28ae458d8" />

```
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age > 32;
```

**Output:**

<img width="1272" height="427" alt="image" src="https://github.com/user-attachments/assets/563e0aad-0f49-4f41-a347-27d5e5c521d4" />


**Question 7**
---
<img width="1431" height="547" alt="image" src="https://github.com/user-attachments/assets/511e910e-48e7-4c64-8231-27e1140d7323" />


```
SELECT name AS Employee_Name, age AS Age
FROM employee
ORDER BY age ASC
LIMIT 1;
```

**Output:**

<img width="1290" height="437" alt="image" src="https://github.com/user-attachments/assets/7b3511fe-f677-4015-bee0-1c74a7d9038b" />

**Question 8**
---
<img width="1422" height="577" alt="image" src="https://github.com/user-attachments/assets/239dac77-144b-41b3-be1b-fe86b4db28a7" />

```
SELECT occupation, SUM(workhour)
FROM employee1
GROUP BY occupation
HAVING SUM(workhour) > 20;
```

**Output:**

<img width="1280" height="567" alt="image" src="https://github.com/user-attachments/assets/41186079-0041-4c2d-a3da-7df06bc0b715" />


**Question 9**
---
<img width="1432" height="507" alt="image" src="https://github.com/user-attachments/assets/e06e706d-120b-4168-ab6f-14fff9e18586" />


```
SELECT jdate, AVG(workhour)
FROM employee1
GROUP BY jdate
HAVING AVG(workhour) < 10;
```

**Output:**

<img width="1275" height="461" alt="image" src="https://github.com/user-attachments/assets/c1250a91-3b12-4018-b540-7fbd7607e7e2" />


**Question 10**
---
<img width="1427" height="527" alt="image" src="https://github.com/user-attachments/assets/c1b4e6b1-e6e9-43c3-aa4b-6727c27afff3" />


```
SELECT category_id, COUNT(*) AS COUNT
FROM products
WHERE category_id > 2
GROUP BY category_id;
```

**Output:**

<img width="1280" height="456" alt="image" src="https://github.com/user-attachments/assets/ba618fc4-344e-4de0-9898-f71395c45c9b" />

## GRADE

<img width="1381" height="107" alt="image" src="https://github.com/user-attachments/assets/d6693218-62ee-49ea-b300-9ee72d9f4550" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
