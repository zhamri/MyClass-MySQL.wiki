### Login
```sql
mysql -u root -p
Enter password:
```

After successful login:
```
mysql>
```

### Show All Databases
```sql
SHOW DATABASES;
```

Example output:
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| studentdb          |
+--------------------+
```

### Create Database
```sql
CREATE DATABASE studentdb;
```

### Select Database
```sql
USE studentdb;
```

### Show Tables
```sql
SHOW TABLES;
```

### Create Table
```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

### Describe Table Structure
```sql
DESCRIBE students;

or

DESC students;
```

### Insert Data
```sql
INSERT INTO students(name, email)
VALUES ('Ali', 'ali@gmail.com');
```

### Retrieve Data
```sql
SELECT * FROM students;
```

### Update Data
```sql
UPDATE students
SET email='new@gmail.com'
WHERE id=1;
```

### Delete Data
```sql
DELETE FROM students
WHERE id=1;
```

### Delete Table
```sql
DROP TABLE students;
```

### Delete Database
```
DROP DATABASE studentdb;
```

### Exit MySQL
```
EXIT;

or

QUIT;
```

## Important SQL Data Types

| Data Type    | Description    |
| ------------ | -------------- |
| `INT`        | Integer        |
| `VARCHAR(n)` | Text           |
| `DOUBLE`     | Decimal number |
| `DATE`       | Date           |
| `BOOLEAN`    | True/False     |


## Important Constraints

| Constraint       | Purpose           |
| ---------------- | ----------------- |
| `PRIMARY KEY`    | Unique identifier |
| `AUTO_INCREMENT` | Auto number       |
| `NOT NULL`       | Cannot be empty   |
| `UNIQUE`         | No duplicate      |
| `FOREIGN KEY`    | Relationship      |


## SQL Query Order
```
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
```

## Filtering Data
WHERE
```sql
SELECT * FROM students
WHERE id = 1;
```

## Sorting Data
```sql
SELECT * FROM students
ORDER BY name ASC;
```

## Search Using LIKE
```sql
SELECT * FROM students
WHERE name LIKE 'A%';
```

Meaning:
- names starting with A


## Aggregate Functions
### COUNT
```sql
SELECT COUNT(*) FROM students;
```

### AVG
```sql
SELECT AVG(mark) FROM students;
```

### MAX
```sql
SELECT MAX(mark) FROM students;
```

## Import and Export 
### Export Database
```sql
mysqldump -u root -p studentdb > backup.sql
```

### Import SQL File
```sql
mysql -u root -p studentdb < backup.sql
```

## Simple Complete Example
```sql
CREATE DATABASE schooldb;

USE schooldb;

CREATE TABLE students(
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    program VARCHAR(100)
);

INSERT INTO students(name, program)
VALUES ('Ali', 'Software Engineering');

SELECT * FROM students;
```



