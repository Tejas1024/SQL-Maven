# SQL-Basics.md

# SQL – Beginner Notes (Core Operations)

## 1. Connect to MySQL
mysql -h <RDS-endpoint> -u <username> -p

text
- `mysql`   = Start MySQL client
- `-h`      = Hostname/endpoint where DB lives (e.g., mydbinstance.XXXX.rds.amazonaws.com)
- `-u`      = Username (e.g., admin)
- `-p`      = Securely prompt for password

## 2. List All Databases
SHOW DATABASES;

 
Lists all databases in this MySQL server.

## 3. Create a Database
CREATE DATABASE mydatabase;

 
Creates a new database called `mydatabase`.

## 4. Select a Database
USE mydatabase;

 
Switch context so all next commands are for `mydatabase`.

## 5. Create a Table
CREATE TABLE customers (
id INT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(100),
email VARCHAR(100) UNIQUE,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

 
- `id INT AUTO_INCREMENT PRIMARY KEY`: Integer PK, auto-increments.
- `name VARCHAR(100)`: Name column, accepts up to 100 characters.
- `email VARCHAR(100) UNIQUE`: Email, must be unique.
- `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`: When the record was added.

## 6. Show All Tables
SHOW TABLES;

 
Lists every table in the current (selected) database.

## 7. Describe a Table
DESCRIBE customers;

 
See each column’s:
- Name, type, NULL allowed, keys (PK/UNIQUE), default, extra (auto_increment)
 
# SQL-CRUD.md

# SQL Beginner Notes (CRUD Operations)

## 8. Insert Data into a Table
INSERT INTO customers (name, email) VALUES ('John Doe', 'john.doe@example.com');

 
To insert all columns in order:
INSERT INTO customers VALUES (1, 'John Doe', 'john.doe@example.com', NOW());

 

## 9. Select Data from a Table
SELECT * FROM customers;
SELECT name, email FROM customers;

 

## 10. Update Data in a Table
UPDATE customers SET email = 'john.newmail@example.com' WHERE name = 'John Doe';

 
⚠️ _Always use WHERE!_ Without it, all rows will be updated.

## 11. Delete Data from a Table
DELETE FROM customers WHERE name = 'John Doe';

 
⚠️ _Always use WHERE!_ Without it, all data in the table will be deleted.

## 12. Drop a Table
DROP TABLE customers;

 
Completely deletes the table & all data. Irreversible.

## 13. Drop a Database
DROP DATABASE mydatabase;

 
Deletes the entire database.