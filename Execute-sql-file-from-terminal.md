# 🐬 For MySQL / MariaDB

## ✅ Option 1: Using MySQL Command Line
```sql
mysql -u root -p cmsdb < /Users/zhamri/desktop/cms.sql
```

cmsdb → your target database name

-u root → username

It will prompt for your password, then execute all the SQL statements inside cms.sql.

If your database doesn’t exist yet:
```sql
mysql -u root -p -e "CREATE DATABASE cmsdb;"
mysql -u root -p cmsdb < /Users/zhamri/desktop/cms.sql
```


## ✅ Option 2: Inside MySQL Console
```sql
mysql -u root -p
```

Then inside the MySQL prompt:
```sql
USE cmsdb;
SOURCE /Users/zhamri/desktop/cms.sql;
```

💡 Tip: You can check your current path using `pwd` (in Unix/macOS).