<ins>**📖 Definition:**
- A ***constructor*** is a special member function that initializes an object when it is created. It **has the same name as the class** and **does not have a return type (not even void)**. 

- A ***constructor*** is different from normal functions in following ways:
   - Constructor has **same name** as the class itself.
   - **Default constructors** don’t have input arguments. However, **Copy and Parameterized Constructors** have input arguments.
   - Constructors **don’t** have return type.
   - A constructor is automatically called when an object is created.
   - It must be placed in **public** section of class.
   - If we do not specify a constructor, C++ compiler generates a default constructor for object (expects no parameters and has an empty body).

# ✅ The three main types of constructors

## **1. Default constructor (not parameterized)**
- Has no parameters and is used to assign default values to member variables.

```c++
#include <iostream>
using namespace std;

class Car 
{
public:
    string brand;
    int year;

    // Default Constructor
    Car() {
        brand = "Unknown";
        year = 0;
    }

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() 
{
    Car car1;  // Calls default constructor
    car1.display();  // Output: Brand: Unknown, Year: 0
}
```

## **2. Parameterized constructor**
- Is used to assign specific values to member variables via arguments passed in when the constructor is called.

```c++
class Car 
{
public:
    string brand;
    int year;

    // Parameterized Constructor
    Car(string b, int y) {
        brand = b;
        year = y;
    }

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() 
{
    Car car1("Toyota", 2020);  // Calls parameterized constructor
    car1.display();  // Output: Brand: Toyota, Year: 2020
}
```

## **3. Copy constructor**
   - Creates a copy of another instance of a class.

```c++
class Car 
{
public:
    string brand;
    int year;

    // Parameterized Constructor
    Car(string b, int y) {
        brand = b;
        year = y;
    }

    // Copy Constructor
    Car(const Car &obj) {
        brand = obj.brand;
        year = obj.year;
    }

    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() 
{
    Car car1("Honda", 2018);
    Car car2 = car1;  // Calls copy constructor

    car1.display();  // Output: Brand: Honda, Year: 2018
    car2.display();  // Output: Brand: Honda, Year: 2018
}
```

## 💡 When to Use Constructors?

- When you need to **initialize objects automatically.**
- When you want to **enforce default values.**
- When you want to **simplify object creation** by allowing different ways to initialize objects.
- When you need to **copy an object efficiently** (copy constructor).
