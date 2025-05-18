# `friend` Functions in C++

<ins>**📖 Definition:**

- A ***friend function*** is a **non-member function** that is **granted access** to the **private** and **protected members** of a class. It is declared using the `friend` keyword inside a class.

🔑 <ins>**Key Features:**

- **Declared inside** the class using the `friend` keyword.
- Defined outside the class like a normal function.
- Not bound to an instance of the class (**does not use `this` pointer**)
- Can access **private** and **protected members** of the class.
- Often used for **operator overloading** or when **multiple classes** need access to private members.

## 🤖 Syntax: 

```c++
class ClassName 
{
    friend ReturnType functionName(Parameters); // Friend function declaration
};
```

<ins>**Example `code`:**

```c++
class Box {
private:
    double width;  // Private member variable
    
public:
    Box(double w) { width = w; }  // Constructor to initialize width
    
    // Declare a friend function
    friend void printWidth(Box b);
};

// Friend function definition
void printWidth(Box b) {
    cout << "Width of box: " << b.width << endl;  // Access private member
}

int main() {
    Box myBox(10.5); // Create an object of Box
    printWidth(myBox); // Call the friend function
    return 0;
}
```

<ins>**Output:**

```
Width of box: 10.5
```

> This example demonstrates how ***friend function*** can access the **private** data `width` of a class `Box`. It allows external functions to operate on private members without making them public.
---

# `friend` Classes
- A `friend class` is a class whose member functions have access to the private and protected members of another class.

<ins>**Example `code`:**

```c++
class SecretClass 
{
    friend class TrustedClass;  // Declare TrustedClass as a friend
private:
    int secretData;
public:
    SecretClass() : secretData(42) {}
};

class TrustedClass 
{
public:
    void revealSecret(SecretClass obj) {
        cout << "Secret Data: " << obj.secretData << endl;
    }
};

int main() 
{
    SecretClass s;
    TrustedClass t;
    t.revealSecret(s); // Accessing private data of SecretClass
    return 0;
}
```

<ins>**Output:**

```
Secret Data: 42
```

> This demonstrates that `TrustedClass` has access to private members of `SecretClass` due to the `friend` declaration.
---

# 🧑‍🤝‍🧑 Friendship Rules

- **Friendship is not mutual:**
   - If `classA` declares `classB` as a friend, `classB` does not automatically become a friend of `classA`.
- **Friendship is not inherited**: 
   - If `classA` is a friend of `classB`, any subclass of `classB` does not automatically inherit the friendship.
- **Friendship is not transitive:**
   - If `classA` is a friend of `classB`, and `classB` is a friend of `classC`, `classA` does not automatically become a friend of `classC`.
---

<ins>**Reference:**

https://www.geeksforgeeks.org/friend-class-function-cpp/
