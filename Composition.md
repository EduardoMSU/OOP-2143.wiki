# Composition in Object-Oriented Programming

## What Is Composition?

**Composition** is a design principle in object-oriented programming where one class is composed of one or more objects from other classes to achieve specific functionality. Instead of inheritance, composition models a "has-a" relationship between objects, where a class contains other objects as attributes.

---

## Key Characteristics of Composition

| **Characteristic**         | **Description**                                                                                       |
|-----------------------------|-------------------------------------------------------------------------------------------------------|
| **"Has-a" Relationship**     | Represents a relationship where one class "has" objects of another class.                          |
| **Encapsulation of Behavior** | Objects encapsulate their functionality, allowing modular and reusable code.                      |
| **Dynamic Association**       | Allows the flexibility to associate different objects at runtime.                                 |
| **Strong Coupling**           | If the contained object is essential for the containing class, it indicates a strong dependency.  |
| **Alternative to Inheritance** | Promotes the use of object composition over inheritance to avoid a rigid class hierarchy.         |

---

## Composition vs. Inheritance

| **Aspect**          | **Composition**                                    | **Inheritance**                                 |
|---------------------|----------------------------------------------------|-----------------------------------------------|
| **Relationship**    | "Has-a" relationship                               | "Is-a" relationship                           |
| **Coupling**        | Flexible coupling; easier to modify independently | Tightly coupled; changes affect subclasses    |
| **Code Reusability**| Reuses functionality by containing other objects   | Reuses functionality by inheriting from a base class |
| **Hierarchy**       | Does not require a class hierarchy                 | Requires a hierarchy                          |

---

## Example of Composition in C++

Below is an example demonstrating how composition works in C++.

### Example:
```cpp
#include <iostream>
#include <string>

// Class representing an Engine
class Engine {
public:
    void start() {
        std::cout << "Engine starts!" << std::endl;
    }

    void stop() {
        std::cout << "Engine stops!" << std::endl;
    }
};

// Class representing a Car that "has-a" Engine
class Car {
private:
    Engine engine;  // Composition: Car has an Engine

public:
    void drive() {
        engine.start();
        std::cout << "Car is driving!" << std::endl;
    }

    void park() {
        engine.stop();
        std::cout << "Car is parked!" << std::endl;
    }
};

int main() {
    Car myCar;

    // Use the Car's functionality, which uses the Engine internally
    myCar.drive();
    myCar.park();

    return 0;
}
