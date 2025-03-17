<ins>**📖 Definition:**

- ***Member variables*** are variables defined within a class. They can be [instance variables](#instance-variables) (specific to an object) or [class variables](#class-variables) (shared among all objects of the class).
---

## 1. Instance Variables
<ins>**📖 Definition:**

- ***Instance variables***, also known as member variables or non-static data members, are variables that are associated with a specific object (instance) of a class. Each object of the class has its own independent copy of the instance variables. 

**<ins>Example `code`:**

```c++

class Car 
{
private:
    string brand;  // Instance variable
    int year;      // Instance variable

public:
    // Constructor to initialize instance variables
    Car(string b, int y) 
    {
        brand = b;
        year = y;
    }

    // Function to display car details
    void display() {
        cout << "Brand: " << brand << ", Year: " << year << endl;
    }
};

int main() 
{
    Car car1("Toyota", 2020);  // Creating an object of Car
    Car car2("Honda", 2018);   // Another object of Car

    car1.display();  // Displays: Brand: Toyota, Year: 2020
    car2.display();  // Displays: Brand: Honda, Year: 2018

    return 0;
}
```
---

## 2. Class Variables
<ins>**📖 Definition:**
- A ***class variable***, also known as a _static member variable_, is a variable that is shared among all instances (objects) of a class. It contrasts with [instance variables](#instance-variables), where each object has its own separate copy. Class variables are declared using the `static` keyword within the class definition, but outside any member function or constructor.

<ins>**Example `code`:**

```C++
class Counter 
{
public:
    static int count; // Shared among all objects

    Counter() { count++; }
};

int Counter::count = 0;
```
---

## 📌 Difference between Instance and Class Variable
| Instance Variable | Class Variable |
| ------------- | ------------- |
| It is a variable whose value is instance-specific<br>and now shared among instances.   | It is a variable that defines a specific<br> attribute or property for a class.   |
| Cannot be shared between classes.<br> Instead, they only belong to one specific class. | Can be shared between class and its subclasses.   |
| It usually reserves memory for data<br> that the class needs.   | It usually maintains a single shared value<br> for all instances of class even if no instance<br> object of the class exists.   |
| It is generally created when an instance<br> of the class is created. | It is generally created when the program<br> begins to execute.   |
| It normally retains values as long as<br> the object exists. | It normally retains values until the program terminates. |
| It has many copies so every object <br>has its own personal copy of the instance variable.   | It has only one copy of the class variable<br>so it is shared among different objects of the class.   |
| It can be accessed directly by calling<br> variable names inside the class.   | It can be accessed by calling with the class name.   |
| These variables are declared without using the static keyword.    | These variables are declared using the keyword static.  |
| Changes that are made to these variables through one object will not reflect in another object.    | Changes that are made to these variables through one object will reflect in another object.   |
---

**References:**

- https://www.geeksforgeeks.org/difference-between-instance-variable-and-class-variable/
