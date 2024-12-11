# Object Relationships in OOP: Association, Aggregation, and Composition

## Introduction

In object-oriented programming (OOP), objects often interact with one another to build more complex systems. These interactions are represented through different types of relationships. **Association**, **Aggregation**, and **Composition** are three key types of relationships between objects, each with varying degrees of dependency and ownership.

---

## Key Relationships

| **Relationship Type**            | **Description**                                                                                           |
|----------------------------------|-----------------------------------------------------------------------------------------------------------|
| **Association**                  | A general relationship between two objects where one object uses or interacts with another. It can be either one-to-one, one-to-many, or many-to-many. |
| **Aggregation**                  | A type of association where one object (the whole) can contain other objects (parts), but the parts can exist independently of the whole. |
| **Composition**                  | A stronger form of aggregation where one object (the whole) owns or contains other objects (parts), and the parts cannot exist independently of the whole. |

---

## Association

### Definition:
Association represents a general relationship where objects are linked together but don't necessarily have a strict ownership or lifecycle relationship.

### Example in C++

```cpp
#include <iostream>
#include <vector>
using namespace std;

class Employee {
public:
    string name;
    Employee(string n) : name(n) {}
};

class Department {
public:
    string departmentName;
    vector<Employee*> employees; // Employees are associated with a department

    Department(string name) : departmentName(name) {}

    void addEmployee(Employee* emp) {
        employees.push_back(emp);
    }
};

int main() {
    Employee e1("John");
    Employee e2("Alice");

    Department d("HR");
    d.addEmployee(&e1);
    d.addEmployee(&e2);

    cout << d.departmentName << " Department Employees:" << endl;
    for (auto emp : d.employees) {
        cout << emp->name << endl;
    }

    return 0;
}
