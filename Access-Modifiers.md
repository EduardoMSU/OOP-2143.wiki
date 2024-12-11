# Access Modifiers in Object-Oriented Programming

## What Are Access Modifiers?

Access modifiers define the scope or visibility of class members (attributes and methods) in object-oriented programming. They control how and where the members of a class can be accessed, ensuring data encapsulation and security.

---

## Key Characteristics of Access Modifiers

| **Modifier**    | **Visibility**                                                                                     | **Usage**                                                                                      |
|------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| **`public`**     | Members are accessible from **anywhere** in the program.                                           | Used for class interfaces and functionality intended to be widely available.                  |
| **`protected`**  | Members are accessible within the class, its **derived classes**, and friends.                     | Used to allow controlled access in inheritance hierarchies.                                   |
| **`private`**    | Members are accessible only within the **same class** and its friends.                             | Used to encapsulate data and prevent direct external modification.                           |

---

## Example of Access Modifiers in C++

Below is an example demonstrating the use of `public`, `protected`, and `private` access modifiers.

### Example:
```cpp
#include <iostream>

class Base {
private:
    int privateData = 10; // Accessible only within this class

protected:
    int protectedData = 20; // Accessible in this class and derived classes

public:
    int publicData = 30; // Accessible from anywhere

    void displayBaseData() {
        std::cout << "Private Data: " << privateData << "\n";
        std::cout << "Protected Data: " << protectedData << "\n";
        std::cout << "Public Data: " << publicData << "\n";
    }
};

class Derived : public Base {
public:
    void displayDerivedData() {
        // privateData is NOT accessible here
        // std::cout << privateData; // This would result in an error

        std::cout << "Protected Data (Inherited): " << protectedData << "\n"; // Accessible
        std::cout << "Public Data (Inherited): " << publicData << "\n";       // Accessible
    }
};

int main() {
    Base base;
    base.displayBaseData();

    // base.privateData = 40; // Error: privateData is not accessible outside Base
    // base.protectedData = 50; // Error: protectedData is not accessible outside Base or Derived
    base.publicData = 60; // Allowed: publicData is accessible

    Derived derived;
    derived.displayDerivedData();

    return 0;
}
