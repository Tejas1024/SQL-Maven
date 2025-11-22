# SQL-Alter-Commands.md

# SQL Beginner Notes (Altering Table Structure)

## 14. ALTER TABLE – Add, Modify, Delete Columns

### Add a New Column
ALTER TABLE customers ADD phone_number VARCHAR(20);

 

### Modify a Column's Data Type
ALTER TABLE customers MODIFY email VARCHAR(255);

 

### Delete a Column
ALTER TABLE customers DROP COLUMN phone_number;

 
 