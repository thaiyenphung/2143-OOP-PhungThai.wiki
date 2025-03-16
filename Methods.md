<ins>**Definition:**
> In OOP, ***methods***, also known as ***member functions***, are functions associated with a class and its [objects](#objects). They define the actions or operations that an object can perform. Methods operate on the data members ([attributes](#attributes) or properties) of the class and can modify the object's state or return information about it.\
***Methods*** are defined within the class definition and are called on specific instances (objects) of that class using the dot operator (`.`). They can accept parameters and return values, similar to regular functions.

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
## Types of Methods and Its Purposes
