<ins>**📖 Definition:**

- ***Operator overloading*** allows custom behaviors for operators (`+, -, *, /, ==`, etc.) when used with **user-defined data types** (such as classes and structs). This enhances **code readability and usability**, making objects behave similarly to built-in types.
- ***Operator overloading*** is a form of a [compile-time polymorphism](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Polymorphism), which means the function to be called is determined at **compile-time**.

<ins>💭 **Why Use Operator Overloading?**

- Operator overloading makes user-defined types **easier to use and understand**. Instead of calling functions explicitly, overloaded operators allow **natural syntax** for operations involving objects.

<ins>**Example Without Operator Overloading:**

```c++
Complex c1(2, 3), c2(1, 4);
Complex c3 = c1.add(c2);  // Using a function for addition
```

<ins>**Example With Operator Overloading:**

```c++
Complex c1(2, 3), c2(1, 4);
Complex c3 = c1 + c2;  // Using overloaded '+' operator
```

> The overloaded `+` operator makes the code **cleaner and more intuitive**.
---

# 📌 Types of Operator Overloading
## 1. Unary Operators (operate on a single operand)
|Operator|Name|
|------|----|
| `+` |Unary Plus|
|`-`  |Unary Minus|
|`++` |Increment|
|`--` |Decrement|
|`!`  |Logical NOT|
---

## 2. Binary Operators (operate on two operands)
|Operator|Name|
|------|----|
|`+`, `-`, `*`, `/`, `%` |Arithmetic Operators|
|`==`, `!=`, `<`, `>` |Comparison Operators|
| `&&`, `\|\|` |Logical Operators|
| `=` |Assignment Operator|
| `<<`, `>>` |Stream Insertion/ Extraction Operators|
---

## 3. Special Operators
|Operator|Name|
|------|----|
|`[]`| Subcript Opeator|
|`()`| Function Call Operator|
|`->`| Pointer Member Access|
|`new` and `delete`| Memory allocation/ Deallocation|

# 🤖 Syntax:
- To overload an operator in C++, define a function with the keyword `operator` followed by the operator symbol

```c++
class ClassName 
{
public:
    ReturnType operatorSymbol(Parameters) {
        // Operator logic
    }
};
```
> [!NOTE]
> Operators can be overloaded using **member functions** or [friend](insert link) functions.

<ins>**Example `code`:**

1. **Overloading the `+` Operator Using a Member Function**

```c++
class Complex 
{
private:
    int real, imag;

public:
    Complex(int r = 0, int i = 0) {
        real = r;
        imag = i;
    }

    // Overloading + operator using a member function
    Complex operator+(const Complex& obj) {
        return Complex(real + obj.real, imag + obj.imag);
    }

    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

int main() 
{
    Complex c1(3, 2), c2(1, 7);
    Complex c3 = c1 + c2;  // Calls overloaded + operator
    c3.display();  // Output: 4 + 9i
    return 0;
}
```

> This allows **addtion of objects** just like built-in types.
---

2. **Overloading the `+` Operator Using a `friend` Function**

```c++
class Complex 
{
private:
    int real, imag;

public:
    Complex(int r = 0, int i = 0) {
        real = r;
        imag = i;
    }

    // Declare friend function
    friend Complex operator+(const Complex& c1, const Complex& c2);

    void display() {
        cout << real << " + " << imag << "i" << endl;
    }
};

// Definition of friend function
Complex operator+(const Complex& c1, const Complex& c2) {
    return Complex(c1.real + c2.real, c1.imag + c2.imag);
}

int main() 
{
    Complex c1(5, 3), c2(2, 4);
    Complex c3 = c1 + c2;  // Calls overloaded + operator
    c3.display();  // Output: 7 + 7i
    return 0;
}
```

> This allows `+` to work even when the **left operand is NOT an object**.
---

# ❗Operators That Cannot Be Overloaded
> [!Caution]
> Some operators cannot be overloaded in C++ because they are fundamental to the language.

|Operator|Name|Reason|
|------|----|-------|
|`::`| Scope Resolution| Determine the class scope, cannot be change|
|`.*`| Pointer to Member| Works at a language level, not customizable|
|`sizeof`| Type Indentification| Used for memory calculation, cannot be changed|
|`?:| Ternary Operator| Control flow operator, not overloaded|
---

> [!Tip]
> ## <ins>**Best Practices for Operator Overloading:**
> - **Maintain operator semantics:** The overloaded operator should behave similarly to its built-in counterpart.
> - **Use friend functions when needed:** For binary operators where the left operand is not an object of the class.
> - **Return by reference where applicable:** Avoid unnecessary copying.
> - **Ensure proper memory management:** Handle dynamic memory properly in overloaded assignment and comparison operators.
---

<ins>**References:**

https://www.geeksforgeeks.org/operator-overloading-cpp/


