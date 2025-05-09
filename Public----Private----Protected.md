# Visibility Modifiers

|Modifier| Description | Benefit | Drawback|
|--------|-------------|---------|---------|
|`public`| Members are accessible from everywhere in the program| **Increases flexibility**: external code can directly use class memebers| **Reduces encapsulation**: data can be modified unexpectedly, leading to unintended behavior|
|`private`| Members are only accessible within the same class| **Ensure data security and integrity**: only controlled modifications are allowed| **Reduces flexibility**: cannot be accessed by<br> derived classes|
|`protected`| Members are accessible within the same class and derived class| **Balances security and flexibility**: allows controlled inheritance| Can still lead to unintended modifications in <br>derived classes, **potentially breaking encapsulation**|

---

<ins>**References:**

[H02](https://github.com/thaiyenphung/2143-OOP-PhungThai/blob/main/Assignments/H02/Encapsulation.md?plain=1)