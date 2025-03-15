# Welcome to the Object Oriented Programming wiki!
Name: Phung Thai\
Class: 2143 OOP - Spring 2025

# [Home](Home)

<details>
  <summary> Abstraction</summary>

- [Types of Abstraction](Abstraction#types-of-abstraction)
  - [Abstraction using Classes](Abstraction#abstraction-using-classes)
  - [Abstraction in Header Files](Abstraction#abstraction-in-header-files)
  - [Abstraction using Access Specifiers](Abstraction#abstraction-using-access-specifiers)
</details>

# Definitions

## Classes
> A ***class*** is a data type that [_encapsulates_](#encapsulation) data and the functions (methods) that manipulate them together. Classes have accessed levels _(private, protected, public)_ that control what can be accessed and modified outside the class. A class does not allocate memory but is just being defined, but an instance of a class (an object) does allocate memory. 

> **Example:**
```ruby
#include <iostream>
using namespace std;

class Car 
{
private
    string brand;  // Car brand
    string model;  // Car model
    int year;      // Manufacturing year
public:
    // Constructor to initialize car details
    Car(string b, string m, int y) 
    {
        brand = b;
        model = m;
        year = y;
    }

    // Function to display car details
    void printInfo() 
    {
        cout << "Brand: " << brand << ", Model: " << model << ", Year: " << year << endl;
    }
};
```


## Objects
> An ***object*** is an _instance_ of a class. It represents a real-world entity with unique values for its attributes and can perform actions through methods.

> **Example**:

```ruby
class Car 
{
public:
    string brand;
    int year;

    Car(string b, int y) {
        brand = b;
        year = y;
    }
};

int main() 
{
    Car car1("Toyota", 2020); // Creating an object
    Car car2("Honda", 2022);   // Another object
    return 0;
}
```


## Instance Variables
> ***Instance variables*** are attributes that belong to an object and hold its state. Each object has its own copy of instance variables.


## Member Variables
> ***Member variables*** are variables defined within a class. They can be instance variables (specific to an object) or class variables (shared among all objects of the class).


## Class Variables
> A ***class variable***, also known as a _static member variable_, is a variable that is shared among all instances (objects) of a class. It contrasts with instance variables, where each object has its own separate copy. Class variables are declared using the static keyword within the class definition, but outside any member function or constructor.

> **Example:**

```ruby
class Counter {
public:
    static int count; // Shared among all objects

    Counter() { count++; }
};

int Counter::count = 0;
```


## Static Methods
> ***Static methods*** belong to the class rather than an instance. They can be accessed without creating an object.

> **Example**:
```
insert code here
```

## Constructors 
> A ***constructor*** is a special function that initializes an object when it is created. It has the same name as the class and does not have a return type. The three main types of constructors are:\
> 1. **Default constructor (not parameterized):**\
Has no parameters and is used to assign default values to member variables.\
> 2. **Parameterized constructor:**\
Is used to assign specific values to member variables via arguments passed in when the constructor is called.\
> 3. **Copy constructor:**\
Creates a copy of another instance of a class. 


## Destructor
> A ***destructor*** is a special function called automatically when an object is destroyed. 
> - It is used for cleaning up resources (like memory, files, or network connections).
> - It has the same name as the class prefixed with **~**.
> - It takes on parameters and has no return type.

**Example:**

```ruby
class Example {
public:
    Example() { cout << "Constructor called!" << endl; }
    ~Example() { cout << "Destructor called!" << endl; }
};

int main() {
    Example obj; // Constructor is called
    return 0; // Destructor is called when obj goes out of scope
}
```

## Encapsulation
> ***Encapsulation*** is the bundling of data (variables) and the methods (functions) that operate on that data into a single unit, often a class, and controlling access to that data. A key aspect of encapsulation is restricting direct access to the internal data (variables) of an object. This is often achieved by making data members private or protected, meaning they can only be accessed from within the class itself or its subclasses. 


## Inheritance
> ***Inheritance*** allows a new class (called a subclass or derived class) to acquire properties and behaviors from an existing class (parent class or superclass). This promotes code reusability and hierarchy structuring.
> - Subclass can reuse the data and methods of superclass.
> - Changes made in the superclass will automatically apply to the superclass.

> **Example:**

```ruby
class Vehicle 
{
public:
    string brand = "Ford";
};

class Car : public Vehicle 
{
public:
    string model = "Mustang";
};

int main() 
{
    Car myCar;
    cout << myCar.brand << " " << myCar.model << endl;
    return 0;
}
```

## Polymorphism 
> ***Polymorphism*** means "many forms" and refers to the ability of different classes to respond to the same method call in a way appropriate to their type. There are two primary types of polymorphism:
> 1. Compile-Time Polymorphism (Static Polymorphism):\
Achieved through method overloading (same method name with different parameter lists) and operator overloading (insert link). The decision about which method to call its made at compile time.
> 2. Run-Time Polymorphism (Dynamic Polymorphism)
Achieved through method overriding (insert link), where a subclass provides a specific implementation of a method already defined in its superclass. The decision about which method implementation to execute is made at run time, usually through a mechanism like virtual functions (insert link) or interfaces.





