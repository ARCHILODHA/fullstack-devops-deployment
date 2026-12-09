# Singleton Design Pattern

## 1. Overview
The Singleton Pattern is a creational design pattern that ensures a class has only one instance and provides a global access point to that instance.

## 2. Problem
Sometimes an application needs exactly one shared object.

Creating multiple instances may cause unnecessary resource consumption or inconsistent application behavior.

## 3. Solution
Make the constructor private and provide a static method that returns the single instance.

## 4. Components
- Private Constructor: Prevents external object creation.
- Static Instance: Stores the single object.
- Static Method: Provides access to the instance.

## 5. Java Example

class DatabaseConnection {

    private static DatabaseConnection instance;

    private DatabaseConnection() {
        System.out.println("Database connection created");
    }

    public static DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }

        return instance;
    }

    void connect() {
        System.out.println("Connected to database");
    }
}

public class Main {
    public static void main(String[] args) {

        DatabaseConnection db1 =
            DatabaseConnection.getInstance();

        DatabaseConnection db2 =
            DatabaseConnection.getInstance();

        db1.connect();

        System.out.println(db1 == db2);
    }
}

## 6. Advantages
- Ensures a single instance.
- Provides global access.
- Saves resources when sharing expensive objects.
- Useful for centralized services.

## 7. Disadvantages
- Can introduce global state.
- Can make unit testing difficult.
- Requires thread-safety considerations.
- May create tight coupling.

## 8. Real-World Use Cases
- Configuration managers.
- Logging services.
- Application-wide caches.
- Shared service objects.

## 9. Key Takeaway
Singleton ensures that only one instance of a class exists and provides controlled access to it.

Note: The basic lazy implementation shown above is not thread-safe.
