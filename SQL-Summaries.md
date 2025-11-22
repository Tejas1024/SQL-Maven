# SQL-Summaries.md

# SQL Quick Reference Summary

| Task             | Command Example                                               |
|------------------|---------------------------------------------------------------|
| Connect          | mysql -h <endpoint> -u <username> -p                          |
| Show Databases   | SHOW DATABASES;                                              |
| Create DB        | CREATE DATABASE mydatabase;                                  |
| Select DB        | USE mydatabase;                                              |
| Create Table     | CREATE TABLE (see SQL-Basics.md)                             |
| Show Tables      | SHOW TABLES;                                                 |
| Describe Table   | DESCRIBE customers;                                          |
| Insert Data      | INSERT INTO customers (name,email) VALUES ('A','a@email.com')|
| Select Data      | SELECT * FROM customers;                                     |
| Update Data      | UPDATE customers SET name='B' WHERE ...;                     |
| Delete Data      | DELETE FROM customers WHERE ...;                             |
| Drop Table       | DROP TABLE customers;                                        |
| Drop Database    | DROP DATABASE mydatabase;                                    |
| Add Column       | ALTER TABLE customers ADD phone VARCHAR(20);                 |
| Modify Column    | ALTER TABLE customers MODIFY phone VARCHAR(40);              |
| Delete Column    | ALTER TABLE customers DROP COLUMN phone;                     |
    