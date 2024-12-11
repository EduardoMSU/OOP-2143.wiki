# Testing in Object-Oriented Programming (OOP)

Testing is a crucial aspect of software development that helps ensure the correctness, reliability, and maintainability of the code. In object-oriented programming (OOP), there are specific techniques like **Unit Testing** and **Test-Driven Development (TDD)** that play a significant role in validating OOP designs and implementations.

---

## 1. Unit Testing

### Definition:
**Unit Testing** is a method of testing individual units (or components) of a program, typically at the function or method level. In the context of OOP, unit tests are typically written for individual methods or classes to ensure that each part of the software works as intended.

### Key Features of Unit Testing:
- **Isolated Tests**: Each unit test focuses on a single method or function to validate its behavior in isolation.
- **Automated Tests**: Unit tests are typically automated, which means they can be run repeatedly and quickly as part of the development workflow.
- **Regression Testing**: Unit tests help ensure that previously working code doesn't break when new features are added or bugs are fixed.

### Example of Unit Testing in C++ (using Google Test Framework)

```cpp
#include <gtest/gtest.h>

class Calculator {
public:
    int add(int a, int b) {
        return a + b;
    }

    int subtract(int a, int b) {
        return a - b;
    }
};

// Unit test for the Calculator class
TEST(CalculatorTest, AddTest) {
    Calculator calc;
    EXPECT_EQ(calc.add(5, 10), 15);  // Test for addition
}

TEST(CalculatorTest, SubtractTest) {
    Calculator calc;
    EXPECT_EQ(calc.subtract(10, 5), 5);  // Test for subtraction
}

// Main function to run tests
int main(int argc, char **argv) {
    ::testing::InitGoogleTest(&argc, argv);
    return RUN_ALL_TESTS();
}
