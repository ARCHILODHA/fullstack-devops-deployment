# Mediator Design Pattern

## 1. Overview
The Mediator Pattern is a behavioral design pattern that defines a central object through which multiple objects communicate.

It reduces direct dependencies between interacting objects.

## 2. Problem
When multiple objects communicate directly with one another, the system becomes tightly coupled.

Changes in one object may affect several other objects.

## 3. Solution
Introduce a Mediator object that manages communication between participating objects.

Objects communicate through the Mediator instead of directly communicating with each other.

## 4. Components
- Mediator: Defines the communication interface.
- Concrete Mediator: Coordinates communication.
- Colleague: Participating objects.
- Client: Creates and connects the objects.

## 5. Java Example

import java.util.ArrayList;
import java.util.List;

interface ChatMediator {
    void sendMessage(String message, User sender);
}

class ChatRoom implements ChatMediator {

    private List<User> users = new ArrayList<>();

    void addUser(User user) {
        users.add(user);
    }

    public void sendMessage(String message, User sender) {

        for (User user : users) {

            if (user != sender) {
                user.receive(message);
            }
        }
    }
}

class User {

    private String name;
    private ChatMediator mediator;

    User(String name, ChatMediator mediator) {
        this.name = name;
        this.mediator = mediator;
    }

    void send(String message) {
        System.out.println(name + " sends: " + message);
        mediator.sendMessage(message, this);
    }

    void receive(String message) {
        System.out.println(name + " received: " + message);
    }
}

public class Main {
    public static void main(String[] args) {

        ChatRoom chatRoom = new ChatRoom();

        User user1 = new User("Archi", chatRoom);
        User user2 = new User("Rahul", chatRoom);
        User user3 = new User("Aman", chatRoom);

        chatRoom.addUser(user1);
        chatRoom.addUser(user2);
        chatRoom.addUser(user3);

        user1.send("Hello everyone!");
    }
}

## 6. Advantages
- Reduces direct object dependencies.
- Centralizes communication logic.
- Improves maintainability.
- Makes object interactions easier to manage.

## 7. Disadvantages
- Mediator can become too complex.
- Centralized communication may create a bottleneck.
- Introduces an additional component.

## 8. Real-World Use Cases
- Chat applications.
- Air traffic control systems.
- GUI dialog boxes.
- Event coordination systems.

## 9. Key Takeaway
Mediator centralizes communication between objects and reduces tight coupling.
