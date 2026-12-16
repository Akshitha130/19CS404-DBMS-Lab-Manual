# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**


<img width="1432" height="581" alt="image" src="https://github.com/user-attachments/assets/427509a4-0ee9-4ca0-a844-32998ef6a50f" />


```
UPDATE Products
SET sell_price = ROUND(sell_price * 1.1)
WHERE supplier_id = 6;
```

**Output:**


<img width="1297" height="660" alt="image" src="https://github.com/user-attachments/assets/063dcf52-acbd-442e-a9e0-5b2646e79830" />









**Question 2**













<img width="1447" height="172" alt="image" src="https://github.com/user-attachments/assets/55f88bb5-c1d4-4a83-b97c-4e66f0cc7469" />


```
UPDATE customer
SET grade = 5
WHERE city = 'Chennai';
```


**Output:**


<img width="1275" height="596" alt="image" src="https://github.com/user-attachments/assets/aae64225-c8d2-4583-b14c-d85511d5bce5" />



**Question 3**









<img width="1447" height="817" alt="image" src="https://github.com/user-attachments/assets/86e052fa-b53e-41e5-aca0-6734845ccf29" />


```
UPDATE employees
SET salary = salary + 500,
    email = 'updated'
WHERE job_id = 'SA_REP'
  AND commission_pct > 0.15;
```



**Output:**

<img width="1260" height="632" alt="image" src="https://github.com/user-attachments/assets/da8d9601-0931-4357-b49c-c2e0d9c94185" />










**Question 4**













<img width="1427" height="592" alt="image" src="https://github.com/user-attachments/assets/a72f281a-3e18-42e1-8897-18c9ee0de838" />










```
UPDATE sales
SET total_sell_price = quantity * sell_price
WHERE product_id = 10;
```


**Output:**



<img width="1267" height="612" alt="image" src="https://github.com/user-attachments/assets/e94f00da-2768-4040-83ca-628af07ac933" />

















**Question 5**








<img width="1427" height="821" alt="image" src="https://github.com/user-attachments/assets/60ec8f8e-3a79-4b85-9309-74151fa7d09a" />














```
UPDATE SALES
SET sell_price = sell_price + 3
WHERE product_id IN (
    SELECT product_id
    FROM PRODUCTS
    WHERE supplier_id = 4
);
```








**Output:**


<img width="1277" height="507" alt="image" src="https://github.com/user-attachments/assets/96c62faf-01d9-4b22-a379-6ebb4c2db3a3" />














**Question 6**









<img width="1437" height="231" alt="image" src="https://github.com/user-attachments/assets/5a8943ad-d8c2-4b43-95e3-6b63a385601d" />










```
DELETE FROM Doctors
WHERE specialization = 'Cardiology';
```








**Output:**


<img width="1262" height="522" alt="image" src="https://github.com/user-attachments/assets/ef99ac30-d3c1-4d6a-81af-519ecb4c2ea1" />












**Question 7**








<img width="1432" height="627" alt="image" src="https://github.com/user-attachments/assets/8253afbf-8829-4a29-9e98-d54d96c98350" />










```
DELETE FROM Doctors
WHERE specialization IS NULL;
```










**Output:**




<img width="1417" height="862" alt="image" src="https://github.com/user-attachments/assets/830b8a02-a25c-490e-9512-67b7c42c9073" />





















**Question 8**

















<img width="1452" height="802" alt="image" src="https://github.com/user-attachments/assets/0dc9cef1-8027-4f77-99d6-81c8c8f46656" />











```
DELETE FROM customer
WHERE cust_city LIKE 'L%';
```








**Output:**






<img width="1291" height="862" alt="image" src="https://github.com/user-attachments/assets/376f120e-b098-4663-8157-2d5c83b5b55d" />

























**Question 9**

















<img width="1437" height="762" alt="image" src="https://github.com/user-attachments/assets/391bf6ef-e99f-4472-93c1-3558be17d55f" />









```
DELETE FROM customer
WHERE GRADE >= 2;
```







**Output:**




<img width="1272" height="677" alt="image" src="https://github.com/user-attachments/assets/e0284999-43da-4348-92d8-d3e814eb9a5b" />

















**Question 10**






















<img width="1420" height="662" alt="image" src="https://github.com/user-attachments/assets/0121ca13-a2fa-4e08-acc2-85478b042c3c" />





```
DELETE  FROM customer
WHERE CUST_NAME LIKE '%Holmes%';
```




**Output:**





<img width="1266" height="672" alt="image" src="https://github.com/user-attachments/assets/b1b8ef53-c9c4-434f-95fd-80e5f716e7fb" />





## GRADE



<img width="1447" height="85" alt="image" src="https://github.com/user-attachments/assets/cb9b916b-6acb-4b1e-bfbf-b8ab8e47674b" />











## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
