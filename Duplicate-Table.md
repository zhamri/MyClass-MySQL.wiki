Example 1: Duplicate Table
```sql
CREATE TABLE new_table_name AS SELECT * FROM original_table_name;
```

Example 2: Duplicate Table Structure Only (Without Data)
```sql
CREATE TABLE backup_table LIKE original_table;
```

Example 3: Duplicate Table Structure and Data
```sql
CREATE TABLE backup_table LIKE original_table;
INSERT INTO backup_table SELECT * FROM original_table;
```

