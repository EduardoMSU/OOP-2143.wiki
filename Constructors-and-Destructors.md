# Constructors and Destructors in Object-Oriented Programming

## What Are Constructors?

A **constructor** is a special method in a class that initializes an object when it is created. Its primary purpose is to allocate resources or set default values for the attributes of the object.

---

## Key Characteristics of Constructors

| **Characteristic**             | **Description**                                                                                   |
|---------------------------------|---------------------------------------------------------------------------------------------------|
| **Special Function**            | Called automatically when an object is instantiated.                                              |
| **Name Matches Class**          | Its name must be the same as the class name.                                                      |
| **No Return Type**              | Constructors do not have a return type (not even `void`).                                         |
| **Overloading**                 | Multiple constructors can be defined with different parameter lists (constructor overloading).    |

---

## What Are Destructors?

A **destructor** is a special method in a class that is called automatically when an object is destroyed. Its primary purpose is to deallocate resources and perform cleanup tasks.

---

## Key Characteristics of Destructors

| **Characteristic**             | **Description**                                                                                   |
|---------------------------------|---------------------------------------------------------------------------------------------------|
| **Special Function**            | Called automatically when an object goes out of scope or is explicitly deleted.                   |
| **Name Matches Class with Tilde (`~`)** | Its name is the class name prefixed with `~`.                                               |
| **No Parameters**               | Destructors cannot be overloaded; they take no arguments.                                         |
| **No Return Type**              | Destructors also do not have a return type.                                                      |

---

## Example of Constructors and Destructors in C++

Below is an example demonstrating the use of constructors and destructors.

### Example:
```cpp
#include <iostream>
#include <string>

class Person {
private:
    std::string name;
    int age;

public:
    // Constructor
    Person(const std::string& personName, int personAge) : name(personName), age(personAge) {
        std::cout << "Constructor called: " << name << " is created." << std::endl;
    }

    // Destructor
    ~Person() {
        std::cout << "Destructor called: " << name << " is destroyed." << std::endl;
    }

    // Method to display person details
    void displayDetails() const {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }
};

int main() {
    // Create an object of the Person class
    Person person1("Alice", 30);
    person1.displayDetails();

    // Scope to demonstrate destructor call
    {
        Person person2("Bob", 25);
        person2.displayDetails();
    } // person2 goes out of scope here, destructor is called

    return 0;
}
