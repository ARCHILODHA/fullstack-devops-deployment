# Composite Design Pattern

## 1. Overview
The Composite Pattern is a structural design pattern that allows individual objects and groups of objects to be treated uniformly.

It represents objects in a tree-like structure.

## 2. Problem
Applications often need to manage individual objects and collections of objects using the same interface.

Handling them separately increases complexity.

## 3. Solution
Create a common component interface for both individual objects and groups.

A composite object stores and manages multiple child components.

## 4. Components
- Component: Common interface.
- Leaf: Represents an individual object.
- Composite: Contains multiple child components.
- Client: Interacts with components uniformly.

## 5. Java Example

import java.util.ArrayList;
import java.util.List;

interface Employee {
    void showDetails();
}

class Developer implements Employee {

    private String name;

    Developer(String name) {
        this.name = name;
    }

    public void showDetails() {
        System.out.println("Developer: " + name);
    }
}

class Manager implements Employee {

    private String name;
    private List<Employee> employees = new ArrayList<>();

    Manager(String name) {
        this.name = name;
    }

    void addEmployee(Employee employee) {
        employees.add(employee);
    }

    public void showDetails() {
        System.out.println("Manager: " + name);

        for (Employee employee : employees) {
            employee.showDetails();
        }
    }
}

public class Main {
    public static void main(String[] args) {

        Manager manager = new Manager("Rahul");

        manager.addEmployee(new Developer("Archi"));
        manager.addEmployee(new Developer("Aman"));

        manager.showDetails();
    }
}

## 6. Advantages
- Simplifies tree structures.
- Treats individual and grouped objects uniformly.
- Makes recursive structures easier to manage.
- Supports flexible hierarchies.

## 7. Disadvantages
- Can make the design overly general.
- Managing restrictions on child components can be difficult.
- May introduce unnecessary complexity.

## 8. Real-World Use Cases
- File and folder systems.
- Organization hierarchies.
- UI component trees.
- Menu structures.

## 9. Key Takeaway
Composite allows individual objects and collections to be handled through the same interface.
