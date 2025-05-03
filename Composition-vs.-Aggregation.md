# Composition
📖 <ins>**Definition:**
- **Composition** is a **"has-a"** relationship when one class **completely owns** another class. If the owner is destroyed, the contained object is also destroyed. This simple **strong ownership**.
- **Composition** helps avoid the rigid structure and tight coupling that comes with [inheritance](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Inheritance).

<ins>**Example:**
- A `Car` **"has an"** `Engine`. If `Car` is **destroyed**, the `Engine` is also destroyed
```c++
class Engine {
public:
    void start() { cout << "Engine started."; }
};

class Car {
private:
    Engine engine; // Strong ownership: Car contains Engine directly

public:
    void startCar() { engine.start(); }
};
```
---

# Aggregation

📖 <ins>**Definition:**
- **Aggregation** is also a "has-a" relationship but it's **weaker**. The container **uses** the object, but **does not own it**. The contained object exists **independently** of the container. 

<ins>**Example:**
- A `Library` contains many `Books`, but the books can exist independently of the library as they might belong to another library, get transferred, or be stored in storage. 
- If the `Library` is destroyed, `Book` objects still exist elsewhere.
```c++
class Book {
public:
    string title;
    Book(string t) : title(t) {}
};

class Library {
private:
    Book* books[10];  // Aggregation: array of pointers (not owned)
    int count = 0;

public:
    void addBook(Book* book) {
        if (count < 10)
        books[count++] = book;
    }

    void showBooks() {
        for (int i = 0; i < count; ++i)
            cout << books[i]->title << endl;
    }
};
```
---

## ✅ Use Composition When:
- One object **cannot exist without** the other
- The parent **owns** the part, meaning it **creates** and **destroyed** it
- Their lifecycles are **tightly coupled**

<ins>**Example:**

In a game, a `Player` has components like `Health` and `Weapon`. There **aren't base or derived** classes, they are **parts of the `Player`** that **represent behaviors and attributes**.
  - A `Player` **has a** `Health` object to manage health points
  - A `Player` **has a** `Weapon` object to attack

This is **composition** because these parts are **fully owned** by the `Player`. If `Player` is destroyed, so are its `Health` and `Weapon`, as they don't make sense on their own.
### 
**Composition** offers a **modular and flexible system.** For example, if a player needs to change their weapon from gun to knife, we can just replace the `Weapon` object without needing to modify the class hierarchy.

## ✅ Use Aggregation When:
- One object **uses or refers to** another, but does **not own it**
- The part can **exist independently** of the parent
- Lifecycles are **loosely coupled**

<ins>**Example:**

In a hospital:
- A `Doctor` has multiple `Patients`
- A `Patient` may see multiple doctors (a family doctor and a specialist)
- If a `Doctor` retires or leaves the hospital, the `Patient` still exists and continues to see other doctors.

A `Doctor` has a relationship with Patients but does not own them.
Patients exist independently, they are not deleted or destroyed when the doctor is

---

## 📌 Difference from Inheritance
### Inheritance ("is-a")
- **Inheritance** creates a hierarchical relationship between classes, when a subclass extends from a base class, meaning the subclass is a **specific type** of the base class
- **Example:** A `Cow` **"is-a"** `Animal`, it inherits behaviors like `makeSound()` from the `Animal` class

### Composition/ Aggregation ("has-a")
- **Composition and Aggregation** create an ownership relationship where one class contains or is associated with another class
  - **Composition** implies strong ownership: if the container is destroyed, so is the contained object
  - **Aggregation** implies weaker coupling: the contained object can exist independently of the container
---

<ins>**References:**

https://medium.com/@ssgs123/composition-vs-inheritance-which-approach-is-better-in-oop-449322ec0ec9
