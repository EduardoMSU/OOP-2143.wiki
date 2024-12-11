# Virtual in Object-Oriented Programming (OOP)

In object-oriented programming (OOP), the keyword **virtual** is used to define methods or functions that can be overridden by derived (child) classes. The concept of **virtual functions** allows for **runtime polymorphism**, enabling the program to decide which method to call based on the actual type of the object at runtime, rather than the type of the reference or pointer used to access the object.

---

## Virtual Methods and Functions

### Definition:
A **virtual method** is a method that is declared in the base class with the `virtual` keyword, and it can be overridden in derived classes. When a method is overridden in a derived class, the derived class method will be called, even if the base class reference or pointer is used.

### Key Features of Virtual Functions:
- **Polymorphism**: Virtual functions enable runtime polymorphism, allowing methods to behave differently depending on the object type.
- **Override**: A derived class can provide its own implementation of a virtual method.
- **Dynamic Dispatch**: The correct method is determined at runtime, based on the actual object type, not the reference or pointer type.

---

## Example of Virtual Functions in C++

### Base and Derived Classes with Virtual Function

```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    // Virtual function to make sound
    virtual void sound() {
        cout << "Some generic animal sound!" << endl;
    }
};

class Dog : public Animal {
public:
    // Override the virtual function in the derived class
    void sound() override {
        cout << "Bark!" << endl;
    }
};

class Cat : public Animal {
public:
    // Override the virtual function in the derived class
    void sound() override {
        cout << "Meow!" << endl;
    }
};

int main() {
    Animal* animal1 = new Dog();   // Pointer to base class
    Animal* animal2 = new Cat();   // Pointer to base class

    animal1->sound();  // Output: Bark!
    animal2->sound();  // Output: Meow!

    delete animal1;
    delete animal2;

    return 0;
}
