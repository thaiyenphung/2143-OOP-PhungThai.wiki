📖 <ins>**Definition:**
- An **abstract class** is a class **cannot be instantiated** on its own.
- It acts as a **blueprint** for other classes. We use it to define a **common interface** for **derived classes**.
- Abstract class supports [polymorphism](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Polymorphism) and **flexibility**
> [!Note]
> A class becomes abstract when it contains at least **one pure virtual function**

🔑 <ins>**Key Features of an Abstract Class:**
- Contains **at least one pure virtual function** (declared using `= 0`)
- **Cannot be instantiated**
- Used to define a common interface
- Support **polymorphism**
- Can include regular **methods** and **data members**
- Can have **constructors** and **destructors**
---

## 📌 What is a Pure Virtual Function?
- A **pure virtual function** is a virtual function that has **no implementation in the base class**
- **It must be <ins>overridden</ins> in derived class.**
- **Declared using `= 0` at the end of the function.**

<ins>**Example:**
```c++
class Shape {
public:
    virtual void draw() = 0;  // Pure virtual function
};
```
- Since `Shape` has a pure virtual function, it is now an **abstract class**, and we **cannot do this:**
```c++
int main() {
     Shape s; ❌ Error: Cannot instantiate abstract class
}
```

## Derived Class Must Implement the Pure Virtual Method
```c++
class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing a circle" << endl;
    }
};

int main() {
     Shape* s = new Circle();
     s->draw();  // Output: Drawing a circle
}
```
- Even though `s` is a `Shape`, it correctly calls `Circle`'s version. This is [polymorphism](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Polymorphism) in action.
---

## ❓ When to Use Abstract Classes
- When we want to **force derived classes to implement specific behavior**
- When we want to provide a **common interface** for a group of related classes without needing to define all the behavior in the base class
---

<ins>**References:**

https://www.geeksforgeeks.org/pure-virtual-functions-and-abstract-classes/