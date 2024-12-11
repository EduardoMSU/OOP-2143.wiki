# Attributes/Properties in Object-Oriented Programming

## What Are Attributes (Properties)?

Attributes (also called properties) are variables that define the characteristics or state of an object in object-oriented programming. Each object has its own set of attribute values, which help distinguish it from other objects of the same class.

---

## Key Characteristics of Attributes/Properties

| **Characteristic**          | **Description**                                                                                   |
|------------------------------|---------------------------------------------------------------------------------------------------|
| **Encapsulate Data**         | Attributes store the data or state of an object.                                                 |
| **Belong to a Class**         | They are defined within a class and represent its attributes.                                    |
| **Have Access Control**      | Access to attributes is controlled using access modifiers (`public`, `protected`, `private`).    |
| **Initialized via Constructor** | Attributes are often initialized through a class constructor or directly within the class definition. |
| **Interacted Through Methods** | Attributes are typically accessed or modified using getter and setter methods to ensure encapsulation. |

---

## Example of Attributes/Properties in C++

Below is an example showing how attributes are defined and accessed in C++ using encapsulation principles.

### Example:
```cpp
#include <iostream>
#include <string>

class Person {
private:
    std::string name;  // Private attribute
    int age;           // Private attribute

public:
    // Constructor to initialize attributes
    Person(const std::string& personName, int personAge) : name(personName), age(personAge) {}

    // Getter for name
    std::string getName() const {
        return name;
    }

    // Setter for name
    void setName(const std::string& newName) {
        name = newName;
    }

    // Getter for age
    int getAge() const {
        return age;
    }

    // Setter for age
    void setAge(int newAge) {
        if (newAge >= 0) {  // Validating the input
            age = newAge;
        } else {
            std::cout << "Invalid age!" << std::endl;
        }
    }
};

int main() {
    // Create a Person object
    Person person("Alice", 30);

    // Access and modify attributes using getters and setters
    std::cout << "Name: " << person.getName() << std::endl;
    std::cout << "Age: " << person.getAge() << std::endl;

    person.setName("Bob");
    person.setAge(25);

    std::cout << "Updated Name: " << person.getName() << std::endl;
    std::cout << "Updated Age: " << person.getAge() << std::endl;

    return 0;
}
