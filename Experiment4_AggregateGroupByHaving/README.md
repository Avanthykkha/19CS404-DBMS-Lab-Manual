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
<img width="1153" height="768" alt="image" src="https://github.com/user-attachments/assets/6fd0b779-9471-42ab-a2b2-e01545421e7c" />


**Output:**

![Output1](output.png)

**Question 2**
---
<img width="1062" height="675" alt="image" src="https://github.com/user-attachments/assets/34cf9e45-88d0-49e5-9011-b6489ae2fcb0" />


**Output:**

<img width="738" height="593" alt="image" src="https://github.com/user-attachments/assets/d59d0ac9-284a-48a6-9131-d1bfea0f5b4d" />


**Question 3**
---
<img width="1091" height="856" alt="image" src="https://github.com/user-attachments/assets/d6ee964a-cf12-48ab-9a0c-68671099edd7" />


**Output:**

<img width="772" height="720" alt="image" src="https://github.com/user-attachments/assets/a9cb72cd-16d4-49cc-9dfd-44c4131a13d3" />


**Question 4**
---
<img width="1198" height="668" alt="image" src="https://github.com/user-attachments/assets/f1e48d35-5b5b-4851-b75b-d6d7f5e2d658" />


**Output:**

<img width="438" height="378" alt="image" src="https://github.com/user-attachments/assets/1c5d2eee-b408-4881-9e60-b9d47f9c1be5" />


**Question 5**
---
<img width="890" height="610" alt="image" src="https://github.com/user-attachments/assets/5b96df7f-0025-4715-bef9-3dc3e7664724" />


**Output:**

<img width="432" height="362" alt="image" src="https://github.com/user-attachments/assets/75270d1d-fc34-43b5-b4a8-1570fb3be013" />


**Question 6**
---
<img width="998" height="716" alt="image" src="https://github.com/user-attachments/assets/af94304f-ed70-4751-9bfe-1783a87d049d" />


**Output:**

<img width="645" height="375" alt="image" src="https://github.com/user-attachments/assets/b8b38d7f-a26d-4070-97ce-1e8e543d91e3" />


**Question 7**
---
<img width="1132" height="686" alt="image" src="https://github.com/user-attachments/assets/3d30135f-cd9d-4331-a382-11fb1fc400ff" />


**Output:**

<img width="870" height="372" alt="image" src="https://github.com/user-attachments/assets/a78e5214-73e5-43f7-8d18-d6ab2d4495ba" />


**Question 8**
---
<img width="1232" height="753" alt="image" src="https://github.com/user-attachments/assets/f42c287e-522e-4e6b-81f3-68f0110e019f" />


**Output:**

<img width="763" height="435" alt="image" src="https://github.com/user-attachments/assets/88739e7d-747e-4ddf-bda6-7e045a1860d5" />


**Question 9**
---
<img width="1173" height="611" alt="image" src="https://github.com/user-attachments/assets/00bd62a6-3f08-488f-b600-548ec61b170c" />


**Output:**

<img width="783" height="495" alt="image" src="https://github.com/user-attachments/assets/c7612998-07a3-4235-99a6-e3aeb2d80604" />


**Question 10**
---
<img width="1208" height="792" alt="image" src="https://github.com/user-attachments/assets/7a152961-dc29-45de-8b57-ce051d9d64ad" />


**Output:**

<img width="696" height="490" alt="image" src="https://github.com/user-attachments/assets/d39c46b1-290f-49f8-a235-93b68c841415" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
