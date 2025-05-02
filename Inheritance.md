<ins>**📖 Definition:**
- ***Inheritance*** allows a new class (called a [subclass](#Subclass) or **derived class**) to acquire properties and behaviors from an existing class ([superclass](#Superclass) or parent). This promotes code reusability and hierarchy structuring. 
   - Subclass can reuse the data and methods of the superclass.
   - Changes made in the superclass will automatically apply to the superclass.
---

# 🦸 Superclass (Base Class)

-  A **superclass** (also called a **base class** or **parent class**) is the class that provides common attributes and methods to be inherited by another class.
---

# 👶 Subclass (Derived Class)

- A **subclass** (also called a **derived class** or **child class**) is the class that inherits from the superclass. It can:
   - Use attributes and methods of the superclass.
   - Add new attributes and methods.
   - Override existing methods.
---

# 🤖 Syntax of Inheritance in C++

<img src= "https://www.programiz.com/sites/tutorial2program/files/cpp-function-overriding.png" width="400" height="500">


<ins>**Example `code`:**
```c++

// Base class: Vehicle
class Vehicle 
{
public:
    string brand = "Ford";
};

// Derived class: Car inherits from Vehicle
class Car : public Vehicle 
{
public:
    string model = "Mustang";
};

int main() 
{
    Car myCar; // Create an object of the derived class Car
    
    // Accessing 'brand' from the base class and 'model' from the derived class
    cout << myCar.brand << " " << myCar.model << endl;
    return 0;
}
```
---

# Multiple Inheritance

📖 <ins>**Definition:**
- **Mulitple inheritance** means a class can **inherit from more than one base class**. In other words, **a single derived class** can inherit **features (data & behaviors)** from **multiple parent classes**.

## ❓ Why Use Multiple Inheritance?
- It is useful when a class logically **is-a** type of multiple things and should reuse behavior from more than one source.

## 🤖 Syntax:
```c++
class A {
public:
    void greet() {
        cout << "Hello from A" << endl;
    }
};

class B {
public:
    void sayBye() {
        cout << "Bye from B" << endl;
    }
};

// Class C inherits from both A and B
class C : public A, public B {
};

int main()
{
    C obj;
    obj.greet();     // From class A
    obj.sayBye();    // From class B
}
```

### <ins>Real-Life Example: 
- **Copier = Printer + Scanner**
```c++
class Printer {
public:
    void print() {
        cout << "Printing..." << endl;
    }
};

class Scanner {
public:
    void scan() {
        cout << "Scanning..." << endl;
    }
};

class Copier : public Printer, public Scanner {
    // Inherits print() and scan()
};

int main() 
{
     Copier c;
     c.print();  // Output: Printing...
     c.scan();   // Output: Scanning...
}
```
- The `Copier` class **reuses functionality** from two existing `Printer` and `Scanner` classes
- This avoids rewriting the same code in `Copier`
---

## ⚠️ Diamond Problem

- The **diamond problem** happens when two base classes both inherit from the same base class, and a derived class inherits from both of them.
- This creates *ambiguity**. Which version of the top base class should be used?

<ins>**Example:**
```c++
class A {
public:
    void hello() { cout << "Hello from A" << endl; }
};

class B : public A {};
class C : public A {};
class D : public B, public C {};  // Inherits A twice!

int main()
{
     D obj;
     obj.hello(); // ERROR!!! ambiguous, which A? 
}
```
- To avoid the diamond problem, use **virtual inheritance**
```c++
class B : virtual public A {};
class C : virtual public A {};
class D : public B, public C {};  // ✅ Now only one A is shared
```
- Now obj.hello() works without ambiguity
---

## 💡 When to Use Multiple Inheritance
- Use when:
  - Need to **reuse functionality** from **two unrelated classes**
- Avoid when:
  - The hierarchy becomes **confusing or hard to maintain** 
  - There's **repeated functionality** between base classes.

<ins>**Example: Confusing Inheritance**
```c++
class Swimmer {
public:
    void move() { cout << "Swimming..." << endl; }
};

class Flyer {
public:
    void move() { cout << "Flying..." << endl; }
};

// Duck inherits from both Swimmer and Flyer
class Duck : public Swimmer, public Flyer {};

int main()
{
    Duck d;
    d.move();  // ❌ Compiler error: ambiguous!
}
```
- It's unclear which behavior `Duck` should inherit: swim, fly or both?

---

<ins>**References:**

https://www.geeksforgeeks.org/inheritance-in-c/

https://www.geeksforgeeks.org/multiple-inheritance-in-c/