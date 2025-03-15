<ins>**Definition:**</ins>
> A ***class*** is a data type that [_encapsulates_](#encapsulation) data and the functions (methods) that manipulate them together. Classes have accessed levels _(private, protected, public)_ that control what can be accessed and modified outside the class. A class does not allocate memory but is just being defined, but an instance of a class (an object) does allocate memory. 
---
> ![classes syntax](https://media.geeksforgeeks.org/wp-content/cdn-uploads/Classes-and-Objects-in-C.png)
---
<ins>**Example `code`**</ins>:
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
## Access Specifiers