# File I/O in Object-Oriented Programming (OOP)

## What Is File I/O?

**File Input/Output (File I/O)** refers to reading from and writing to files on the disk. It allows programs to store data persistently and retrieve it when necessary. In object-oriented programming (OOP), file I/O operations can be performed using streams, often encapsulated in classes to manage the file operations.

---

## Key Concepts in File I/O

| **Concept**                     | **Description**                                                                                       |
|----------------------------------|-------------------------------------------------------------------------------------------------------|
| **File Streams**                 | Objects used to perform file operations, such as reading from and writing to files.                  |
| **Input/Output Streams**         | `ifstream` (input) and `ofstream` (output) are used for reading and writing text or binary data.      |
| **File Modes**                   | Specify how a file will be opened (`ios::in`, `ios::out`, `ios::app`, `ios::binary`, etc.).           |
| **Error Handling**               | Ensures that proper checks are made to handle file errors (e.g., file not found, read/write failure).  |
| **Closing Files**                | Files should be closed explicitly or automatically to release resources and flush data.               |

---

## File I/O Streams in C++

In C++, file I/O is typically handled by the following standard library classes:

| **Class**             | **Purpose**                                                                                           |
|-----------------------|-------------------------------------------------------------------------------------------------------|
| `ifstream`            | Used to read data from files (input).                                                                 |
| `ofstream`            | Used to write data to files (output).                                                                  |
| `fstream`             | Used for both reading and writing to files (input/output).                                            |

---

## Common File Operations

| **Operation**              | **Description**                                                                                       |
|----------------------------|-------------------------------------------------------------------------------------------------------|
| **Opening a File**          | Files are opened using the `open()` method or by passing the file name to the stream constructor.     |
| **Reading from a File**     | Data can be read using methods like `getline()`, `>>`, or `read()` (for binary files).                |
| **Writing to a File**       | Data can be written using `<<` or `write()` (for binary files).                                       |
| **Closing a File**          | Always close the file using `close()` after performing the desired operations.                       |

---

## Example of File I/O in C++ (Object-Oriented)

Below is an example demonstrating how to perform file I/O operations in an object-oriented manner. The class `Person` will write and read data to/from a file.

### Example:
```cpp
#include <iostream>
#include <fstream>
#include <string>

class Person {
private:
    std::string name;
    int age;

public:
    // Constructor to initialize Person object
    Person(const std::string& personName, int personAge) : name(personName), age(personAge) {}

    // Method to write Person data to a file
    void writeToFile(const std::string& filename) {
        std::ofstream outFile(filename, std::ios::app);  // Open file in append mode
        if (outFile.is_open()) {
            outFile << "Name: " << name << "\nAge: " << age << "\n\n";
            outFile.close();
        } else {
            std::cout << "Error opening file for writing.\n";
        }
    }

    // Method to read Person data from a file
    static void readFromFile(const std::string& filename) {
        std::ifstream inFile(filename);
        std::string line;
        if (inFile.is_open()) {
            while (std::getline(inFile, line)) {
                std::cout << line << std::endl;
            }
            inFile.close();
        } else {
            std::cout << "Error opening file for reading.\n";
        }
    }
};

int main() {
    // Create a Person object and write data to a file
    Person person1("Alice", 30);
    person1.writeToFile("person_data.txt");

    // Create another Person object and write data to the same file
    Person person2("Bob", 25);
    person2.writeToFile("person_data.txt");

    // Read and display the contents of the file
    std::cout << "Reading from file:\n";
    Person::readFromFile("person_data.txt");

    return 0;
}
