# State Design Pattern

## 1. Overview
The State Pattern is a behavioral design pattern that allows an object to change its behavior when its internal state changes.

The object appears to change its class behavior based on its current state.

## 2. Problem
When an object has multiple states, large conditional statements may be required to handle each state.

This makes code difficult to maintain.

## 3. Solution
Represent each state as a separate class.

The main object delegates behavior to its current state object.

## 4. Components
- State: Defines state-specific behavior.
- Concrete State: Implements behavior for a particular state.
- Context: Maintains the current state.

## 5. Java Example

interface OrderState {
    void processOrder(Order order);
}

class PendingState implements OrderState {

    public void processOrder(Order order) {
        System.out.println("Order is being processed");
        order.setState(new ShippedState());
    }
}

class ShippedState implements OrderState {

    public void processOrder(Order order) {
        System.out.println("Order has been shipped");
        order.setState(new DeliveredState());
    }
}

class DeliveredState implements OrderState {

    public void processOrder(Order order) {
        System.out.println("Order has been delivered");
    }
}

class Order {

    private OrderState state;

    Order() {
        state = new PendingState();
    }

    void setState(OrderState state) {
        this.state = state;
    }

    void process() {
        state.processOrder(this);
    }
}

public class Main {
    public static void main(String[] args) {

        Order order = new Order();

        order.process();
        order.process();
        order.process();
    }
}

## 6. Advantages
- Removes complex conditional statements.
- Organizes state-specific behavior.
- Makes adding new states easier.
- Improves maintainability.

## 7. Disadvantages
- Introduces multiple classes.
- Can increase code complexity.
- State transitions require careful management.

## 8. Real-World Use Cases
- Order management systems.
- Traffic light systems.
- Media players.
- ATM machines.
- Workflow management.

## 9. Key Takeaway
State Pattern changes an object's behavior according to its current internal state.
