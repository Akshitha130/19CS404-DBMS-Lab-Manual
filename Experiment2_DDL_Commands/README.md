# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**

<img width="1426" height="562" alt="image" src="https://github.com/user-attachments/assets/afb303f7-06bc-4549-a2ca-7c2e7cdff0e9" />

```
ALTER TABLE Companies ADD designation varchar(50);
ALTER TABLE Companies ADD net_salary number;
```

**Output:**


<img width="1235" height="422" alt="image" src="https://github.com/user-attachments/assets/c0df1227-9a66-47a5-9ec3-f2f942f34774" />





**Question 2**


<img width="1440" height="332" alt="image" src="https://github.com/user-attachments/assets/40fd807c-bada-4855-9249-332d8d391718" />

```
INSERT INTO Products VALUES (101, 'Laptop', 'Electronics', 1500, 50);
```


**Output:**

<img width="1280" height="367" alt="image" src="https://github.com/user-attachments/assets/d77e3bf3-bac2-4f7e-b221-471ed6b88735" />






**Question 3**


<img width="1445" height="535" alt="image" src="https://github.com/user-attachments/assets/5b3b9645-3030-4fd9-a66a-a9ca315a199c" />


```
CREATE TABLE item(
    item_id TEXT PRIMARY KEY,
    item_desc TEXT NOT NULL,
    rate INTEGER NOT NULL,
    icom_id TEXT CHECK (length(icom_id) = 4),
    FOREIGN KEY (icom_id) REFERENCES company (com_id)
        ON UPDATE SET NULL
        ON DELETE SET NULL
);
```


**Output:**

<img width="1252" height="481" alt="image" src="https://github.com/user-attachments/assets/fe9ec4a3-d760-4018-8019-10b19f29d75f" />





**Question 4**


<img width="1450" height="445" alt="image" src="https://github.com/user-attachments/assets/74d1b9a9-a695-4945-b6f0-1a84ae9843f9" />


```
CREATE TABLE Orders (
    OrderID INTEGER,
    OrderDate DATE NOT NULL,
    CustomerID INTEGER,
    PRIMARY KEY (OrderID),
    FOREIGN KEY (CustomerID) REFERENCES 
Customers(CustomerID)
);
```


**Output:**

<img width="1241" height="406" alt="image" src="https://github.com/user-attachments/assets/84099824-04ea-4f4c-8b38-0220358a971e" />





**Question 5**


<img width="1435" height="470" alt="image" src="https://github.com/user-attachments/assets/f557785c-b3ef-48f9-a163-ac69cdeb5a00" />


```
CREATE TABLE Products (
    ProductID INTEGER PRIMARY KEY,
    ProductName TEXT UNIQUE NOT NULL,
    Price REAL CHECK (Price > 0),
    StockQuantity INTEGER CHECK (StockQuantity >= 0)
);
```


**Output:**

<img width="1262" height="411" alt="image" src="https://github.com/user-attachments/assets/0945ae6c-c459-4fe7-9baa-dbe5b90d6390" />






**Question 6**


<img width="1442" height="436" alt="image" src="https://github.com/user-attachments/assets/70d6af08-1cd8-4d5b-91f1-42cb616ead68" />

```
INSERT INTO Employee
SELECT * FROM Former_employees;
```


**Output:**

<img width="1285" height="411" alt="image" src="https://github.com/user-attachments/assets/4ae348a2-5fa8-4d67-907b-3dfebde49703" />





**Question 7**


<img width="1447" height="535" alt="image" src="https://github.com/user-attachments/assets/22d265f7-b2bf-4491-ad5e-cd0aeeff8efb" />

```
CREATE TABLE Employees (
    EmployeeID INTEGER,
    FirstName TEXT,
    LastName TEXT,
    HireDate DATE
     
);
```

**Output:**

<img width="1287" height="447" alt="image" src="https://github.com/user-attachments/assets/afd5c855-64c7-459c-a91d-d893c7e101e6" />






**Question 8**

<img width="1436" height="350" alt="image" src="https://github.com/user-attachments/assets/6f117055-2ca8-4109-a89a-c2251ccb2ed4" />

```
CREATE TABLE jobs (
    job_id varchar(10),
    job_title varchar(35) DEFAULT ' ',
    min_salary decimal(6,0) DEFAULT 8000,
    max_salary decimal(6,0) DEFAULT NULL
);
```

**Output:**

<img width="1275" height="445" alt="image" src="https://github.com/user-attachments/assets/459ed90b-775a-43ef-99de-69de33174f8c" />





**Question 9**

<img width="1442" height="466" alt="image" src="https://github.com/user-attachments/assets/647de56c-e69f-495f-88d3-d658df7f16b6" />

```
ALTER TABLE Employees ADD COLUMN salary INTEGER CHECK (salary > 0);
```

**Output:**

<img width="1287" height="412" alt="image" src="https://github.com/user-attachments/assets/6a2eb67d-800d-4e9a-9119-46010367f3e1" />





**Question 10**

<img width="1437" height="462" alt="image" src="https://github.com/user-attachments/assets/37a5160e-a1f8-4289-83dd-6f9ce3ec5ed7" />

```
INSERT INTO Products (Name, Category, Price, Stock) VALUES
('Smartphone','Electronics', 800, 150),
('Headphones', 'Accessories', 200, 300);
```


**Output:**

<img width="1287" height="480" alt="image" src="https://github.com/user-attachments/assets/762c0f56-0776-45f0-a5cd-d195be57f02a" />


## GRADE

<img width="1382" height="91" alt="image" src="https://github.com/user-attachments/assets/61159413-2326-433e-a97b-ecca8b3a9d8c" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
