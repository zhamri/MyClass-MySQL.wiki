Add a New date_update Column:
```sql
ALTER TABLE `test_student`
ADD `date_update` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;
```

Modify the Existing date_create Column:
```sql
ALTER TABLE `test_student`
MODIFY `date_create` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;

```