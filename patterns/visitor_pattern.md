# Visitor Design Pattern

## 1. Overview
The Visitor Pattern is a behavioral design pattern that separates operations from the objects on which they operate.

It allows new operations to be added without modifying the existing element classes.

## 2. Problem
When different operations need to be performed on a collection of object types, adding new operations directly to those classes can make the code difficult to maintain.

## 3. Solution
Create a Visitor interface containing operations for different element types.

Each element accepts a visitor and calls the appropriate visitor method.

## 4. Components
- Visitor: Declares operations for different element types.
- Concrete Visitor: Implements the operations.
- Element: Defines the accept method.
- Concrete Element: Calls the corresponding visitor method.
- Object Structure: Contains the elements.

## 5. Java Example

interface Visitor {
    void visit(Book book);
    void visit(Fruit fruit);
}

interface Item {
    void accept(Visitor visitor);
}

class Book implements Item {

    double price;

    Book(double price) {
        this.price = price;
    }

    public void accept(Visitor visitor) {
        visitor.visit(this);
    }
}

class Fruit implements Item {

    double pricePerKg;
    double weight;

    Fruit(double pricePerKg, double weight) {
        this.pricePerKg = pricePerKg;
        this.weight = weight;
    }

    public void accept(Visitor visitor) {
        visitor.visit(this);
    }
}

class PriceVisitor implements Visitor {

    public void visit(Book book) {
        System.out.println("Book price: " + book.price);
    }

    public void visit(Fruit fruit) {
        System.out.println(
            "Fruit price: " +
            fruit.pricePerKg * fruit.weight
        );
    }
}

public class Main {
    public static void main(String[] args) {

        Item book = new Book(500);
        Item fruit = new Fruit(100, 2);

        Visitor visitor = new PriceVisitor();

        book.accept(visitor);
        fruit.accept(visitor);
    }
}

## 6. Advantages
- Adds new operations without modifying element classes.
- Separates operations from object structures.
- Supports multiple operations on the same elements.
- Keeps related operations organized.

## 7. Disadvantages
- Adding a new element type requires updating visitors.
- Can increase the number of classes.
- May be difficult to use with frequently changing object structures.

## 8. Real-World Use Cases
- Compiler syntax tree processing.
- Document processing systems.
- Reporting systems.
- File system operations.

## 9. Key Takeaway
Visitor separates operations from the objects they operate on, making it easier to introduce new operations.
