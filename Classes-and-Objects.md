<ins>**📖 Definition:**</ins>
- A ***class*** is a user-defined data type that acts as a blueprint for creating objects. A class [_encapsulates_](#encapsulation) data members (variables) and [member functions (methods)](#methods) that define the behavior of the object.\
Classes have [_accessed levels (private, protected, public)_](#access-specifiers) that control what can be accessed and modified outside the class. A class does not allocate memory but is just being defined, but an instance of a class (an object) does allocate memory. 

- An ***object*** is an _instance_ of a class. It represents a real-world entity with unique values for its attributes and can perform actions through methods.

<ins>**🤖 Syntax of Class in C++:**

![classes syntax](https://media.geeksforgeeks.org/wp-content/cdn-uploads/Classes-and-Objects-in-C.png)
---
<ins>**Example `code`**:
```C++
// Define a class named Car
class Car 
{
public:
    string brand;  // Public attribute: brand of the car
    string model;  // Public attribute: model of the car
    
    // Member function to display car information
    void displayInfo() 
    {
        cout << "Car: " << brand << " " << model << endl;
    }
};

int main() 
{
    Car myCar;  // Create an object of the Car class
    myCar.brand = "Toyota";  // Assign value to brand
    myCar.model = "Corolla";  // Assign value to model
    myCar.displayInfo();  // Call the displayInfo method
    return 0;
}
```