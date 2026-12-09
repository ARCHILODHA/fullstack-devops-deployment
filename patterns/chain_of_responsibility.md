# Chain of Responsibility Design Pattern

## 1. Overview
The Chain of Responsibility Pattern is a behavioral design pattern that passes a request through a sequence of handlers.

Each handler decides whether to process the request or pass it to the next handler.

## 2. Problem
When multiple objects can handle a request, directly connecting the sender to a specific receiver creates tight coupling.

## 3. Solution
Create a chain of handler objects.

Each handler contains a reference to the next handler in the chain.

## 4. Components
- Handler: Defines the handling interface.
- Concrete Handler: Processes or forwards requests.
- Client: Sends the request into the chain.

## 5. Java Example

abstract class SupportHandler {

    protected SupportHandler next;

    public void setNext(SupportHandler next) {
        this.next = next;
    }

    abstract void handleRequest(int level);
}

class BasicSupport extends SupportHandler {

    void handleRequest(int level) {

        if (level == 1) {
            System.out.println("Basic support handled request");
        } else if (next != null) {
            next.handleRequest(level);
        }
    }
}

class AdvancedSupport extends SupportHandler {

    void handleRequest(int level) {

        if (level == 2) {
            System.out.println("Advanced support handled request");
        } else if (next != null) {
            next.handleRequest(level);
        }
    }
}

class ExpertSupport extends SupportHandler {

    void handleRequest(int level) {

        if (level == 3) {
            System.out.println("Expert support handled request");
        } else {
            System.out.println("Request cannot be handled");
        }
    }
}

public class Main {
    public static void main(String[] args) {

        SupportHandler basic = new BasicSupport();
        SupportHandler advanced = new AdvancedSupport();
        SupportHandler expert = new ExpertSupport();

        basic.setNext(advanced);
        advanced.setNext(expert);

        basic.handleRequest(3);
    }
}

## 6. Advantages
- Reduces coupling between sender and receiver.
- Makes handler order flexible.
- Supports adding new handlers easily.
- Separates request processing logic.

## 7. Disadvantages
- A request may not be handled.
- Debugging long chains can be difficult.
- Requests may pass through many handlers.

## 8. Real-World Use Cases
- Logging frameworks.
- Authentication middleware.
- HTTP request processing.
- Customer support systems.

## 9. Key Takeaway
Chain of Responsibility allows multiple handlers to process a request without directly coupling the sender to a specific handler.
