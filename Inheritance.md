<ins>**📖 Definition:**
- **Inheritance** allows a new class (called a **[subclass](#subclass)** or **derived class**) to acquire properties and behaviors from an existing class (**[superclass](#superclass)** or parent). This promotes code reusability and hierarchy structuring. 
   - Subclass can reuse the data and methods of the superclass.
   - Changes made in the superclass will automatically apply to the superclass.
---

## 🦸 Superclass (Base Class)

-  A **superclass** (also called a **base class** or **parent class**) is the class that provides common attributes and methods to be inherited by another class.
---

## 👶 Subclass (Derived Class)

- A **subclass** (also called a **derived class** or **child class**) is the class that inherits from the superclass. It can:
   - Use attributes and methods of the superclass.
   - Add new attributes and methods.
   - Override existing methods.
---

<ins>**🤖 Syntax of Inheritance in C++:**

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

<ins>**References:**

https://www.geeksforgeeks.org/inheritance-in-c/