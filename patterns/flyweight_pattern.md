# Flyweight Design Pattern

## 1. Overview
The Flyweight Pattern is a structural design pattern that reduces memory consumption by sharing common object data between multiple objects.

## 2. Problem
Applications that create thousands of similar objects may consume large amounts of memory.

Many objects contain repeated information.

## 3. Solution
Separate object data into:

- Intrinsic State: Shared data that remains the same.
- Extrinsic State: Data that varies between objects.

Store and reuse shared objects instead of creating duplicates.

## 4. Components
- Flyweight: Defines the shared object interface.
- Concrete Flyweight: Stores intrinsic state.
- Flyweight Factory: Creates and manages shared objects.
- Client: Supplies extrinsic state when using the object.

## 5. Java Example

import java.util.HashMap;
import java.util.Map;

interface Shape {
    void draw(int x, int y);
}

class Circle implements Shape {

    private String color;

    Circle(String color) {
        this.color = color;
    }

    public void draw(int x, int y) {
        System.out.println(
            "Circle color: " + color +
            " at (" + x + ", " + y + ")"
        );
    }
}

class ShapeFactory {

    private static Map<String, Shape> shapes =
        new HashMap<>();

    public static Shape getCircle(String color) {

        if (!shapes.containsKey(color)) {
            shapes.put(color, new Circle(color));
        }

        return shapes.get(color);
    }
}

public class Main {
    public static void main(String[] args) {

        Shape red1 = ShapeFactory.getCircle("Red");
        Shape red2 = ShapeFactory.getCircle("Red");

        red1.draw(10, 20);
        red2.draw(30, 40);

        System.out.println(red1 == red2);
    }
}

## 6. Advantages
- Reduces memory usage.
- Encourages object sharing.
- Improves performance for large object collections.
- Avoids unnecessary object creation.

## 7. Disadvantages
- Increases implementation complexity.
- Requires separation of intrinsic and extrinsic state.
- Shared objects should be designed carefully.

## 8. Real-World Use Cases
- Text editors sharing character formatting.
- Game development.
- Large graphical applications.
- Object caching systems.

## 9. Key Takeaway
Flyweight saves memory by sharing common object data instead of storing duplicate copies.
