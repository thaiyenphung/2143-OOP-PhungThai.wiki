<ins>**📖 Definition:**
- ***Polymorphism*** means "many forms" and refers to the ability of different classes to respond to the same method call in a way appropriate to their type. 

- There are two primary types of polymorphism:

## 1. **Compile-Time Polymorphism (Static Polymorphism):**
   - Achieved through method overloading (same method name with different parameter lists) and [operator overloading](#operator-overloading). The decision about which method to call its made at compile time.

## 2. **Run-Time Polymorphism (Dynamic Polymorphism):**
  - Achieved through [method overriding](#method-overrding), where a [subclass](#subclass) provides a specific implementation of a method already defined in its superclass. The decision about which method implementation to execute is made at run time, usually through a mechanism like [virtual functions](#virtual-function) or interfaces.

<img src="https://images.tpointtech.com/cpp/images/cpp-polymorphism.png" width="500" height="300">

---

<ins>**❓ When to Use Polymorphism:**
- **Compile-time polymorphism (overloading & operator overloading)**
  - When you want **multiple functions with the same name** but different parameters.
  - When you need to **customize operators** for user-defined types (e.g., + for Complex).

- **Run-time polymorphism (method overriding & virtual functions)**
  - When you need **dynamic method selection** (e.g., different animals making different sounds).
  - When working with **abstract classes & interfaces** to enforce function implementation.

---

<ins>**References:**

https://www.tpointtech.com/cpp-polymorphism
