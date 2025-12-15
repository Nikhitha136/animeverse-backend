# animeverse-backend

Class - A blueprint/template that defines attribute(data) and methods(behavior).
object - an instance of a class; the actual entity created from the blueprint.
oop(object oriented programming) - it is a software design based on concepts of classess and objects, focusing on encapsulation, inheritance, polymorphism and abstraction.

Example:
class - car defines properties(color, model, speed) and behaviours(drive(), brake()).
oject - "My red swift desire".

// Class definition (blueprint)
class Car {
    String brand;
    int speed;

    // Constructor
    Car(String brand, int speed) {
        this.brand = brand;
        this.speed = speed;
    }

    // Method (behavior)
    void drive() {
        System.out.println(brand + " is driving at " + speed + " km/h");
    }
}

// Main program
public class Main {
    public static void main(String[] args) {
        // Object creation (instance of Car class)
        Car myCar = new Car("Honda Civic", 120);
        myCar.drive();  // Output: Honda Civic is driving at 120 km/h
    }
}

Short answer: class is like a blueprint, and an object is the actual product built from it. For example, a Car class defines properties and behaviors, while my Honda Civic is an object of that class. OOP allows us to model real‑world entities in code, making programs more modular and reusable.

🏛 The Four Pillars of OOP
1. Encapsulation
- Definition: Wrapping data (fields) and methods (behavior) together, restricting direct access to data.
- Real‑world analogy: A bank account — you can deposit/withdraw, but you can’t directly change the balance.
- Code (Java):
class BankAccount {
    private double balance;   // hidden data

    public void deposit(double amount) { balance += amount; }
    public double getBalance() { return balance; }
}
class BankAccount {
    private double balance;   // hidden data

    public void deposit(double amount) { balance += amount; }
    public double getBalance() { return balance; }

}

2. Inheritance
- Definition: One class derives properties/behaviors from another.
- Real‑world analogy: A child inherits traits from a parent.
- Code (Java):

class Vehicle { void start() { System.out.println("Starting..."); } }
class Car extends Vehicle { void honk() { System.out.println("Beep!"); } }

3. Polymorphism
- Definition: Same method name, different implementations.
- Real‑world analogy: “Draw” means different things for a circle vs. a rectangle.
- Code (Java):

class Shape { void draw() { System.out.println("Drawing shape"); } }
class Circle extends Shape { void draw() { System.out.println("Drawing circle"); } }

4. Abstraction
- Definition: Hiding implementation details, showing only essential features.
- Real‑world analogy: Driving a car — you use the steering wheel and pedals without knowing engine details.
- Code (Java):
abstract class Animal {
    abstract void sound();   // abstract method
}
class Dog extends Animal {
    void sound() { System.out.println("Woof!"); }
}

OP is built on four pillars: Encapsulation (hiding data), Inheritance (reusing code), Polymorphism (same interface, different behavior), and Abstraction (hiding complexity). For example, a Car class can encapsulate speed, inherit from Vehicle, override methods to show polymorphism, and abstract away engine details so the driver only sees controls.







