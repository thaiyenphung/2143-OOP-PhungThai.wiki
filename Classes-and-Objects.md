<ins>**📖 Definition:**</ins>
## Classes
- A ***class*** is a user-defined data type that acts as a blueprint for creating objects. A class [encapsulates](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Ecapsulation) data members (variables) and [member functions (methods)](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Methods) that define the behavior of the object.\
Classes have [accessed levels (private, protected, public)](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Access-Specifiers) that control what can be accessed and modified outside the class. A class does not allocate memory but is just being defined, but an instance of a class (an object) does allocate memory. 

## Objects
- An ***object*** is an **instance** of a class. It represents a real-world entity with unique values for its attributes and can perform actions through methods.

## 🤖 Syntax of Class in C++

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