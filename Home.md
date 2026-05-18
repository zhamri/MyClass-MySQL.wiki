## Login MySQL
```
mysql -u root -p
Enter password: root_password (or NO password. Just enter to login)
```

## Useful Command
```
brew services list
brew list --versions
brew list --versions mysql
brew info mysql
brew search mysql
brew install mysql

brew services start mysql
brew services stop mysql
brew services restart mysql
```

## Upgrading MySQL
```
Upgrading from MySQL <8.4 to MySQL >9.0 requires running MySQL 8.4 first:
 - brew services stop mysql
 - brew install mysql@8.4
 - brew services start mysql@8.4
 - brew services stop mysql@8.4
 - brew services start mysql
```