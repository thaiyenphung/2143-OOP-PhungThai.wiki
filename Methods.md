<ins>**📖 Definition:**
- In OOP, ***methods***, also known as ***member functions***, are functions associated with a class and its [objects](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Classes-and-Objects). They define the actions or operations that an object can perform. Methods operate on the data members ([attributes](#attributes) or properties) of the class and can modify the object's state or return information about it.\
- ***Methods*** are defined within the class definition and are called on specific instances (objects) of that class using the dot operator (`.`). They can accept parameters and return values, similar to regular functions.

<ins>**Example `code`:**
```c++

#include <iostream>
using namespace std;

class Car 
{
private:
    string brand;
    int year;

public:
    // Constructor (Method) to initialize object
    Car(string b, int y) {
        brand = b;
        year = y;
    }

    // Setter Method - modifies instance variable
    void setBrand(string b) {
        brand = b;
    }

    // Getter Method - retrieves instance variable
    string getBrand() {
        return brand;
    }

    // Normal instance method
    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() 
{
    Car car1("Toyota", 2020);  // Creating an object of Car
    car1.display();  // Calls the display() method

    car1.setBrand("Honda");  // Calls the setBrand() method
    cout << "Updated brand: " << car1.getBrand() << endl;  // Calls getBrand()

    return 0;
}
```
<ins>**Explanation:**
> - setBrand(string b) → A setter method that modifies the brand of the car.
> - getBrand() → A getter method that retrieves the brand.
> - display() → A normal instance method that prints details.
> - Car(string b, int y) → A constructor method used to initialize objects.
---
# 📌 Types of Methods and Its Purposes
| Method Type | Purpose |
|-------------|---------|
|Instance Methods| Operate on objects|
|[Static Methods](#Static-Methods)|Belong to the class, not objects|
|[Constructor](#constructor)|Initializes an object|
|[Destructor](#destructor)|Cleans up when object is destroyed|
|Getter and Setter|Encapsulate private variables|
|Const Methods|PRevent modification of object|
|Inline Methods|Improve performance by avoiding function calls|
|[Virtual Methods](#Virtual-functions)|Enable [polymorphism](#polymorphism) (overriding)|
|Pure Virtual Methods|Enforce implementation in derive classes|
|[Friend Functions](#friend-function)|Allow external access to private members|
---
# 🪨 Static Methods
<ins>**📖 Definition:**
- ***Static methods*** in C++ are useful when a function _performs an operation related to the class but does not depend on specific instances (objects of the class)._

<ins>**:key: Key Features of Static Methods:**

**1. Shared Among All Objects**
- Unlike instance variables, static methods are _not unique_ to each object.
- Instead, they belong to the class itself, and all objects share the same value.

**2. Stored in a Fixed Memory Location**
- Only _one copy_ exists, regardless of how many objects are created.

**3. Initialized Outside the Class**
- A static method _must be initialized outside_ the class definition.

**4. Accessible Using the Class Name**
- Can be accessed using `ClassName::data_member_name` without creating an object.

**5. Lifetime of the Entire Program**
- Exists from the start of the program and is destroyed only when the program ends.

<ins>**Example `code`:**
```c++
#include <iostream>
using namespace std;

class Car 
{
private:
    string brand;
    int year;
    static int totalCars;  // Static data member (shared among all objects)

public:
    // Constructor to initialize instance variables and update static member
    Car(string b, int y) {
        brand = b;
        year = y;
        totalCars++;  // Increment totalCars for each new car
    }

    // Static method to access the static variable
    static int getTotalCars() {
        return totalCars;
    }

    // Normal instance method
    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

// Initialize static data member outside the class
int Car::totalCars = 0;

int main() 
{
    Car car1("Toyota", 2020);
    Car car2("Honda", 2018);
    Car car3("Ford", 2022);

    car1.display();
    car2.display();
    car3.display();

    // Access static member using class name
    cout << "Total Cars: " << Car::getTotalCars() << endl;

    return 0;
}
```

<ins>**Explanation:**
> 1. **`static int totalCars;`**
>    - Declares `totalCars` as a static member.
>    - Shared among all objects.
> 2. **`int Car::totalCars = 0;`**
>    - Static data members must be initialized outside the class.
>    - `totalCars++` in the constructor
>    - Every time a `Car` object is created, `totalCars` increases.
> 4. **Accessing totalCars via `Car::getTotalCars()`**
>    - We call it without creating an object because it belongs to the class.
---

<ins>**References:**

https://www.geeksforgeeks.org/cpp-static-data-members/


 
