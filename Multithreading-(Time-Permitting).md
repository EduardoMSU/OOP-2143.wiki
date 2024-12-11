# Multithreading in Object-Oriented Programming (OOP)

## What is Multithreading?

**Multithreading** is the ability of a CPU to execute multiple threads concurrently, which can be part of the same process. In object-oriented programming, multithreading allows different parts of an application to run simultaneously, improving performance by making better use of available CPU resources, especially in CPU-bound or I/O-bound operations.

---

## Key Characteristics of Multithreading in OOP

| **Characteristic**                  | **Description**                                                                                           |
|-------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **Concurrency**                     | Multiple threads execute in overlapping time periods, improving the efficiency of resource usage.          |
| **Thread Safety**                   | Mechanisms need to be in place to ensure that shared data is accessed in a thread-safe manner to avoid conflicts. |
| **Synchronization**                 | Techniques like mutexes and semaphores are used to control the access of multiple threads to shared resources. |
| **Thread Creation and Management**  | Threads are created and managed by the system, and they can be independently executed or controlled. |
| **Parallelism**                     | A subset of multithreading where multiple threads run on different processors (hardware parallelism).     |

---

## How Multithreading Works in OOP

Multithreading in OOP is generally implemented by creating `Thread` objects that execute methods in parallel. Objects can contain methods that spawn new threads to execute specific tasks simultaneously, allowing the program to perform multiple operations concurrently.

---

## Syntax for Multithreading in C++

### Example of Multithreading in C++ using the `<thread>` Library

```cpp
#include <iostream>
#include <thread>
using namespace std;

// Function to be executed by threads
void printMessage(const string &message) {
    cout << message << endl;
}

int main() {
    // Create two threads that will run concurrently
    thread t1(printMessage, "Hello from thread 1!");
    thread t2(printMessage, "Hello from thread 2!");

    // Wait for both threads to finish
    t1.join();
    t2.join();

    return 0;
}
