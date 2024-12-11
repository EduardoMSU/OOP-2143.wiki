# Generics and Templates in Object-Oriented Programming (OOP)

## What Are Generics and Templates?

**Generics** and **templates** are programming constructs that allow code to work with any data type. They enable writing functions, classes, and data structures that can operate with any type of data, providing flexibility and reducing the need for code duplication.

- **Templates** are used in C++ to achieve generics, allowing classes and functions to operate with any data type without being explicitly defined for each type.

---

## Key Characteristics of Generics and Templates

| **Characteristic**           | **Description**                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------|
| **Type Flexibility**          | Templates allow the same function or class to work with any data type.                                |
| **Code Reusability**         | Reduces code duplication by enabling the use of generic types across different data types.           |
| **Compile-Time Type Checking** | Type safety is ensured at compile time, avoiding runtime errors related to type mismatches.         |
| **Parametric Polymorphism**   | Templates achieve parametric polymorphism by abstracting the type, allowing code to be reused for different types. |

---

## Template Function Declaration

A **template function** is defined with the `template` keyword, followed by the type placeholder in angle brackets. This placeholder can then be used in the function body as if it were a specific type.

### Syntax:
```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}
