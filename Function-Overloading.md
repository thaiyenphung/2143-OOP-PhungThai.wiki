# Function Overloading (C++)

📖 <ins>**Definition:**

- **Function overloading** means we can use the **same function name** for **multiple functions** as long as the **parameter list is different**.
- Allows us to perform **similar actions** with **different types or different numbers of inputs**.
- Function overloading is a type of [compile-time polymorphism](insert link), meaning the **compiler** decides which version of the function to use based on the arguments passed.

## ❓ Why Use Function Overloading?
- Avoid naming multiple similar functions like `printInt()`, `printString()`, etc
- Write cleaner, more intuitive code

### <ins>**Example 1: Different Number of Parameters**
```c++
void greet() {
    cout << "Hello!" << endl;
}

void greet(string name) {
    cout << "Hello, " << name << "!" << endl;
}
```

<ins>**Output:**
```
greet();            // Output: Hello!
greet("Alice");     // Output: Hello, Alice!
```
---

### <ins>**Example 2: Different Types of Parameters**
```c++
void print(int number) {
    cout << "Integer: " << number << endl;
}

void print(double number) {
    cout << "Decimal: " << number << endl;
}

void print(string text) {
    cout << "Text: " << text << endl;
}
```

<ins>**Output**:
```
print(42);          // Output: Integer: 42
print(3.14);        // Output: Decimal: 3.14
print("Hi!");       // Output: Text: Hi!
```
---

### <ins>**Example 3: Different Parameter Order**
```c++
void display(string name, int age) {
    cout << name << " is " << age << " years old." << endl;
}

void display(int age, string name) {
    cout << "Age " << age << " belongs to " << name << "." << endl;
}
```

<ins>*Output:**
```
display("Alex", 20);   // Output: Alex is 20 years old.
display(20, "Alex");   // Output: Age 20 belongs to Alex.
```
---

> [!Warning]
> **Can't overload** functions just by changing the **return type**.
```C++
int getValue();       
double getValue();    // ❌ Error! Same name and parameters — return type doesn't matter
```
---

## 💡 When to Use Function Overloading
- The function does basically **the same job**, but with different kinds of inputs
- We want to make our code **easier to read** and **more flexible**
---

## <ins>**Reference:**
https://www.geeksforgeeks.org/function-overloading-c/

