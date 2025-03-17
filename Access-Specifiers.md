<ins>**📖 Definition:**

- ***Access Specifiers*** in C++ define the **visibility and accessibility** of class members (variables and functions). They determine **who can access** certain members of a class and are essential for **data encapsulation** and security in OOP.
- In real-world terms, ***access specifiers*** act like security levels in an organization. Some information is **public** (available to everyone), some is **protected** (accessible only to specific teams), and some is **private** (only accessible by key individuals).

Acess Specifer| Access in Same Class| Access in Derived Class| Access from Outside Class|
|----|----|----|----|
|`public`|Yes|Yes|Yes|
|`protected`|Yes|Yes|No|
|`private`|Yes|No|No|


<ins> 🔑 **Key Features of Access Specifiers:**

- **Access Specifiers** control **who can access members**.
- `public` – Open access, `private` – Restricted access, `protected` – Inherited access.
- [Encapsulation](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Ecapsulation) is achieved by using `private` members with getter/setter functions.
- **Inheritance modes affect access levels in derived classes.**
---

## 1. `public` Access Specifier

- Members declared as `public` are **accessible everywhere**.
- These members can be accessed **inside** the class, **outside** the class, and in **derived classes**.

<ins>**Example `code`:**

```c++
class Circle 
{
public:
    double radius;

    double compute_area() {
        return 3.14 * radius * radius;
    }
};

int main() 
{
    Circle obj;
    obj.radius = 5.5;  // ✅ Allowed
    cout << "Radius is: " << obj.radius << "\n";
    cout << "Area is: " << obj.compute_area();
    return 0;
}
```

<ins>**Output:**

```
Radius is: 5.5
Area is: 94.985
```
---

## 2. `private` Access Specifier

- Members declared as `private` can **only be accessed within the same class**
- They **cannot be accessed** directly **from outside** the class or by **derived class**.

<ins>**Example `code`:**

```c++
class Circle 
{
private:
    double radius;

public:
    void setRadius(double r) {  // Public method to set private member
        radius = r;
    }
    double compute_area() {
        return 3.14 * radius * radius;
    }
};

int main() 
{
    Circle obj;
    // obj.radius = 1.5;  // ❌ Error: Cannot access private member
    obj.setRadius(1.5);  // ✅ Allowed via public method
    cout << "Area is: " << obj.compute_area();
    return 0;
}
```

<ins>**Output:**

```
Area is: 7.065
```
---

## 3. `protected` Access Specifier

- Similar to `private`, but **accessible in derived classes**.
- Cannot be accessed **outside** the class unless it's a derived class.

<ins>**Example `code`**:

```c++
class Parent 
{
protected:
    int id_protected;
};

class Child : public Parent 
{
public:
    void setId(int id) {
        id_protected = id;  // ✅ Allowed in derived class
    }
    void displayId() {
        cout << "id_protected is: " << id_protected << endl;
    }
};

int main() 
{
    Child obj1;
    obj1.setId(81);
    obj1.displayId();  // ✅ Allowed
    // obj1.id_protected = 100;  // ❌ Error: Cannot access protected member directly
    return 0;
}
```

<ins>**Output:**

```
id_protected is: 81
```

## 👉 Default Access Specifier

> [!Note]
> If you **do not specify** an access specifier, **default access is applied**:
> - **In a `class`**: default is `private`
> - **Iin a `struct`**: default is `public`

## 👉 Access Specifiers in Inheritance

- When inheriting a class, the **base class access specifier** determines how members are inherited.

### ♦️ Inheritance Access Table

|Base Class Member| Inherited as `public`| Inhertied as `protected`| Inherited as `private`|
|----|-----|-----|-----|
|`public`<br>members| Remain<br> `public`| Become<br> `protected`| Become<br> `private`|
|`protected`<br> memebers| Remain<br> `protected`| Remain<br> `protected`| Remain<br> `private`|
|`private`<br> members| Not inherited| Not inherited| Not inherited|

<ins>**Example:**

```c++
class Base {
public:
    int a;
protected:
    int b;
private:
    int c;
};

class Derived1 : public Base 
{
    // `a` remains public
    // `b` remains protected
    // `c` is NOT inherited
};

class Derived2 : protected Base 
{
    // `a` becomes protected
    // `b` remains protected
    // `c` is NOT inherited
};

class Derived3 : private Base 
{
    // `a` becomes private
    // `b` becomes private
    // `c` is NOT inherited
};
```
> [!Note] 
> - `public` inheritance keeps `public` members **public**.
> - `protected` inheritance **hides public members** (makes them `protected`)
> - `private` inheritance **hides everything** (make them `private`)
---

<ins>**Reference:**

https://www.geeksforgeeks.org/access-modifiers-in-c/