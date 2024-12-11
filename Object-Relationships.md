# Object Relationships in OOP

In object-oriented programming (OOP), objects often need to communicate or be related to each other to create more complex systems. These relationships describe how objects interact, collaborate, and depend on one another. The primary types of object relationships are **Association**, **Aggregation**, and **Composition**.

---

## Key Types of Object Relationships

| **Relationship Type**           | **Description**                                                                                             |
|----------------------------------|-------------------------------------------------------------------------------------------------------------|
| **Association**                  | A general relationship between two objects where one object uses or interacts with another. This can be either unidirectional or bidirectional. |
| **Aggregation**                  | A type of association where one object (the whole) contains other objects (the parts), but the parts can exist independently of the whole. |
| **Composition**                  | A stronger form of aggregation where one object (the whole) contains other objects (the parts), and the parts cannot exist without the whole. |

---

## 1. Association

### Definition:
Association is a broad term that refers to a relationship between two or more objects where one object uses or interacts with another. There is no strict ownership or lifecycle relationship between the objects.

### Characteristics:
- It can represent "uses-a" or "has-a" relationships.
- No ownership or lifecycle dependency between associated objects.
- The objects can exist independently of each other.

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
