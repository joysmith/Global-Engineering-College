# Unit 5: PHP and MySQL (25 Exercises)

Exercises from basic to important. **Part A (1–14)** is plain SQL: copy one block into any online MySQL compiler (exercises 1–3 need XAMPP, because online sites block creating and deleting databases) (OneCompiler MySQL, DB Fiddle with MySQL 8) and click Run. Every block builds its own table, so it runs by itself. **Part B (15–25)** is PHP with MySQL: run it in XAMPP or WAMP, because online PHP compilers have no MySQL server.

> All code was tested on PHP 8.3 with MariaDB 10.11 (MySQL compatible).

**Links:** [OneCompiler MySQL](https://onecompiler.com/mysql) · [myCompiler MySQL](https://www.mycompiler.io/online-mysql-editor) · [Download XAMPP](https://www.apachefriends.org/download.html)

## Index

| Part A: SQL (online compiler) | Part B: PHP + MySQL (XAMPP) |
| --- | --- |
| 1. [Create Database](#1-create-database) | 15. [Connect to MySQL Procedural](#15-connect-to-mysql-procedural) |
| 2. [Select a Database](#2-select-a-database) | 16. [Create Database with PHP](#16-create-database-with-php) |
| 3. [Delete a Database](#3-delete-a-database) | 17. [Create Table with PHP](#17-create-table-with-php) |
| 4. [Create Table](#4-create-table) | 18. [Insert Data with PHP](#18-insert-data-with-php) |
| 5. [Show Tables](#5-show-tables) | 19. [Select and Display Data](#19-select-and-display-data) |
| 6. [Insert Data](#6-insert-data) | 20. [Update Data with PHP](#20-update-data-with-php) |
| 7. [Select Data and WHERE](#7-select-data-and-where) | 21. [Delete Data with PHP](#21-delete-data-with-php) |
| 8. [ORDER BY and LIMIT](#8-order-by-and-limit) | 22. [List Databases and Tables with PHP](#22-list-databases-and-tables-with-php) |
| 9. [Aggregate Functions](#9-aggregate-functions) | 23. [Handle Database Errors](#23-handle-database-errors) |
| 10. [Update Data](#10-update-data) | 24. [Insert from HTML Form Prepared Statement](#24-insert-from-html-form-prepared-statement) |
| 11. [Alter Table](#11-alter-table) | 25. [Challenge Simple Shopping Cart](#25-challenge-simple-shopping-cart) |
| 12. [Delete Rows](#12-delete-rows) |  |
| 13. [Drop Table](#13-drop-table) |  |
| 14. [SQL Challenge Result Sheet](#14-sql-challenge-result-sheet) |  |

---

# Part A: SQL

---

## 1. Create Database

Run this in XAMPP. Online compilers do not allow creating databases.

```sql
-- Make a new database named college
-- IF NOT EXISTS: no error if it is already there
CREATE DATABASE IF NOT EXISTS college;

-- Check: college should now be in the list
SHOW DATABASES;
```

▶ **Run in XAMPP:** open **[http://localhost/phpmyadmin](http://localhost/phpmyadmin)** → **SQL** tab, paste, click **Go**.

**Online version** (runs on OneCompiler):

```sql
-- Online compilers give you ONE ready-made database.
-- Creating a new one is blocked (error 1044 Access denied),
-- so online we can only look at what exists.

-- List the databases you can access
SHOW DATABASES;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 2. Select a Database

Run this in XAMPP. Online compilers do not allow creating databases.

```sql
-- Make sure the database exists
CREATE DATABASE IF NOT EXISTS college;

-- USE picks the database we want to work in
USE college;

-- DATABASE() tells which database is selected now
SELECT DATABASE() AS current_db;
```

▶ **Run in XAMPP:** open **[http://localhost/phpmyadmin](http://localhost/phpmyadmin)** → **SQL** tab, paste, click **Go**.

**Online version** (runs on OneCompiler):

```sql
-- Online, a database is already selected for you.
-- DATABASE() tells you its name
SELECT DATABASE() AS current_db;

-- Tables you make now are stored in that database
DROP TABLE IF EXISTS demo;
CREATE TABLE demo (id INT);
SHOW TABLES;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 3. Delete a Database

Run this in XAMPP. DROP DATABASE removes every table inside it. There is no undo.

```sql
-- Make a test database and list all databases
CREATE DATABASE IF NOT EXISTS temp_db;
SHOW DATABASES;

-- DROP DATABASE deletes it with all its tables
DROP DATABASE temp_db;

-- Check: temp_db is gone from the list
SHOW DATABASES;
```

▶ **Run in XAMPP:** open **[http://localhost/phpmyadmin](http://localhost/phpmyadmin)** → **SQL** tab, paste, click **Go**.

---

## 4. Create Table

```sql
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- CREATE TABLE name ( column  type  rules, ... )
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- auto number, unique id
  name  VARCHAR(30) NOT NULL,            -- text up to 30 chars, required
  city  VARCHAR(20),                     -- text up to 20 chars, optional
  marks INT                              -- whole number
);
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 5. Show Tables

Lists the table names in the current database.

```sql
-- Remove old copies, then make two small tables
DROP TABLE IF EXISTS student, course;
CREATE TABLE student (roll INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE course  (code VARCHAR(10) PRIMARY KEY, title VARCHAR(40));

-- SHOW TABLES lists table names in this database
SHOW TABLES;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 6. Insert Data

```sql
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make an empty student table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- auto number, unique id
  name  VARCHAR(30) NOT NULL,            -- text, required
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Many rows in one INSERT: separate them with commas
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55);

-- Check: show the table
SELECT * FROM student;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 7. Select Data and WHERE

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- * = all columns; no WHERE = all rows
SELECT * FROM student;

-- WHERE keeps only rows that match the condition
SELECT * FROM student WHERE marks > 60;

-- AND: both must be true; text goes in single quotes
SELECT * FROM student WHERE city = 'Indore' AND marks > 60;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 8. ORDER BY and LIMIT

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- ORDER BY sorts the result; DESC = highest first
SELECT name, marks FROM student ORDER BY marks DESC;

-- LIMIT 3 keeps only the first 3 rows (top 3 students)
SELECT name, marks FROM student ORDER BY marks DESC LIMIT 3;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 9. Aggregate Functions

COUNT, SUM, AVG, MAX and MIN work on a whole column.

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- These functions turn many rows into one answer
-- AS gives the result column a readable name
SELECT COUNT(*)   AS total_students,  -- how many rows
       SUM(marks) AS total_marks,     -- add all marks
       AVG(marks) AS average,         -- average marks
       MAX(marks) AS highest,         -- biggest value
       MIN(marks) AS lowest           -- smallest value
FROM student;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 10. Update Data

Always use WHERE with UPDATE, or every row changes.

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- UPDATE table SET column = new value WHERE which rows
-- One row: change marks of roll 1 (Asha) to 92
UPDATE student SET marks = 92 WHERE roll = 1;

-- Many rows: add 5 marks to everyone below 40
UPDATE student SET marks = marks + 5 WHERE marks < 40;

-- Check the changes
SELECT * FROM student;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 11. Alter Table

ALTER TABLE changes the structure (columns), not the data.

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- ADD: new empty column at the end
ALTER TABLE student ADD phone VARCHAR(15);

-- CHANGE old new type: rename a column
ALTER TABLE student CHANGE marks score INT;

-- MODIFY column type: same name, new size/type
ALTER TABLE student MODIFY name VARCHAR(50) NOT NULL;

-- DROP COLUMN: remove a column and its data
ALTER TABLE student DROP COLUMN city;

-- Check the new structure
DESCRIBE student;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 12. Delete Rows

Always use WHERE with DELETE, or every row is removed.

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- DELETE FROM table WHERE which rows
-- Remove the student with roll 3
DELETE FROM student WHERE roll = 3;

-- Remove every student below 40 marks
DELETE FROM student WHERE marks < 40;

-- Check who is left
SELECT * FROM student;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 13. Drop Table

Removes the table and all its data.

```sql
-- ===== Setup: sample table (keep this, run everything together) =====
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS student;

-- Make the table
CREATE TABLE student (
  roll  INT AUTO_INCREMENT PRIMARY KEY,  -- 1, 2, 3 ... filled in automatically
  name  VARCHAR(30) NOT NULL,            -- text, cannot be empty
  city  VARCHAR(20),                     -- text, optional
  marks INT                              -- whole number
);

-- Add 5 sample students
INSERT INTO student (name, city, marks) VALUES
  ('Asha',  'Bhopal', 88),
  ('Ravi',  'Indore', 72),
  ('Meena', 'Bhopal', 55),
  ('Arjun', 'Jabalpur', 91),
  ('Neha',  'Indore', 38);

-- ===== Exercise =====
-- DROP TABLE deletes the table itself with all data
DROP TABLE student;

-- Check: student is no longer listed
SHOW TABLES;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

## 14. SQL Challenge Result Sheet

Uses everything above: create, insert, alter, update, select and delete.

```sql
-- Remove old copy of the table, if any
DROP TABLE IF EXISTS result;

-- 1. Create: one row per student with two subject marks
CREATE TABLE result (
  roll    INT AUTO_INCREMENT PRIMARY KEY,
  name    VARCHAR(30) NOT NULL,
  php     INT,
  mysql   INT
);

-- 2. Insert: 4 students
INSERT INTO result (name, php, mysql) VALUES
  ('Asha', 78, 85), ('Ravi', 35, 60), ('Meena', 90, 88), ('Arjun', 55, 32);

-- 3. Alter: add columns for total and pass/fail
ALTER TABLE result ADD total INT;
ALTER TABLE result ADD status VARCHAR(10);

-- 4. Update: total = sum of both subjects
UPDATE result SET total = php + mysql;
--    pass only if 40 or more in both subjects
UPDATE result SET status = 'PASS' WHERE php >= 40 AND mysql >= 40;
UPDATE result SET status = 'FAIL' WHERE php < 40 OR mysql < 40;

-- 5. Select: merit list, highest total first
SELECT name, php, mysql, total, status FROM result ORDER BY total DESC;

-- 6. Delete: remove failed students, show who is left
DELETE FROM result WHERE status = 'FAIL';
SELECT name, total FROM result;
```

▶ **[Run online on OneCompiler](https://onecompiler.com/mysql)** (or [myCompiler](https://www.mycompiler.io/online-mysql-editor)): copy the code above, paste it, click **Run**.

---

# Part B: PHP + MySQL

---

## 15. Connect to MySQL Procedural

Most asked exam question.

```php
<?php
// Login details for MySQL (XAMPP default: root, empty password)
$servername = "localhost";   // MySQL runs on this computer
$username   = "root";
$password   = "";

// Step 1: open a connection; $conn holds it
$conn = mysqli_connect($servername, $username, $password);

// Step 2: if it failed, die() prints the reason and stops
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}
echo "Connected successfully";   // . joins strings in PHP

// Step 3: close the connection when done
mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `15_connect_to_mysql_procedural.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/15_connect_to_mysql_procedural.php](http://localhost/15_connect_to_mysql_procedural.php)**

---

## 16. Create Database with PHP

```php
<?php
// Connect without a database name (it does not exist yet)
$conn = mysqli_connect("localhost", "root", "");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Keep the SQL in a variable
$sql = "CREATE DATABASE IF NOT EXISTS college";

// mysqli_query() runs SQL: true = success, false = error
if (mysqli_query($conn, $sql)) {
    echo "Database created successfully";
} else {
    echo "Error: " . mysqli_error($conn);   // why it failed
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `16_create_database_with_php.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/16_create_database_with_php.php](http://localhost/16_create_database_with_php.php)**

---

## 17. Create Table with PHP

Run exercise 16 first.

```php
<?php
// Connect to MySQL and pick the college database
$conn = mysqli_connect("localhost", "root", "", "college");

// Stop with a message if the connection failed
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// SQL to make the table (same as plain SQL, inside a PHP string)
$sql = "CREATE TABLE IF NOT EXISTS student (
    roll  INT AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(30) NOT NULL,
    city  VARCHAR(20),
    marks INT
)";

// Run it and report the result
if (mysqli_query($conn, $sql)) {
    echo "Table student created successfully";
} else {
    echo "Error: " . mysqli_error($conn);
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `17_create_table_with_php.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/17_create_table_with_php.php](http://localhost/17_create_table_with_php.php)**

---

## 18. Insert Data with PHP

Run exercise 17 first (it creates the student table).

```php
<?php
// Connect to MySQL and pick the college database
$conn = mysqli_connect("localhost", "root", "", "college");

// Stop with a message if the connection failed
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// One INSERT with 4 rows
$sql = "INSERT INTO student (name, city, marks) VALUES
        ('Asha',  'Bhopal',   88),
        ('Ravi',  'Indore',   72),
        ('Meena', 'Bhopal',   55),
        ('Arjun', 'Jabalpur', 91)";

// mysqli_affected_rows() = how many rows were added
if (mysqli_query($conn, $sql)) {
    echo mysqli_affected_rows($conn) . " records inserted";
} else {
    echo "Error: " . mysqli_error($conn);
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `18_insert_data_with_php.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/18_insert_data_with_php.php](http://localhost/18_insert_data_with_php.php)**

---

## 19. Select and Display Data

Run exercises 16, 17 and 18 first. Steps in PHP code for querying a database: connect, write SQL, run query, check rows, fetch in a loop, close.

```php
<?php
// Connect to MySQL and pick the college database
$conn = mysqli_connect("localhost", "root", "", "college");

// Stop with a message if the connection failed
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Run the SELECT; $result holds all matching rows
$sql    = "SELECT roll, name, city, marks FROM student ORDER BY marks DESC";
$result = mysqli_query($conn, $sql);

// mysqli_num_rows() = how many rows came back
if (mysqli_num_rows($result) > 0) {
    echo "<table border='1' cellpadding='5'>";
    echo "<tr><th>Roll</th><th>Name</th><th>City</th><th>Marks</th></tr>";

    // fetch_assoc gives one row at a time as $row["column"]
    // the loop ends when no rows are left
    while ($row = mysqli_fetch_assoc($result)) {
        echo "<tr><td>" . $row["roll"] . "</td><td>" . $row["name"] . "</td><td>"
           . $row["city"] . "</td><td>" . $row["marks"] . "</td></tr>";
    }
    echo "</table>";
} else {
    echo "No records found";
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `19_select_and_display_data.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/19_select_and_display_data.php](http://localhost/19_select_and_display_data.php)**

---

## 20. Update Data with PHP

```php
<?php
// Connect to MySQL and pick the college database
$conn = mysqli_connect("localhost", "root", "", "college");

// Stop with a message if the connection failed
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Change Ravi's marks; WHERE picks the row
$sql = "UPDATE student SET marks = 95 WHERE name = 'Ravi'";

// Show how many rows changed
if (mysqli_query($conn, $sql)) {
    echo mysqli_affected_rows($conn) . " record(s) updated";
} else {
    echo "Error: " . mysqli_error($conn);
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `20_update_data_with_php.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/20_update_data_with_php.php](http://localhost/20_update_data_with_php.php)**

---

## 21. Delete Data with PHP

```php
<?php
// Connect to MySQL and pick the college database
$conn = mysqli_connect("localhost", "root", "", "college");

// Stop with a message if the connection failed
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Remove Meena's row; without WHERE all rows would go
$sql = "DELETE FROM student WHERE name = 'Meena'";

// Show how many rows were removed
if (mysqli_query($conn, $sql)) {
    echo mysqli_affected_rows($conn) . " record(s) deleted";
} else {
    echo "Error: " . mysqli_error($conn);
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `21_delete_data_with_php.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/21_delete_data_with_php.php](http://localhost/21_delete_data_with_php.php)**

---

## 22. List Databases and Tables with PHP

```php
<?php
// Connect to the server (no database yet)
$conn = mysqli_connect("localhost", "root", "");
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// SHOW DATABASES returns one name per row
echo "<h3>Databases</h3>";
$result = mysqli_query($conn, "SHOW DATABASES");
// fetch_row gives a numbered array; the name is in [0]
while ($row = mysqli_fetch_row($result)) {
    echo $row[0] . "<br>";
}

// Pick college, then list its tables the same way
mysqli_select_db($conn, "college");
echo "<h3>Tables in college</h3>";
$result = mysqli_query($conn, "SHOW TABLES");
while ($row = mysqli_fetch_row($result)) {
    echo $row[0] . "<br>";
}

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `22_list_databases_and_tables_with_php.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/22_list_databases_and_tables_with_php.php](http://localhost/22_list_databases_and_tables_with_php.php)**

---

## 23. Handle Database Errors

Asked as: How do you handle database errors and exceptions in PHP?

```php
<?php
// Turn MySQL errors into exceptions that try/catch can handle
mysqli_report(MYSQLI_REPORT_ERROR | MYSQLI_REPORT_STRICT);

// try: run code that might fail
try {
    $conn = mysqli_connect("localhost", "root", "", "college");

    // Wrong table name on purpose, to cause an error
    mysqli_query($conn, "SELECT * FROM studnt");

// catch: runs only if something in try failed
} catch (mysqli_sql_exception $e) {
    error_log($e->getMessage());   // save the real error for the developer
    echo "Sorry, something went wrong. Error code: " . $e->getCode();   // friendly message for users
}
?>
```

▶ **Run in XAMPP:** save as `23_handle_database_errors.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/23_handle_database_errors.php](http://localhost/23_handle_database_errors.php)**

---

## 24. Insert from HTML Form Prepared Statement

Prepared statements stop SQL injection.

```php
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Add Student</title>
  </head>
  <body>
    <h1>Add Student</h1>

    <!-- method="post" sends the form back to this same page -->
    <form method="post">
      Name:  <input type="text"   name="name"  required /><br />
      City:  <input type="text"   name="city" /><br />
      Marks: <input type="number" name="marks" required /><br />
      <button type="submit">Save</button>
    </form>

<?php
// Run only after the Save button is clicked
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $conn = mysqli_connect("localhost", "root", "", "college");
    if (!$conn) {
        die("Connection failed: " . mysqli_connect_error());
    }

    // ? are placeholders: user input is never pasted into the SQL
    $stmt = mysqli_prepare($conn, "INSERT INTO student (name, city, marks) VALUES (?, ?, ?)");

    // "ssi" = string, string, integer (one letter per ?)
    mysqli_stmt_bind_param($stmt, "ssi", $_POST["name"], $_POST["city"], $_POST["marks"]);

    // Run it; htmlspecialchars() makes the name safe to print
    if (mysqli_stmt_execute($stmt)) {
        echo "<p>Saved: " . htmlspecialchars($_POST["name"]) . "</p>";
    } else {
        echo "<p>Error: " . mysqli_error($conn) . "</p>";
    }
    mysqli_close($conn);
}
?>
  </body>
</html>
```

▶ **Run in XAMPP:** save as `24_insert_from_html_form_prepared_statement.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/24_insert_from_html_form_prepared_statement.php](http://localhost/24_insert_from_html_form_prepared_statement.php)**

---

## 25. Challenge Simple Shopping Cart

Asked in a previous paper. Uses a products table and a PHP session as the cart.

```php
<?php
// Start a session: it remembers the cart between page loads
session_start();
// Connect to MySQL and pick the college database
$conn = mysqli_connect("localhost", "root", "", "college");

// Stop with a message if the connection failed
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// One-time setup: make the product table
mysqli_query($conn, "CREATE TABLE IF NOT EXISTS product (
    id    INT AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(40),
    price INT)");

// Add 3 sample products only if the table is empty
if (mysqli_num_rows(mysqli_query($conn, "SELECT id FROM product")) == 0) {
    mysqli_query($conn, "INSERT INTO product (name, price) VALUES
        ('Notebook', 50), ('Pen', 10), ('Calculator', 450)");
}

// The cart is an array in the session: product id => quantity
if (!isset($_SESSION["cart"])) {
    $_SESSION["cart"] = [];
}

// Link ?add=ID adds one of that product
if (isset($_GET["add"])) {
    $id = (int) $_GET["add"];   // (int) keeps only a number, for safety
    $_SESSION["cart"][$id] = ($_SESSION["cart"][$id] ?? 0) + 1;
}

// Link ?clear=1 empties the cart
if (isset($_GET["clear"])) {
    $_SESSION["cart"] = [];
}

// Show every product with an "Add to cart" link
echo "<h2>Products</h2>";
$result = mysqli_query($conn, "SELECT * FROM product");
while ($p = mysqli_fetch_assoc($result)) {
    echo $p["name"] . " - Rs " . $p["price"]
       . " <a href='?add=" . $p["id"] . "'>Add to cart</a><br>";
}

// Show the cart: look up each product's price, add up the total
echo "<h2>Cart</h2>";
$total = 0;
foreach ($_SESSION["cart"] as $id => $qty) {
    $p = mysqli_fetch_assoc(mysqli_query($conn, "SELECT * FROM product WHERE id = " . (int) $id));
    $sub = $p["price"] * $qty;   // price x quantity
    $total += $sub;              // add to the grand total
    echo $p["name"] . " x $qty = Rs $sub<br>";
}
echo "<b>Total: Rs $total</b> <a href='?clear=1'>Clear cart</a>";

mysqli_close($conn);
?>
```

▶ **Run in XAMPP:** save as `25_challenge_simple_shopping_cart.php` in `C:\xampp\htdocs`, start Apache and MySQL, then open **[http://localhost/25_challenge_simple_shopping_cart.php](http://localhost/25_challenge_simple_shopping_cart.php)**