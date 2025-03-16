<ins>**Definition:**

- ***Methods overloading*** (also called ***function overloading***) is a feature of C++ [Polymorphism](insert link) that allows multiple functions in the same class to have the **same name** but **different parameter** (number or type of arguments).

<ins>**:key: Key Features of Method Overloading:**

- Functions must have the **same name**
- Functions must have **different parameters (different number or types of parameters).**
- Functions can **return different types**,but the return type alone **cannot** differentiate overloaded function.
- Overloaded functions are resolved at **compile time (Compile-time polymorphism)**.

<ins>**💭  Why Use Function Overloading?**

- **Increase Readability:** No need to remember multiple function names for similar operations.
- **Improves Code Maintainability:** A single function name handles multiple cases.
- **Encapsulates Related Operations:** Grouping similar operations under one name makes the code easier to understand.

<ins>**Example `code`:**

### 1. Method Overloading Based on Number of Parameters

```c++
class MathOperations 
{
public:
    // Function with one parameter
    int add(int a) {
        return a + 10;
    }

    // Function with two parameters
    int add(int a, int b) {
        return a + b;
    }

    // Function with three parameters
    int add(int a, int b, int c) {
        return a + b + c;
    }
};

int main() 
{
    MathOperations math;
    cout << "Addition (1 param): " << math.add(5) << endl;       // Calls add(int)
    cout << "Addition (2 params): " << math.add(5, 10) << endl;  // Calls add(int, int)
    cout << "Addition (3 params): " << math.add(1, 2, 3) << endl; // Calls add(int, int, int)

    return 0;
}
```
---

### 2. Method Overloading Based on Data Types

```c++
class PrintData
{
public:
    void print(int i) {
        cout << "Printing int: " << i << endl;
    }

    void print(double d) {
        cout << "Printing double: " << d << endl;
    }

    void print(string s) {
        cout << "Printing string: " << s << endl;
    }
};

int main() 
{
    PrintData printer;

    printer.print(10);        // Calls print(int)
    printer.print(5.7);       // Calls print(double)
    printer.print("Hello");   // Calls print(string)

    return 0;
}
```
> The function name **remains the same**, but **different data types** of parameter distinguish them. 
---

### 3. Methods Overloading with Different Parameter Order

```c++
class Demo 
{
public:
    void show(int a, double b) {
        cout << "Integer: " << a << ", Double: " << b << endl;
    }

    void show(double a, int b) {
        cout << "Double: " << a << ", Integer: " << b << endl;
    }
};

int main() 
{
    Demo d;

    d.show(5, 2.5);  // Calls show(int, double)
    d.show(3.5, 7);  // Calls show(double, int)

    return 0;
}
```

<ins>**Output:**

```
Integer: 5, Double: 2.5
Double: 3.5, Integer: 7
```
---

### 4. Method Overloading Using Default Arguments

```c++
class Message 
{
public:
    void greet(string name = "Guest") {
        cout << "Hello, " << name << "!" << endl;
    }
};

int main() 
{
    Message msg;
    msg.greet();         // Uses default argument: "Guest"
    msg.greet("Alice");  // Uses provided argument: "Alice"

    return 0;
}
```

<ins>**Output:**

```
Hello, Guest!
Hello, Alice!
```
---

### 5. Method Overloading and `const` Modifier

```c++
class Example 
{
public:
    void show() {
        cout << "Non-const function called" << endl;
    }

    void show() const {
        cout << "Const function called" << endl;
    }
};

int main() 
{
    Example obj;
    const Example obj2;

    obj.show();   // Calls non-const function
    obj2.show();  // Calls const function

    return 0;
}
```

<ins>**Output:**

```
Non-const function called
Const function called
```

> The compiler differentiates functions based on the `const` keyword.\
When called on a **const object**, the **const version** is invoked.
---

> [!NOTE]
> In C++, function overloading is primarily based on the function name and the types or number of its parameters. The return type alone does not distinguish overloaded functions. Therefore, changing only the return type of a function without changing its parameters does not create an overload and may lead to a compilation error due to ambiguity.

---

<ins>**References:**

https://www.geeksforgeeks.org/function-overloading-c/

