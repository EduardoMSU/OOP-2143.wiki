# Collections and Iterators in Object-Oriented Programming

## What Are Collections?

**Collections** are containers or data structures used to store and manage groups of related objects. They provide a way to organize, access, and manipulate multiple elements efficiently. Common types of collections include lists, sets, queues, and maps.

---

## Key Characteristics of Collections

| **Characteristic**        | **Description**                                                                                   |
|----------------------------|---------------------------------------------------------------------------------------------------|
| **Stores Multiple Elements** | Collections hold groups of related objects or primitive data types.                             |
| **Provides Methods**        | Collections offer methods to add, remove, search, and sort elements.                             |
| **Dynamic Sizing**          | Most collections can dynamically grow or shrink as elements are added or removed.                |
| **Supports Iteration**      | Collections often implement iterators, allowing easy traversal of their elements.                |

---

## What Are Iterators?

**Iterators** are objects or constructs that allow sequential access to elements in a collection without exposing its underlying structure. They provide a standard way to traverse collections.

---

## Key Characteristics of Iterators

| **Characteristic**        | **Description**                                                                                   |
|----------------------------|---------------------------------------------------------------------------------------------------|
| **Sequential Access**       | Allows moving through elements of a collection one at a time.                                    |
| **State Tracking**          | Keeps track of the current position in the collection.                                           |
| **Encapsulation**           | Hides the underlying implementation details of the collection during traversal.                  |
| **Support for Modifications** | In many cases, iterators allow modifying elements during iteration.                             |

---

## Example of Collections and Iterators in C++

Below is an example demonstrating the use of a `std::vector` collection and its iterator.

### Example:
```cpp
#include <iostream>
#include <vector>

int main() {
    // Define a collection (vector of integers)
    std::vector<int> numbers = {10, 20, 30, 40, 50};

    // Display elements using a for-loop
    std::cout << "Using for-loop:" << std::endl;
    for (int i = 0; i < numbers.size(); i++) {
        std::cout << numbers[i] << " ";
    }
    std::cout << std::endl;

    // Display elements using an iterator
    std::cout << "Using iterator:" << std::endl;
    std::vector<int>::iterator it;
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        std::cout << *it << " ";  // Dereference iterator to access value
    }
    std::cout << std::endl;

    // Modify elements using an iterator
    std::cout << "Modifying elements:" << std::endl;
    for (it = numbers.begin(); it != numbers.end(); ++it) {
        *it *= 2;  // Double the value
    }

    // Display modified elements
    for (const int& num : numbers) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    return 0;
}
