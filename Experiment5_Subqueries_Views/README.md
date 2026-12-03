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
<img width="1158" height="873" alt="image" src="https://github.com/user-attachments/assets/0079000f-1630-4530-850c-9ef399ce0c60" />


**Output:**

<img width="1156" height="282" alt="image" src="https://github.com/user-attachments/assets/697df00c-e6bf-414e-9e34-ff77edb21171" />


**Question 2**
---
<img width="1308" height="815" alt="image" src="https://github.com/user-attachments/assets/11b5c58b-14d5-467f-8893-266ece82c4c4" />


**Output:**

<img width="773" height="372" alt="image" src="https://github.com/user-attachments/assets/d70a0dec-a1b4-4c37-9dd9-9004d1ffdb07" />


**Question 3**
---
<img width="1110" height="823" alt="image" src="https://github.com/user-attachments/assets/a3b96c88-7c3d-4b47-bc4a-f1d53c8aaaa5" />


**Output:**

<img width="771" height="453" alt="image" src="https://github.com/user-attachments/assets/14a8bdb4-f241-4a10-a775-2f04a24c3441" />


**Question 4**
---
<img width="1077" height="534" alt="image" src="https://github.com/user-attachments/assets/0e0a563f-187c-430a-934d-ab17eb38ef24" />


**Output:**

<img width="1046" height="449" alt="image" src="https://github.com/user-attachments/assets/2ba0f697-0d6c-4cb9-8366-e3badb8dc692" />


**Question 5**
---
<img width="1162" height="782" alt="image" src="https://github.com/user-attachments/assets/ff237c0b-d0a7-48d3-bfe4-339cd4391e39" />


**Output:**

<img width="947" height="487" alt="image" src="https://github.com/user-attachments/assets/21333824-158f-48b4-b811-fe15d6d406a0" />


**Question 6**
---
<img width="1201" height="823" alt="image" src="https://github.com/user-attachments/assets/d572159f-b8de-403d-bb85-e3debb9805d1" />


**Output:**

<img width="1252" height="350" alt="image" src="https://github.com/user-attachments/assets/e3e2cb0e-af5e-4a70-8608-f157af47ba1f" />


**Question 7**
---
<img width="1030" height="752" alt="image" src="https://github.com/user-attachments/assets/3a1d06dd-3367-40ee-a07e-c68a36774359" />


**Output:**

<img width="727" height="440" alt="image" src="https://github.com/user-attachments/assets/cdbe6810-b1ac-4392-9e18-3705fd20a2f8" />


**Question 8**
---
<img width="1252" height="717" alt="image" src="https://github.com/user-attachments/assets/374b1f3f-78a8-4351-9f34-40fd0d2f527f" />


**Output:**

<img width="1222" height="365" alt="image" src="https://github.com/user-attachments/assets/67543db6-abc4-447f-82c5-67722f947fd9" />

**Question 9**
---
<img width="1282" height="715" alt="image" src="https://github.com/user-attachments/assets/a41f63c4-3adf-4c66-84ab-34ffb5ae28d1" />


**Output:**

<img width="923" height="370" alt="image" src="https://github.com/user-attachments/assets/84f3d8c5-66f0-4904-a0e1-81a3e720a430" />


**Question 10**
---
<img width="1157" height="817" alt="image" src="https://github.com/user-attachments/assets/7e8bf3d8-db4c-411c-b966-69b14f7d7d6d" />


**Output:**

<img width="1277" height="503" alt="image" src="https://github.com/user-attachments/assets/4676bcc2-03fb-4743-b2c6-712cacbd921e" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
