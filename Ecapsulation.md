<ins>**📖 Definition:**

- ***Encapsulation*** is one of the core principles of object-oriented programming. It refers to the bundling of data (attributes) and [methods](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Methods) (functions) that operate on that data into a single unit, or [class](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Classes-and-Objects), while restricting direct access to some of the object’s components. This is typically achieved by using [access specifiers](https://github.com/thaiyenphung/2143-OOP-PhungThai/wiki/Access-Specifiers) like `private`, `protected`, and `public`.

<ins>**🔑 Key Features of Encapsulation:**

- **Data Hiding:**
   - Encapsulation allows you to hide the internal state of an object from the outside world. By declaring member variables as private (or protected), you prevent external code from directly modifying them.
- **Controlled Access:**
   - Through public member functions (getters, setters, or other methods), you provide controlled access to the data. This ensures that any change in the state of an object is done in a controlled and validated manner.
- **Modularity and Maintenance:**
   - Encapsulation makes your code more modular and easier to maintain. Since the internal implementation is hidden, you can change it without affecting other parts of your code that use the class.

<ins>**Example `code`:**
- Below is an example where we create a simple Account class that encapsulates its balance. The balance is kept private and can only be modified or accessed through public member functions:

```C++
#include <iostream>
using namespace std;

class Account 
{
private:
    double balance; // Encapsulated data: not directly accessible outside the class

public:
    // Constructor to initialize the account balance
    Account(double initialBalance) {
        if(initialBalance >= 0)
            balance = initialBalance;
        else
            balance = 0;
    }

    // Getter method to access the private balance
    double getBalance() const {
        return balance;
    }

    // Public method to deposit money
    void deposit(double amount) {
        if(amount > 0) {
            balance += amount;
        }
    }

    // Public method to withdraw money
    void withdraw(double amount) {
        if(amount > 0 && amount <= balance) {
            balance -= amount;
        }
    }
};

int main() 
{
    Account myAccount(1000);  // Create an account with an initial balance
    cout << "Initial Balance: " << myAccount.getBalance() << endl;
    
    myAccount.deposit(500);
    cout << "After Deposit: " << myAccount.getBalance() << endl;
    
    myAccount.withdraw(300);
    cout << "After Withdrawal: " << myAccount.getBalance() << endl;
    
    return 0;
}
```
---

**References:**

https://www.programiz.com/cpp-programming/encapsulation
