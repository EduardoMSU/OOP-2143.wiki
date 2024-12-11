# SOLID Principles in Object-Oriented Programming (OOP)

The **SOLID** principles are a set of five design principles that help create more maintainable, flexible, and scalable software. These principles aim to improve the design of object-oriented systems by making the code easier to understand, extend, and modify.

SOLID is an acronym for the following principles:

1. **S** - **Single Responsibility Principle (SRP)**
2. **O** - **Open/Closed Principle (OCP)**
3. **L** - **Liskov Substitution Principle (LSP)**
4. **I** - **Interface Segregation Principle (ISP)**
5. **D** - **Dependency Inversion Principle (DIP)**

---

## 1. Single Responsibility Principle (SRP)

### Definition:
A class should have only one reason to change, meaning it should only have one job or responsibility.

### Example:
If a class is responsible for both logging and processing data, any change related to logging should affect the logging class, not the data processing class.

```cpp
#include <iostream>
#include <string>
using namespace std;

class Logger {
public:
    void log(string message) {
        cout << "Log: " << message << endl;
    }
};

class DataProcessor {
private:
    Logger logger;
public:
    void processData() {
        // Data processing logic
        logger.log("Data processed");
    }
};
