
#### 01 How to Create a simple class

```cpp
#include <iostream>
#include <string>
using namespace std;

// How to create class
class Pen {
    // class member variable
private:
    string color;
    int price;

    // class member function 
public:
    
    void write() {
        cout << "Pen class working";
    }


};

int main() {
    // How to create an instance/object of class
    Pen blackPen;
    blackPen.write();
    return 0;
}
```

<br>
<br>


#### 02 How to create getter and setter function

```cpp
#include <iostream>
#include <string>
using namespace std;

// How to create class
class Pen {
    // class member variable
private:
    string color;
    int price;

    // class member function
public:
    // setters function
    void setColor(string mcolor) {
        color = mcolor;
    }

    void setPrice(int mPrice) {
        price = mPrice;
    }

    // getter function
    string getColor() {
        return color;
    }

    int getPrice() {
        return price;
    }

};

int main() {
    // How to create an instance/object of class
    Pen blackPen;

    blackPen.setColor("Black");
    blackPen.setPrice(120);

    cout << blackPen.getColor() << endl << blackPen.getPrice() << endl;
    return 0;
}
```


<br>
<br>

#### 03 How to create constructor function in a simple class

```cpp
#include <iostream>
#include <string>
using namespace std;

class Pen {
private:
    string color;
    int price;

public:
    
    Pen(string mcolor, int mprice) {
        color = mcolor;
        price = mprice;
    }

    string getColor() {return color;}
    int getPrice() {return price;}

    void setColor(string mcolor) {color = mcolor;}
    void setPrice(int mprice) {price = mprice;}

};

int main() {
    Pen blackPen("black", 120);




    return 0;
}
```

<br>
<br>

#### 04 How to perform constructor overloading -Polymorphism

```cpp
#include <iostream>
#include <string>
using namespace std;

class Pen {
private:
    string color;
    int price;

public:
    // Default constructor, Constructor function  with no input
    Pen() {
        cout << "default constructor" << endl;
    }

    // Constructor function  with single input
    Pen(string mcolor) {
        color = mcolor;
        cout << "single parameter constructor" << endl;
    }

    // Constructor function with 2 inputs 
    Pen(string mcolor, int mprice) {
        color = mcolor;
        price = mprice;
        cout << "two parameter constructor" << endl;
    }

    // getter functions
    string getColor() {return color;}
    int getPrice() {return price;}

    // setter function
    void setColor(string mcolor) {color = mcolor;}
    void setPrice(int mprice) {price = mprice;}

};

int main() {
    Pen redPen;
    Pen blackPen("black", 120);
    Pen bluePen("blue");
    
    return 0;
}
```


<br>
<br>



#### 05 Area of rect and perimeter
```cpp
#include <iostream>
using namespace std;

class Rectangle {
private:
    double length;
    double width;

public:

    // Area = length x width
    double getArea(double mlength, double mwidth) {
        length = mlength;
        width = mwidth;
        return length * width;
    }


    // Perimeter = 2 x (length + width)
    double getPerimeter(double mlength, double mwidth) {
        length = mlength;
        width = mwidth;
        return 2 * (length + width);
    }

};

int main() {
    double l, w, area, perimeter;
    cout << "Enter length of rectangle: ";
    cin >> l;
    cout << "Enter width of rectangle: ";
    cin >> w;

    Rectangle r;
    area = r.getArea(l, w);
    perimeter = r.getPerimeter(l, w);

    cout << "area of rect " << area << endl;
    cout << "perimeter of rect " << perimeter << endl;

    return 0;
}

// Enter length of rectangle: 4
// Enter width of rectangle: 5
// area of rect 20
// perimeter of rect 18
```


#### 06 Inheritance

```cpp

#include <iostream>
using namespace std;

class Pen {
protected:
    int price;
public:
    void showBasePen() {
        cout << "Base Class" << endl;
    }
};

class MagicPen : public Pen {   // single inheritance
public:
    void showMagicPen() {
        cout << "Derived Class" << endl;
    }

    void setPrice(int p) {
        price = p;       // allowed: derived class can use protected member
    }

    void showPrice() {
        cout << "Price: " << price << endl;
    }
};

int main() {
    MagicPen obj;
    obj.showBasePen();
    obj.showMagicPen();
    obj.setPrice(100);   // instead of obj.price = 100;
    obj.showPrice();
    return 0;
}


```

<br>
<br>

#### 07 Function Overloading

```cpp
// Slide 5: Function Overloading
#include <iostream>
using namespace std;

int add(int a, int b)
{ return a + b; }

double add(double a, double b)
{ return a + b; }

int add(int a, int b, int c)
{ return a + b + c; }

int main() {
  cout << add(2, 3);     // 5
  cout << add(2.5, 1.5); // 4
  cout << add(1, 2, 3);  // 6
}

```


<br>
<br>



#### 08 Operator overloading


When an operator is overloaded with multiple jobs, it is know as operator overloading

- It is a way to implement compile time polymorphism

#### Rules to remember
- Any symbol can be used as function name
- If it is a valid operator in C language
- If it is preceded by operator keyword
- You can not overload sizeof and ? : operator

```cpp
// Slide 6: Operator Overloading
// Program: add two complex numbers using an overloaded + operator
#include <iostream>
using namespace std;

class Complex {
  int re, im;                  // real part and imaginary part (private)

public:
  Complex(int r=0, int i=0)    // constructor with default values 0
  { re = r; im = i; }

  // Overload + : called as a.operator+(b)
  Complex operator+(Complex c) {
    return Complex(re+c.re, im+c.im); // new object = sum of both parts
  }

  void show()                  // print in the form re+imi
  { cout << re << "+" << im << "i"; }
};

int main() {
  Complex a(2,3), b(1,4);      // a = 2+3i, b = 1+4i
  Complex c = a + b;           // compiler converts to a.operator+(b)
  c.show();                    // Output: 3+7i
  return 0;
}

```

or 

```cpp
#include<iostream>
using namespace std;

class Complex{
private:
    int a;
    int b;

public:
    void setData(int x, int y){
        a = x;
        b = y;
    }

    void showData(){
        cout << a << " " << b << endl;
    }

    // how to use preexisting operator name for function naming
    Complex operator +( Complex c){
        Complex temp;
        temp.a = a + c.a;
        temp.b = b + c.b;
        return(temp);
    }
};


int main(){
    Complex c1, c2, c3;
    c1.setData(3, 4);
    c2.setData(5, 6);

    // won't work compiler don't know the definition
    // c3 = c1 + c2;

    // Approach 1: can be written as
    c3 = c1.operator + (c2);

    // Approach 2: can be written as
     // c1 call add function and passes c2 as argument, then what returns by + is assigned to c3
    c3 = c1 + c2;

    c3.showData();

    return 0;
}

// Binary operator overloading
// c3 = c1 + c2
// here c1 is the caller object
```

<br>
<br>


#### 09 Method Overriding

```cpp
// Slide 7: Method Overriding
#include <iostream>
using namespace std;

class Animal {
public:
  void sound()
  { cout << "Animal sound"; }
};

class Dog : public Animal {
public:
  void sound()          // overrides
  { cout << "Dog barks"; }
};

int main() {
  Dog d;
  d.sound();   // Dog barks
}
```


<br>
<br>


#### 10 Virtual Function

```cpp

#include <iostream>
using namespace std;   // fixed: semicolon, not colon

class Animal {
public:
    virtual void sound() {
        cout << "Animal sound" << endl;
    }
    virtual ~Animal() {}   // virtual destructor (good practice)
};

class Dog : public Animal {
public:
    void sound() override {   // 'override' lets the compiler check it
        cout << "Dog barks" << endl;
    }
};

int main() {
    Dog d;
    Animal &r = d;   // base-class reference to a Dog
    r.sound();       // Output: Dog barks
    return 0;
}
```

or

```cpp
#include <iostream>     // Lets us use cout and endl for printing to the screen
using namespace std;    // So we can write cout instead of std::cout

// ---------------- Base class ----------------
class Animal {
public:                 // Members below can be used from outside the class
    // 'virtual' means the function to call is chosen at RUNTIME,
    // based on the real type of the object, not the reference/pointer type.
    virtual void sound() {
        cout << "Animal sound" << endl;   // Default behaviour for a generic animal
    }

    // Virtual destructor: if a derived object (like Dog) is deleted through
    // an Animal pointer, the Dog destructor runs too. This prevents
    // resource leaks. It's good practice whenever a class has virtual functions.
    virtual ~Animal() {}
};

// ---------------- Derived class ----------------
// 'public Animal' means Dog inherits from Animal (a Dog IS-A Animal).
// Public members of Animal stay public in Dog.
class Dog : public Animal {
public:
    // This overrides (replaces) Animal's sound() for Dog objects.
    // 'override' asks the compiler to check that a matching virtual
    // function really exists in the base class. A typo (e.g. 'Sound')
    // then causes a compile error instead of a silent bug.
    void sound() override {
        cout << "Dog barks" << endl;      // Dog-specific behaviour
    }
};

// ---------------- Program starts here ----------------
int main() {
    Dog d;              // Create a real Dog object named d

    // r is a reference of type Animal& that refers to the Dog object d.
    // Static type (what the compiler sees): Animal
    // Dynamic type (what actually exists): Dog
    Animal &r = d;

    // Because sound() is virtual, C++ looks at the actual object (Dog)
    // at runtime, through the vtable, and calls Dog::sound().
    // Without 'virtual', this would call Animal::sound() instead.
    r.sound();          // Output: Dog barks

    return 0;           // Tell the operating system the program ended successfully
}
```

<br>
<br>



#### 11 Pure Virtual Function & Abstract Class

```cpp
// Slide 12: Pure Virtual Function & Abstract Class
#include <iostream>
using namespace std;

class Shape {                  // abstract class
public:
  virtual void draw() = 0;     // pure virtual function (no body)
};

class Circle : public Shape {  // derived class
public:
  void draw()                  // must override draw()
  { cout << "Drawing Circle"; }
};

int main() {
  // Shape s;                  // Error: cannot create object of abstract class
  Circle c;                    // object of derived class
  Shape &s = c;                // base reference refers to Circle
  s.draw();                    // Output: Drawing Circle
  return 0;
}
```


<br>
<br>

#### 12 Friend function

```cpp

// Slide 14: Friend Function
// Program: a non-member function accessing private data using friend
#include <iostream>
using namespace std;

class Box {
  int len;                     // private data member
public:
  Box(int l) { len = l; }      // constructor sets len
  friend void show(Box b);     // show() is a friend: it can access private len
};

void show(Box b) {             // normal function, NOT a member of Box
  cout << b.len;               // allowed only because show() is a friend
}                              // (no Box:: and no 'friend' keyword here)

int main() {
  Box b(10);                   // object with len = 10
  show(b);                     // called like a normal function, not b.show()
                               // Output: 10
  return 0;
}
```

<br>
<br>

#### 13 Static

```cpp

// Slide 16: Static Data Member & Static Member Function
// Program: count how many Student objects are created
#include <iostream>
using namespace std;

class Student {
  static int count;            // static data member: ONE copy shared by all objects
public:
  Student() { count++; }       // constructor: runs for every new object, adds 1
  static void show()           // static function: can use only static members
  { cout << count; }           // (it has no 'this' pointer)
};

int Student::count = 0;        // static member must be defined outside the class

int main() {
  Student s1, s2, s3;          // 3 objects -> constructor runs 3 times -> count = 3
  Student::show();             // called using class name, no object needed
                               // Output: 3
  return 0;
}
```


#### 14 Passing Arguments by Value or Reference

Passing Arguments by Value


```cpp
#include <iostream>
using namespace std;

double increasePrice(double price){
    price = price * 1.2;
// price *= 1.2;
    return price;
}


int main() {
    double price = 100;

// copy of price-value is passed to function which would use memory
    price = increasePrice(price);
    cout << price;
    return 0;
}


/* output
120
*/

```

<br>

##### Passing Arguments by Reference

When we have large no. of data for processing, copy by value is bit expensive in term of memory so we pass by reference i.e location of memory

```cpp

#include <iostream>
using namespace std;

// &: a reference or address operator
void increasePrice(double& price){
    price = price * 1.2;
// price *= 1.2;
}


int main() {
    double price = 100;

// ref of price-value is passed to function which won't use memory
    increasePrice(price);
    cout << price;
    return 0;
}


/* output
120
*/

```

another example Second example passing arguments by Reference

```cpp
#include <iostream>
using namespace std;

// &: a reference or address operator
void greet(string& name){
    cout << "Hello " << name;
}


int main() {
    string name = "Joy";
// passing address or references
    greet(name);

    return 0;
}



/* output
Hello Joy
*/
```


<br>
<br>

#### 15. String functions (string.h / cstring)

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main() {
    char s1[30] = "Hello";
    char s2[] = "World";

    cout << strlen(s1) << endl;     // length of s1
    strcat(s1, s2);                 // s1 = HelloWorld
    cout << s1 << endl;
    strcpy(s2, "Hi");               // s2 = Hi
    cout << strcmp("abc", "abc");   // 0 means equal
    return 0;
}
```

<br>
<br>

#### 16. C++ string class – creating objects & operators

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s1;            // empty string
    string s2("xyz");     // one-argument constructor
    string s3 = "OOP";    // initialize
    s1 = s3;              // assignment
    s2 = s1 + " Unit";    // concatenation
    s2 += "-5";           // append

    cout << "s1 = " << s1 << endl;
    cout << "s2 = " << s2 << endl;
    if (s1 == s3)         // comparison
        cout << "s1 and s3 are equal" << endl;
    cout << "First char of s2: " << s2[0] << endl;   // subscript
    return 0;
}
```

<br>
<br>


#### 17. string member functions

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s1 = "OOPM";
    string s3 = s1 + " Unit 5";

    cout << s3 << endl;
    cout << s3.length() << endl;   // number of characters
    s3.insert(4, "!");             // OOPM! Unit 5
    cout << s3.find("Unit");       // position of "Unit"
    if (s1 == "OOPM")
        cout << " Equal";
    return 0;
}
```

<br>
<br>

#### Exception Handling

#### 18. Division by zero

```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cout << "Enter a and b: ";
    cin >> a >> b;
    try {
        if (b == 0)
            throw b;              // throw exception
        cout << "Result = " << a / b;
    }
    catch (int x) {               // catch exception
        cout << "Error: Division by zero";
    }
    cout << "\nEND";
    return 0;
}

```

<br>
<br>

#### 19. Evaluate R = z / (x − y) (RGPV June 2023)
```cpp
#include <iostream>
using namespace std;

int main() {
    float x, y, z, R;
    cout << "Enter x, y, z: ";
    cin >> x >> y >> z;
    try {
        if (x - y == 0)
            throw "Division by zero!";
        R = z / (x - y);
        cout << "R = " << R;
    }
    catch (const char *msg) {
        cout << "Exception: " << msg;
    }
    return 0;
}
```

<br>
<br>

#### 20. Throw an exception for a negative number (RGPV June 2025)

```cpp
#include <iostream>
using namespace std;

int main() {
    int num;
    cout << "Enter a number: ";
    cin >> num;
    try {
        if (num < 0)
            throw num;
        cout << "You entered " << num;
    }
    catch (int n) {
        cout << n << " is negative!";
    }
    return 0;
}
```

<br>
<br>

#### 21. Multiple catch & catch-all

```cpp
#include <iostream>
using namespace std;

int main() {
    int ch;
    cout << "Enter choice (1-3): ";
    cin >> ch;
    try {
        if (ch == 1) throw 10;      // int
        if (ch == 2) throw 'A';     // char
        if (ch == 3) throw 2.5;     // double
        cout << "No exception";
    }
    catch (int i)  { cout << "int caught: " << i; }
    catch (char c) { cout << "char caught: " << c; }
    catch (...)    { cout << "other caught"; }   // catch-all, always last
    return 0;
}
```

#### Multithreading
#### 22. Creating a thread using a function

```cpp
#include <iostream>
#include <thread>
using namespace std;

void task() {
    for (int i = 1; i <= 3; i++)
        cout << "Child " << i << endl;
}

int main() {
    thread t(task);     // thread starts
    t.join();           // wait for it to finish
    return 0;
}
```


#### 23. Creating a thread using a class (function object)

```cpp
#include <iostream>
#include <thread>
using namespace std;

class MyTask {
public:
    void operator()() {
        cout << "Running" << endl;
    }
};

int main() {
    MyTask obj;
    thread t(obj);      // thread starts
    t.join();
    return 0;
}
```

<br>
<br>


#### 24. Thread synchronization using mutex

```cpp
#include <iostream>
#include <thread>
#include <mutex>
using namespace std;

mutex m;
int balance = 1000;

void withdraw(int amt) {
    m.lock();                   // only one thread at a time
    balance = balance - amt;
    m.unlock();
}

int main() {
    thread t1(withdraw, 200);
    thread t2(withdraw, 300);
    t1.join();
    t2.join();
    cout << "Balance = " << balance;
    return 0;
}

```

#### Data Collections
#### 25. vector and map

```cpp
#include <iostream>
#include <vector>
#include <map>
using namespace std;

int main() {
    vector<int> marks = {70, 85, 90};
    marks.push_back(60);              // add at end
    for (int m : marks)
        cout << m << " ";

    map<int, string> student;
    student[101] = "Amit";            // key -> value
    student[102] = "Neha";
    cout << "\n" << student[102];
    cout << "\nSize: " << marks.size();
    return 0;
}

```

#### Case Studies
#### 26. ATM system

```cpp
#include <iostream>
using namespace std;

class Account {
    int pin;
    float balance;
public:
    Account(int p, float b) { pin = p; balance = b; }
    bool verify(int p) { return p == pin; }
    void deposit(float amt) { balance += amt; }
    void withdraw(float amt) {
        if (amt > balance)
            throw "Insufficient balance";
        balance -= amt;
    }
    float getBalance() { return balance; }
};

int main() {
    Account acc(1234, 5000);
    try {
        if (!acc.verify(1234))
            throw "Wrong PIN";
        acc.withdraw(7000);
    }
    catch (const char *msg) {
        cout << msg;
    }
    return 0;
}
```


#### 27. Library Management System

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;

class Book {
public:
    int id;
    string title;
    bool issued;
    Book(int i, string t) { id = i; title = t; issued = false; }
};

class Library {
    vector<Book> books;               // collection
public:
    void addBook(Book b) { books.push_back(b); }
    void issueBook(int id) {
        for (Book &b : books)
            if (b.id == id) {
                if (b.issued)
                    throw "Already issued";
                b.issued = true;
                cout << b.title << " issued\n";
                return;
            }
        throw "Invalid Book ID";
    }
};

int main() {
    Library lib;
    lib.addBook(Book(1, "OOPM"));
    try {
        lib.issueBook(1);
        lib.issueBook(1);             // same book again
    }
    catch (const char *m) {
        cout << m;
    }
    return 0;
}
```