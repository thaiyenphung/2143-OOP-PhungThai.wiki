> A ***class variable***, also known as a _static member variable_, is a variable that is shared among all instances (objects) of a class. It contrasts with [instance variables](#instance-variables), where each object has its own separate copy. Class variables are declared using the `static` keyword within the class definition, but outside any member function or constructor.

> **Example:**

```C++
class Counter 
{
public:
    static int count; // Shared among all objects

    Counter() { count++; }
};

int Counter::count = 0;
```
