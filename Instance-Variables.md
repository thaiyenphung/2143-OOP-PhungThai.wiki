<ins>**Definition:**
> ***Instance variables***, also known as member variables or non-static data members, are variables that are associated with a specific object (instance) of a class. Each object of the class has its own independent copy of the instance variables. 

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