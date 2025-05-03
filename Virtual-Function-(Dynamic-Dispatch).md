# What is a Virtual Function?
- A **virtual function** in C++ is a function that is **declared in a base class** and is meant to be **overridden** in derived classes.
- When we call a virtual function **through a base class pointer or reference**, the **actual function that runs is based on the object's real type**, not the pointer type.
- This behavior is called **dynamic dispatch** or **runtime polymorphism**
---

🔑 <ins>**Key Features of Virtual Function:**
- Declared using the `virtual` keyword in the **base class**
- Enables **runtime polymorphism**
- Lets **derived class override** base class behavior
- When called through a base class **pointer/reference**, the derived version is executed
- Can be overridden using `override` keyword (optional but recommended). If **not overridden**, the base class version is used
- Can be made pure virtual (`= 0`) to create an abstract class
---

# 🤖 Syntax:
```c++
class Base {
public:
    virtual void speak() {
        cout << "Base speaking" << endl;
    }
};

class Derived : public Base {
public:
    void speak() override {
        cout << "Derived speaking" << endl;
    }
};

int main() {
     Base* b = new Derived();
     b->speak();    // Output: "Derived speaking" ✅
}
```
- Even though `b` is a `Base*`, the `Derived` version of `speak()` is called because `speak()` is **virtual**

## ❌ Without `virtual`
- If `virtual` is not used, then the function is chosen at **compile time**, **based on the type of pointer**, this is **static dispatch**
```c++
class Base {
public:
    void speak() {
        cout << "Base speaking" << endl;
    }
};

class Derived : public Base {
public:
    void speak() {
        cout << "Derived speaking" << endl;
    }
};

int main() {
     Base* b = new Derived();
     b->speak();  // Output: "Base speaking" ❌ (Not polymorphic)
}
```
---

## 💡 Why Use Virtual Functions?
- To allow **derived classes** to customize or override base behavior
- To support **polymorphism**, especially when working with **collections of base class pointers** (`Shape*`, `Animals*`)
- To make the code **flexible and extensible** without changing base logic

> [!Tip]
> - Use the `override` keyword in the derived class, it makes the code clear and helps catch errors
> - If a base class has **at least one pure virtual function**, it becomes an [abstract class](insert link) (**cannot create objects from it**)
---

<ins>**References:**

https://intro2oop.sdds.ca/E-Polymorphism/virtual-functions