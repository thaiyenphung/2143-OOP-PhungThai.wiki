<ins>**📖 Definition:**

- A **destructor** is a special function in C++ that is automatically called when an object **goes out of scope** or is explicitly **deleted**. It is used for **clean up operations** such as **deallocating memory, closing files, or releasing resources.**

<ins>**:key: Key Features of a Destructor:**

- Same name as the class but prefixed with `~`
- No parameters and no return type
- Automatically called when an object is destroyed
- Only one destructor per class (cannot be overloaded)
- Used to free resources like dynamically allocated memory (new/ delete)

<ins>**Example `code`:**

```c++
class Example 
{
public:
    Example() { cout << "Constructor called!" << endl; }
    ~Example() { cout << "Destructor called!" << endl; }
};

int main() 
{
    Example obj; // Constructor is called
    return 0; // Destructor is called when obj goes out of scope
}
```
---

## 1. Simple Destructor Example

```c++
#include <iostream>
using namespace std;

class Car 
{
public:
    string brand;

    // Constructor
    Car(string b) {
        brand = b;
        cout << "Car object created: " << brand << endl;
    }

    // Destructor
    ~Car() {
        cout << "Car object destroyed: " << brand << endl;
    }
};

int main() 
{
    Car car1("Toyota");  // Constructor is called

    {  // New scope
        Car car2("Honda");  // Constructor is called
    }  // Destructor for car2 is called when scope ends

    cout << "End of main function" << endl;

    return 0;  // Destructor for car1 is called when main() ends
}
```

<ins>**Output:**
```
Car object created: Toyota
Car object created: Honda
Car object destroyed: Honda
End of main function
Car object destroyed: Toyota
```

<ins>**Explanation:**

> - The destructor is automatically called when an object goes out of scope.
> - car2 is destroyed as soon as the {} block ends.
> - car1 is destroyed when main() ends.
---

## 2. Destructor with Dynamic Memory Allocation
- When using **new to allocate memory**, a destructor ensures **proper deallocation** to prevent **memory leaks.**

<ins>**Example `code`:**

```c++
class Student 
{
private:
    string* name;

public:
    // Constructor
    Student(string n) {
        name = new string(n);  // Allocating memory dynamically
        cout << "Student created: " << *name << endl;
    }

    // Destructor
    ~Student() {
        cout << "Student deleted: " << *name << endl;
        delete name;  // Free allocated memory
    }
};

int main() 
{
    Student s1("Alice");
    Student s2("Bob");

    return 0;  // Destructor is called automatically for s1 and s2
}
```
---

## 3. Destructor in a class with an Array

- When working with dynamically allocated array, always use `delete[]`.

<ins>**Example `code`:**

```c++
class Array 
{
private:
    int* arr;
    int size;

public:
    // Constructor allocates memory
    Array(int s) {
        size = s;
        arr = new int[size];  // Allocating memory dynamically
        cout << "Array of size " << size << " created." << endl;
    }

    // Destructor frees memory
    ~Array() {
        delete[] arr;  // Free the allocated array
        cout << "Array of size " << size << " destroyed." << endl;
    }
};

int main() 
{
    Array a1(5);
    Array a2(10);

    return 0;  // Destructor automatically called for both objects
}
```
---

<ins>**Reference:**

https://learn.microsoft.com/en-us/cpp/cpp/destructors-cpp?view=msvc-170

https://www.geeksforgeeks.org/destructors-c/
