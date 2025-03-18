<ins>**📖 Definition:**
- ***Polymorphism*** allows objects of different classes to be treated as objects of a common base class. This enables a single function, method, or operator to behave differently based on the object that invokes it. It promotes **code reusability and flexibility**.
- A real-life example of polymorphism is a person who at the same time can have different characteristics. A woman, at the same time, is a mother, a wife, and an employee.

# ✅ Two primary types of polymorphism

## 1. **Compile-Time Polymorphism (Static Polymorphism)**
   - Achieved through [method overloading](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Method-Overloading)(same method name with different parameter lists) and [operator overloading](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Operator-Overloading). 
   - The decision about which method to call is made at compile time.

<ins>**Example `code`:**

### 🌱 Method Overloading

- Multiple functions with the **same name** but **different parameter lists**.

```c++
class Math 
{
public:
    // Function Overloading
    int add(int a, int b) {
        return a + b;
    }
    double add(double a, double b) {
        return a + b;
    }
};

int main() 
{
    Math obj;
    cout << "Sum (int): " << obj.add(5, 10) << endl;
    cout << "Sum (double): " << obj.add(5.5, 10.5) << endl;
    return 0;
}
```

<ins>**Output**:

```
Sum (int): 15
Sum (double): 16
```

### 🌱 Operator Overloading

- Allows operators to be redefined and used for user-defined types.

```c++
class Complex 
{
public:
    int real, imag;
    Complex(int r, int i) : real(r), imag(i) {}
    
    // Overload + operator
    Complex operator + (const Complex &obj) {
        return Complex(real + obj.real, imag + obj.imag);
    }
    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() 
{
    Complex c1(3, 2), c2(1, 7);
    Complex c3 = c1 + c2; // Operator Overloading
    c3.display();
    return 0;
}
```

<ins>**Output:**

```
4 + 9i
```
---

## 2. **Run-Time Polymorphism (Dynamic Polymorphism)**
  - Achieved through [method overriding](#method-overrding), where a **subclass** provides a specific implementation of a method already defined in its superclass. 
  - The decision about which method implementation to execute is made at run time, usually through a mechanism like [virtual functions](#virtual-function) or interfaces.

<img src="https://images.tpointtech.com/cpp/images/cpp-polymorphism.png" width="500" height="300">

---

<ins>**Example `code`**:

### 🌱 Method Overriding (`virtual` Functions)

- When a function in the base class is redefined in the derived class with the same signature.

```c++
class Base 
{
public:
    virtual void show() {  // Virtual function
        cout << "Base class show function" << endl;
    }
};

class Derived : public Base 
{
public:
    void show() override {  // Function Overriding
        cout << "Derived class show function" << endl;
    }
};

int main() 
{
    Base* basePtr;
    Derived d;
    basePtr = &d;
    basePtr->show(); // Calls Derived class function (dynamic binding)
    return 0;
}
```

<ins>**Output:**

```
Derived class show function
```
---

## 💡 When to Use Polymorphism:
- **Compile-time polymorphism (overloading & operator overloading)**
  - When you want **multiple functions with the same name** but different parameters.
  - When you need to **customize operators** for user-defined types (e.g., + for Complex).

- **Run-time polymorphism (method overriding & virtual functions)**
  - When you need **dynamic method selection** (e.g., different animals making different sounds).
  - When working with **abstract classes & interfaces** to enforce function implementation.

---

<ins>**References:**

https://www.tpointtech.com/cpp-polymorphism
