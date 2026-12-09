# Bridge Design Pattern

## 1. Overview
The Bridge Pattern is a structural design pattern that separates abstraction from implementation so that both can vary independently.

## 2. Problem
When abstraction and implementation are tightly connected, adding new variations can create many subclasses.

This leads to class explosion and difficult maintenance.

## 3. Solution
Separate the abstraction and implementation into two independent class hierarchies.

Connect them using composition.

## 4. Components
- Abstraction: Defines the high-level interface.
- Refined Abstraction: Extends the abstraction.
- Implementor: Defines the implementation interface.
- Concrete Implementor: Provides actual implementation.

## 5. Java Example

interface Device {
    void turnOn();
    void turnOff();
}

class TV implements Device {

    public void turnOn() {
        System.out.println("TV is ON");
    }

    public void turnOff() {
        System.out.println("TV is OFF");
    }
}

class Radio implements Device {

    public void turnOn() {
        System.out.println("Radio is ON");
    }

    public void turnOff() {
        System.out.println("Radio is OFF");
    }
}

class RemoteControl {

    protected Device device;

    RemoteControl(Device device) {
        this.device = device;
    }

    void turnOn() {
        device.turnOn();
    }

    void turnOff() {
        device.turnOff();
    }
}

public class Main {
    public static void main(String[] args) {

        RemoteControl remote =
            new RemoteControl(new TV());

        remote.turnOn();

        RemoteControl radioRemote =
            new RemoteControl(new Radio());

        radioRemote.turnOn();
    }
}

## 6. Advantages
- Separates abstraction and implementation.
- Supports independent extension.
- Reduces class explosion.
- Improves flexibility.

## 7. Disadvantages
- Introduces additional classes.
- Can increase initial design complexity.
- May be unnecessary for simple systems.

## 8. Real-World Use Cases
- Cross-platform applications.
- Device control systems.
- Multiple database providers.
- UI frameworks.

## 9. Key Takeaway
Bridge separates what a system does from how it performs that operation.
