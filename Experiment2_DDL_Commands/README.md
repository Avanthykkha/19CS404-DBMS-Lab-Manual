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
--<img width="1217" height="451" alt="image" src="https://github.com/user-attachments/assets/e975a4e1-e4c1-43d7-ae7f-882b1ebcfcd6" />


**Output:**

<img width="1182" height="242" alt="image" src="https://github.com/user-attachments/assets/8f55689d-0eff-4044-b42f-aa82e86c1f9f" />


**Question 2**
---
<img width="1180" height="451" alt="image" src="https://github.com/user-attachments/assets/3e1498ae-54d8-4b21-9051-3aaeb69f6e00" />


**Output:**

<img width="1197" height="267" alt="image" src="https://github.com/user-attachments/assets/2cd64151-285e-4ff2-bbb5-6f52b7813cf3" />


**Question 3**
---
<img width="1235" height="712" alt="image" src="https://github.com/user-attachments/assets/b6febdbe-c37c-430d-a971-f9358d903c94" />


**Output:**

<img width="1225" height="427" alt="image" src="https://github.com/user-attachments/assets/bbf421c4-c4aa-4c7a-80bf-be27bf5a80e3" />

**Question 4**
---
<img width="1258" height="617" alt="image" src="https://github.com/user-attachments/assets/dfc05049-2cc4-4a7f-81d7-64357f09484e" />


**Output:**

<img width="1188" height="355" alt="image" src="https://github.com/user-attachments/assets/c0bcf036-e081-40b4-8e83-700c5379936e" />


**Question 5**
---
<img width="1240" height="701" alt="image" src="https://github.com/user-attachments/assets/55314414-0ee3-476e-b751-67ee02d2adb8" />



**Output:**

<img width="1177" height="280" alt="image" src="https://github.com/user-attachments/assets/83839d42-e7d0-4e9e-8d5c-6f4faa1ec73a" />


**Question 6**
---
<img width="1211" height="787" alt="image" src="https://github.com/user-attachments/assets/73627cec-2953-4ebb-aa2b-2c70dec66fd2" />



**Output:**

<img width="1182" height="267" alt="image" src="https://github.com/user-attachments/assets/7ae20612-2457-4dc3-a55b-9bde29c1136e" />


**Question 7**
---
<img width="937" height="722" alt="image" src="https://github.com/user-attachments/assets/e19efb03-cc6d-4b48-b958-0734c46b4189" />



**Output:**

<img width="1177" height="273" alt="image" src="https://github.com/user-attachments/assets/9b57d21d-8d37-4fff-928b-f1771abb994c" />


**Question 8**
---
<img width="1227" height="592" alt="image" src="https://github.com/user-attachments/assets/e060e12f-afe1-4bd9-b88c-a2e6bb152bb7" />



**Output:**

<img width="1182" height="343" alt="image" src="https://github.com/user-attachments/assets/880aba58-f437-4b84-a287-b736770696a7" />


**Question 9**
---
<img width="1118" height="732" alt="image" src="https://github.com/user-attachments/assets/5d1c6570-735d-4788-aa0b-af8877cd6485" />



**Output:**

<img width="1182" height="352" alt="image" src="https://github.com/user-attachments/assets/d9966743-0506-4b28-9559-540a4bc181b1" />


**Question 10**
---
<img width="1237" height="821" alt="image" src="https://github.com/user-attachments/assets/f06f4834-3620-4489-8517-8d0ea56bb0cd" />


**Output:**
<img width="940" height="272" alt="image" src="https://github.com/user-attachments/assets/7385b66d-e420-48ff-a1c4-a143c4d24f8b" />




## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
