# SOLID Principles: Senior Developer Quick Guide

A quick-reference guide to the five design principles intended to make software designs more understandable, flexible, and maintainable.



[Image of SOLID principles diagram]


---

## 1. Single Responsibility Principle (SRP)
A class should have one, and only one, reason to change. It should encapsulate just one single, tightly focused responsibility or behavior.

**Example (TypeScript):**
Separating data representation from data persistence and business actions.

❌ *Anti-pattern:*
```typescript
class User {
  constructor(public name: string, public email: string) {}
  
  saveToDatabase() { /* DB logic */ }
  sendWelcomeEmail() { /* Email logic */ }
}

```

✅ *Best Practice:*

```typescript
class User {
  constructor(public name: string, public email: string) {}
}

class UserRepository {
  save(user: User) { /* DB logic */ }
}

class UserMailer {
  sendWelcome(user: User) { /* Email logic */ }
}

```

---

## 2. Open/Closed Principle (OCP)

Software entities (classes, modules, functions) should be **open for extension, but closed for modification**. You should be able to add new functionality without touching existing code.

**Example (TypeScript):**
Using interfaces/polymorphism instead of large `switch` or `if/else` statements.

❌ *Anti-pattern:*

```typescript
class DiscountCalculator {
  calculate(price: number, type: string): number {
    if (type === 'Student') return price * 0.8;
    if (type === 'Senior') return price * 0.7;
    return price;
  }
}

```

✅ *Best Practice:*

```typescript
interface DiscountStrategy {
  apply(price: number): number;
}

class StudentDiscount implements DiscountStrategy {
  apply(price: number) { return price * 0.8; }
}

class DiscountCalculator {
  calculate(price: number, strategy: DiscountStrategy): number {
    return strategy.apply(price);
  }
}

```

---

## 3. Liskov Substitution Principle (LSP)

Objects of a superclass shall be replaceable with objects of its subclasses without breaking the application. 

A subclass should override methods from a parent class that does not break the functionality of the base class.

**Example (TypeScript):**
If a subclass cannot perform an action of its parent, the hierarchy is flawed.

❌ *Anti-pattern:*

```typescript
class Bird {
  fly() { console.log("Flying..."); }
}

class Penguin extends Bird {
  fly() { throw new Error("Penguins cannot fly!"); } // Breaks LSP
}

```

✅ *Best Practice:*

```typescript
class Bird { /* Base bird properties */ }

class FlyingBird extends Bird {
  fly() { console.log("Flying..."); }
}

class SwimmingBird extends Bird {
  swim() { console.log("Swimming..."); }
}

class Penguin extends SwimmingBird {}

```

---

## 4. Interface Segregation Principle (ISP)

Clients should not be forced to depend upon interfaces that they do not use. Better to have multiple, specific interfaces than one general-purpose, bloated interface.

**Example (TypeScript):**

❌ *Anti-pattern:*

```typescript
interface Worker {
  work(): void;
  eat(): void; // Robots shouldn't be forced to implement eat()
}

class Robot implements Worker {
  work() { console.log("Working..."); }
  eat() { throw new Error("I don't eat!"); }
}

```

✅ *Best Practice:*

```typescript
interface Workable {
  work(): void;
}

interface Eatable {
  eat(): void;
}

class Robot implements Workable {
  work() { console.log("Working..."); }
}

class Human implements Workable, Eatable {
  work() { console.log("Working..."); }
  eat() { console.log("Eating..."); }
}

```

---

## 5. Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g., interfaces). Abstractions should not depend on details; details should depend on abstractions.

**Example (TypeScript):**
Injecting dependencies via constructor interfaces instead of hardcoding classes.

❌ *Anti-pattern:*

```typescript
class StripeAPI {
  charge(amount: number) { /* logic */ }
}

class CheckoutService {
  private api = new StripeAPI(); // Tightly coupled to a specific implementation
  
  processPayment(amount: number) {
    this.api.charge(amount);
  }
}

```

✅ *Best Practice:*

```typescript
interface PaymentProcessor {
  process(amount: number): void;
}

class StripeAdapter implements PaymentProcessor {
  process(amount: number) { /* Stripe logic */ }
}

class CheckoutService {
  // Depends on abstraction, injected via constructor
  constructor(private processor: PaymentProcessor) {}
  
  processPayment(amount: number) {
    this.processor.process(amount);
  }
}

```


