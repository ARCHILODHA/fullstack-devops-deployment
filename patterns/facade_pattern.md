# Facade Design Pattern

## 1. Overview
The Facade Pattern is a structural design pattern that provides a simplified interface to a complex subsystem.

It hides the internal complexity of multiple classes and exposes a single entry point for clients.

## 2. Problem
When an application contains multiple interconnected classes, clients must understand and interact with each class separately.

This increases coupling and makes the code difficult to maintain.

## 3. Solution
Create a Facade class that coordinates interactions between different subsystem classes.

The client communicates only with the Facade instead of directly accessing every subsystem.

## 4. Components
- Facade: Provides a simple interface.
- Subsystem Classes: Perform the actual operations.
- Client: Interacts with the Facade.

## 5. Java Example

class CPU {
    void start() {
        System.out.println("CPU started");
    }
}

class Memory {
    void load() {
        System.out.println("Memory loaded");
    }
}

class HardDrive {
    void read() {
        System.out.println("Hard drive reading data");
    }
}

class ComputerFacade {
    private CPU cpu = new CPU();
    private Memory memory = new Memory();
    private HardDrive hardDrive = new HardDrive();

    void startComputer() {
        cpu.start();
        memory.load();
        hardDrive.read();
        System.out.println("Computer started successfully");
    }
}

public class Main {
    public static void main(String[] args) {
        ComputerFacade computer = new ComputerFacade();
        computer.startComputer();
    }
}

## 6. Advantages
- Simplifies complex systems.
- Reduces coupling between clients and subsystems.
- Improves code readability.
- Makes subsystems easier to maintain.

## 7. Disadvantages
- Facade can become a large class.
- May hide important subsystem functionality.
- Additional abstraction is introduced.

## 8. Real-World Use Cases
- Payment processing systems.
- Banking applications.
- Library management systems.
- Spring Boot service layers.

## 9. Key Takeaway
Facade provides a simple interface to a complex system without changing the internal implementation of its components.
