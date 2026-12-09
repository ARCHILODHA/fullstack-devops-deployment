# Prototype Design Pattern

## 1. Overview
The Prototype Pattern is a creational design pattern that creates new objects by copying existing objects.

Instead of creating an object from scratch, it clones an existing instance.

## 2. Problem
Creating complex objects repeatedly can be expensive.

Sometimes an application needs multiple objects with similar initial configurations.

## 3. Solution
Create a prototype object and use its cloning mechanism to generate new objects.

## 4. Components
- Prototype: Defines the cloning operation.
- Concrete Prototype: Implements the cloning operation.
- Client: Requests a copy of an existing object.

## 5. Java Example

class Employee implements Cloneable {

    String name;
    String department;

    Employee(String name, String department) {
        this.name = name;
        this.department = department;
    }

    @Override
    public Employee clone() {
        try {
            return (Employee) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }

    void display() {
        System.out.println(name + " - " + department);
    }
}

public class Main {
    public static void main(String[] args) {

        Employee original =
            new Employee("Archi", "Development");

        Employee copy = original.clone();

        copy.name = "Rahul";

        original.display();
        copy.display();
    }
}

## 6. Advantages
- Reduces expensive object creation.
- Makes object duplication easier.
- Reduces dependency on concrete classes.
- Useful when objects have complex initialization.

## 7. Disadvantages
- Deep cloning can be difficult.
- Object references require careful handling.
- Clone implementation can become complex.

## 8. Real-World Use Cases
- Document templates.
- Game object creation.
- Configuration objects.
- Duplicate form structures.

## 9. Key Takeaway
Prototype creates new objects by copying existing objects rather than constructing them from scratch.

Note: The example demonstrates shallow cloning.
