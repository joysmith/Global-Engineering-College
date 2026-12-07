# IWT Unit 4 – XML and PHP Programs

All programs of Unit 4, **Internet and Web Technology (CS-504 (A))**, B.Tech V Semester, RGPV. Click the copy icon at the top-right of any code block, paste it into the online tool shown under it, and run it.

Every program has been tested: the PHP code runs on PHP 8.3, the XML files are well-formed, the DTD examples are valid and the Schema example is valid.

## How to run the code

| Code type | Free online tool |
| --- | --- |
| PHP | [OneCompiler](https://onecompiler.com/php) · [myCompiler](https://www.mycompiler.io/online-php-compiler) · [W3Schools PHP Compiler](https://www.w3schools.com/php/php_compiler.asp) |
| XML + XSL (XSLT) | [FreeFormatter XSL Transformer](https://www.freeformatter.com/xsl-transformer.html) · [W3Schools XSLT editor](https://www.w3schools.com/xml/xsl_intro.asp) |
| XML well-formed check | [Liquid XML Validator](https://www.liquid-technologies.com/online-xml-validator) |
| XML + XSD | [Liquid XSD Validator](https://www.liquid-technologies.com/online-xsd-validator) |
| XML + DTD | [HiFi Toolkit DTD Validator](https://www.hifitoolkit.com/dtd-validator/) (internal DTD) |
| HTML / JavaScript | Save as `.html` and open in a browser |

**Forms, cookies, browser detection and redirect** need a real web server, so run them on your computer:

1. Install [XAMPP](https://www.apachefriends.org/) (free) and start **Apache** from the XAMPP Control Panel.
2. Save the file(s) in `C:\xampp\htdocs\iwt\`.
3. Open `http://localhost/iwt/<file name>` in your browser.

> Programs meant for online compilers print a new line with `"\n"`. In a browser page, use `"<br>"` instead.

## Contents

**Part A – XML**

- [1. Simple XML Document](#1-simple-xml-document)
- [2. Internal DTD](#2-internal-dtd)
- [3. External DTD](#3-external-dtd)
- [4. XML Schema (XSD)](#4-xml-schema-xsd)
- [5. Display XML using CSS](#5-display-xml-using-css)
- [6. Read XML using JavaScript (DOM)](#6-read-xml-using-javascript-dom)
- [7. Read XML using PHP](#7-read-xml-using-php)
- [8. XSLT – Transform XML into an HTML Table](#8-xslt--transform-xml-into-an-html-table)

**Part B – PHP**

- [9. Hello World and Comments](#9-hello-world-and-comments)
- [10. Variables and Constants](#10-variables-and-constants)
- [11. if Statement](#11-if-statement)
- [12. if...else Statement](#12-ifelse-statement)
- [13. if...elseif...else Statement](#13-ifelseifelse-statement)
- [14. switch Statement](#14-switch-statement)
- [15. while Loop](#15-while-loop)
- [16. do...while Loop](#16-dowhile-loop)
- [17. for Loop](#17-for-loop)
- [18. foreach Loop](#18-foreach-loop)
- [19. PHP inside HTML](#19-php-inside-html)
- [20. Indexed Array](#20-indexed-array)
- [21. Associative Array](#21-associative-array)
- [22. Multidimensional Array](#22-multidimensional-array)
- [23. User-defined Functions](#23-user-defined-functions)
- [24. String Functions](#24-string-functions)
- [25. Browser Detection](#25-browser-detection)
- [26. Browser Control – Redirect](#26-browser-control--redirect)
- [27. Form Processing (POST)](#27-form-processing-post)
- [28. File Handling – Write and Read](#28-file-handling--write-and-read)
- [29. Cookies](#29-cookies)
- [30. Sessions](#30-sessions)
- [31. OOP – Class, Object and Constructor](#31-oop--class-object-and-constructor)
- [32. OOP – Inheritance](#32-oop--inheritance)
- [33. Exception Handling](#33-exception-handling)

---

# Part A – XML

## 1. Simple XML Document

**student.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Student record -->
<student>
    <rollno>101</rollno>
    <name>Aman</name>
    <branch>CSE</branch>
    <marks>85</marks>
</student>
```

**Run on:** [Liquid XML Validator](https://www.liquid-technologies.com/online-xml-validator), or open it in a browser

**Output:** The browser shows the XML tree; the validator says the document is well-formed.

---

## 2. Internal DTD

**note.xml**

```xml
<?xml version="1.0"?>
<!DOCTYPE note [
  <!ELEMENT note (to, from, body)>
  <!ELEMENT to   (#PCDATA)>
  <!ELEMENT from (#PCDATA)>
  <!ELEMENT body (#PCDATA)>
]>
<note>
  <to>Rakesh</to>
  <from>Kavi</from>
  <body>Meeting on Monday at 1 pm</body>
</note>
```

**Run on:** [HiFi Toolkit DTD Validator](https://www.hifitoolkit.com/dtd-validator/)

**Output:** The document is valid.

---

## 3. External DTD

**book.xml**

```xml
<?xml version="1.0"?>
<!DOCTYPE book SYSTEM "book.dtd">
<book id="B1">
  <title>Web Technology</title>
  <author>Patrick</author>
</book>
```

**book.dtd**

```xml
<!ELEMENT book (title, author)>
<!ELEMENT title (#PCDATA)>
<!ELEMENT author (#PCDATA)>
<!ATTLIST book id CDATA #REQUIRED>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code))

**Output:** The document is valid.

> Online tools cannot open a second file. To test online, copy the rules from `book.dtd` inside `<!DOCTYPE book [ ... ]>` in `book.xml`.

---

## 4. XML Schema (XSD)

**book.xml**

```xml
<?xml version="1.0"?>
<book xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="book.xsd">
  <title>Web Engineering</title>
  <author>Prashant</author>
  <price>450</price>
</book>
```

**book.xsd**

```xml
<?xml version="1.0"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:element name="book">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="title"  type="xs:string"/>
        <xs:element name="author" type="xs:string"/>
        <xs:element name="price"  type="xs:integer"/>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

**Run on:** [Liquid XSD Validator](https://www.liquid-technologies.com/online-xsd-validator): paste the XML on one side and the XSD on the other

**Output:** The document is valid.

---

## 5. Display XML using CSS

**catalog.xml**

```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/css" href="catalog.css"?>
<catalog>
  <part>
    <name>Super Widget</name>
    <price>$1.95</price>
  </part>
  <part>
    <name>Deluxe Widget</name>
    <price>$2.95</price>
  </part>
</catalog>
```

**catalog.css**

```css
/* catalog.css - styles the elements of catalog.xml */
name  { display: block; font-weight: bold; color: blue; }
price { display: block; color: green; margin-bottom: 10px; }
```

**Run on:** keep both files in one folder and open `catalog.xml` in Firefox (or through XAMPP)

**Output:** Part names in bold blue and prices in green.

> Chrome blocks local XML style sheets, so use Firefox or XAMPP.

---

## 6. Read XML using JavaScript (DOM)

**read-xml.html**

```html
<!DOCTYPE html>
<html>
<body>
<h2>Reading XML with JavaScript</h2>
<script>
  var text = "<student><name>Aman</name></student>";
  var parser = new DOMParser();
  var xmlDoc = parser.parseFromString(text, "text/xml");
  document.write(xmlDoc.getElementsByTagName("name")[0].textContent);
</script>
</body>
</html>
```

**Run on:** your browser: save the file and double-click it

**Output:** `Aman`

---

## 7. Read XML using PHP

**read-xml.php**

```php
<?php
  // Reads XML from a string so it also runs in online compilers.
  // With a file, use: $xml = simplexml_load_file("student.xml");
  $data = "<student><rollno>101</rollno><name>Aman</name><marks>85</marks></student>";
  $xml  = simplexml_load_string($data);
  echo "Name: " . $xml->name . "\n";
  echo "Marks: " . $xml->marks . "\n";
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
Name: Aman
Marks: 85
```

---

## 8. XSLT – Transform XML into an HTML Table

**students.xml**

```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="students.xsl"?>
<class>
  <student rollno="100">
    <name>Vandana</name>
    <marks>85</marks>
  </student>
  <student rollno="101">
    <name>Aman</name>
    <marks>95</marks>
  </student>
</class>
```

**students.xsl**

```xml
<?xml version="1.0"?>
<xsl:stylesheet version="1.0"
     xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:template match="/">
  <html>
  <body>
    <h2>Students</h2>
    <table border="1">
      <tr><th>Roll No</th><th>Name</th><th>Marks</th></tr>
      <xsl:for-each select="class/student">
        <tr>
          <td><xsl:value-of select="@rollno"/></td>
          <td><xsl:value-of select="name"/></td>
          <td><xsl:value-of select="marks"/></td>
        </tr>
      </xsl:for-each>
    </table>
  </body>
  </html>
</xsl:template>
</xsl:stylesheet>
```

**Run on:** [FreeFormatter XSL Transformer](https://www.freeformatter.com/xsl-transformer.html): paste the XML in one box and the XSL in the other

**Output:** A heading **Students** and a table with rows (100, Vandana, 85) and (101, Aman, 95).

> To see it in a browser instead, keep both files in one folder and open `students.xml` through XAMPP.

---

# Part B – PHP

## 9. Hello World and Comments

**hello.php**

```php
<?php
  // single-line comment
  # also a single-line comment
  /* multi-line
     comment */
  echo "Hello World";
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `Hello World`

---

## 10. Variables and Constants

**variables.php**

```php
<?php
  $name = "Aman";      // string
  $age  = 20;          // integer
  $cgpa = 8.5;         // float
  $pass = true;        // boolean
  define("PI", 3.14);  // constant (no $ sign)
  echo "Name: $name, Age: $age\n";
  echo "CGPA: $cgpa, PI: " . PI;
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
Name: Aman, Age: 20
CGPA: 8.5, PI: 3.14
```

---

## 11. if Statement

**if.php**

```php
<?php
  $age = 20;
  if ($age >= 18) {
      echo "Eligible to vote";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `Eligible to vote`

---

## 12. if...else Statement

**if-else.php**

```php
<?php
  $x = 53;
  $y = 24;
  if ($x > $y) {
      echo "x is greater than y";
  } else {
      echo "x is not greater than y";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `x is greater than y`

---

## 13. if...elseif...else Statement

**if-elseif.php**

```php
<?php
  $marks = 80;
  if ($marks >= 85) {
      echo "Grade A";
  } elseif ($marks >= 70) {
      echo "Grade B";
  } elseif ($marks >= 55) {
      echo "Grade C";
  } else {
      echo "Fail";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `Grade B`

---

## 14. switch Statement

**switch.php**

```php
<?php
  $day = 3;
  switch ($day) {
      case 1:  echo "Monday";    break;
      case 2:  echo "Tuesday";   break;
      case 3:  echo "Wednesday"; break;
      default: echo "Invalid day";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `Wednesday`

---

## 15. while Loop

**while.php**

```php
<?php
  $i = 1;
  while ($i <= 5) {
      echo "$i ";
      $i++;
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `1 2 3 4 5`

---

## 16. do...while Loop

**do-while.php**

```php
<?php
  $i = 6;
  do {
      echo "$i ";        // runs once even though 6 <= 5 is false
      $i++;
  } while ($i <= 5);
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `6` (the body runs once even though the condition is false)

---

## 17. for Loop

**for.php**

```php
<?php
  for ($i = 1; $i <= 10; $i++) {
      echo "5 x $i = " . (5 * $i) . "\n";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
5 x 1 = 5
5 x 2 = 10
...
5 x 10 = 50
```

---

## 18. foreach Loop

**foreach.php**

```php
<?php
  $colors = array("red", "green", "blue");
  foreach ($colors as $c) {
      echo "$c\n";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
red
green
blue
```

---

## 19. PHP inside HTML

**index.php**

```php
<html>
<body>
  <h2>Welcome</h2>
  <p>Today is <?php echo date("d-m-Y"); ?></p>
  <?php
    for ($i = 1; $i <= 3; $i++) {
        echo "<p>Line $i</p>";
    }
  ?>
</body>
</html>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code)) to see the page; [OneCompiler](https://onecompiler.com/php) shows the HTML text

**Output:** A page with the heading Welcome, today's date and three lines.

---

## 20. Indexed Array

**indexed-array.php**

```php
<?php
  $colors = array("red", "blue", "green");
  echo $colors[1] . "\n";     // blue
  print_r($colors);           // whole array
  echo "Count: " . count($colors);
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
blue
Array
(
    [0] => red
    [1] => blue
    [2] => green
)
Count: 3
```

---

## 21. Associative Array

**associative-array.php**

```php
<?php
  $salary = array("Jai" => 35000, "Aman" => 45000, "Salu" => 50000);
  echo "Aman salary: " . $salary["Aman"] . "\n";
  foreach ($salary as $name => $amount) {
      echo "$name : $amount\n";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
Aman salary: 45000
Jai : 35000
Aman : 45000
Salu : 50000
```

---

## 22. Multidimensional Array

**multidimensional-array.php**

```php
<?php
  $emp = array(
      array(1, "Jai",  40000),
      array(2, "Aman", 50000),
      array(3, "Salu", 30000)
  );
  for ($row = 0; $row < 3; $row++) {
      echo $emp[$row][1] . " " . $emp[$row][2] . "\n";
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
Jai 40000
Aman 50000
Salu 30000
```

---

## 23. User-defined Functions

**functions.php**

```php
<?php
  function add($a, $b) {          // definition with parameters
      return $a + $b;             // return value
  }
  echo add(10, 20) . "\n";        // 30

  function greet($name = "Guest") {   // default argument
      echo "Hello $name\n";
  }
  greet();          // Hello Guest
  greet("Aman");    // Hello Aman
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
30
Hello Guest
Hello Aman
```

---

## 24. String Functions

**strings.php**

```php
<?php
  $s = "Hello World";
  echo strlen($s) . "\n";                       // 11
  echo str_word_count($s) . "\n";               // 2
  echo strtoupper($s) . "\n";                   // HELLO WORLD
  echo strrev($s) . "\n";                       // dlroW olleH
  echo strpos($s, "World") . "\n";              // 6
  echo substr($s, 0, 5) . "\n";                 // Hello
  echo str_replace("World", "PHP", $s) . "\n";  // Hello PHP
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
11
2
HELLO WORLD
dlroW olleH
6
Hello
Hello PHP
```

---

## 25. Browser Detection

**detect-browser.php**

```php
<?php
  // Run on a local server (XAMPP) and open in a browser.
  $agent = $_SERVER['HTTP_USER_AGENT'] ?? "Unknown";
  echo "User agent: $agent <br>";
  if (strpos($agent, "Firefox") !== false) {
      echo "You are using Firefox";
  } elseif (strpos($agent, "Chrome") !== false) {
      echo "You are using Chrome";
  } else {
      echo "Other browser";
  }
  // get_browser() needs the browscap setting in php.ini:
  // $info = get_browser(null, true);
  // print_r($info);
?>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code))

**Output:** Your browser's user agent and a line such as `You are using Chrome`.

---

## 26. Browser Control – Redirect

**redirect.php**

```php
<?php
  // header() must be called before any output.
  header("Location: detect-browser.php");   // redirect to another page
  exit();
?>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code))

**Output:** The browser moves to `detect-browser.php`.

> `header()` must be called before any output.

---

## 27. Form Processing (POST)

**form.html**

```html
<!DOCTYPE html>
<html>
<body>
<form action="welcome.php" method="post">
  Name:  <input type="text" name="uname"><br>
  Email: <input type="text" name="email"><br>
  <input type="submit" value="Submit">
</form>
</body>
</html>
```

**welcome.php**

```php
<?php
  $name  = $_POST["uname"] ?? "";
  $email = $_POST["email"] ?? "";
  if (empty($name)) {
      echo "Name is required";
  } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
      echo "Invalid email format";
  } else {
      echo "Welcome $name, your email is $email";
  }
?>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code))

**Output:** `Welcome <name>, your email is <email>`. Leave the name empty or type a wrong email to see the validation messages.

> Keep both files in the same folder and open `form.html` through XAMPP.

---

## 28. File Handling – Write and Read

**file-write-read.php**

```php
<?php
  // writing
  $f = fopen("test.txt", "w") or die("Unable to open file");
  fwrite($f, "Welcome to PHP file handling");
  fclose($f);

  // reading
  $f = fopen("test.txt", "r");
  echo fread($f, filesize("test.txt"));
  fclose($f);
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php) or XAMPP

**Output:** `Welcome to PHP file handling`

---

## 29. Cookies

**cookie.php**

```php
<?php
  // Run on a local server (XAMPP). Refresh the page once to see the cookie.
  setcookie("username", "Aman", time() + 3600);   // expires in 1 hour

  if (isset($_COOKIE["username"])) {
      echo "Welcome " . $_COOKIE["username"];
  } else {
      echo "Cookie has been set. Refresh the page.";
  }
  // Delete: setcookie("username", "", time() - 3600);
?>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code))

**Output:** First visit: `Cookie has been set. Refresh the page.` After refresh: `Welcome Aman`

---

## 30. Sessions

**session.php**

```php
<?php
  session_start();                       // start or resume a session
  $_SESSION["firstname"] = "Aman";      // store values
  $_SESSION["lastname"]  = "Rajput";
  echo "My name is " . $_SESSION["firstname"] . " " . $_SESSION["lastname"];
  // Logout: session_destroy();
?>
```

**Run on:** XAMPP (local server, see [How to run](#how-to-run-the-code)) (also runs on [OneCompiler](https://onecompiler.com/php))

**Output:** `My name is Aman Rajput`

---

## 31. OOP – Class, Object and Constructor

**class-object.php**

```php
<?php
  class Student {
      public $name;
      public $marks;

      function __construct($n, $m) {
          $this->name  = $n;
          $this->marks = $m;
      }
      function show() {
          echo "Name: $this->name, Marks: $this->marks\n";
      }
  }

  $s1 = new Student("Aman", 85);
  $s1->show();
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `Name: Aman, Marks: 85`

---

## 32. OOP – Inheritance

**inheritance.php**

```php
<?php
  class Animal {
      function eat() { echo "Eating\n"; }
  }
  class Dog extends Animal {               // Dog inherits Animal
      function bark() { echo "Barking\n"; }
  }

  $d = new Dog();
  $d->eat();      // inherited method
  $d->bark();     // own method
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:**

```text
Eating
Barking
```

---

## 33. Exception Handling

**exception.php**

```php
<?php
  function divide($a, $b) {
      if ($b == 0) {
          throw new Exception("Division by zero");
      }
      return $a / $b;
  }
  try {
      echo divide(10, 0);
  } catch (Exception $e) {
      echo "Error: " . $e->getMessage();
  }
?>
```

**Run on:** [OneCompiler](https://onecompiler.com/php)

**Output:** `Error: Division by zero`

---

## Quick exam tips

- **Well-formed vs valid:** every valid XML document is well-formed, but not every well-formed document is valid.
- **DTD vs XSD:** XSD is written in XML and supports data types and namespaces; DTD does not.
- **GET vs POST:** GET sends data in the URL (visible, limited); POST sends it in the request body (hidden, no practical limit).
- **Cookie vs session:** a cookie is stored in the browser (about 4 KB); a session is stored on the server.
- **Inheritance in PHP:** use `extends`. PHP has no multiple inheritance for classes; use interfaces or traits.

[Back to top](#iwt-unit-4--xml-and-php-programs)
