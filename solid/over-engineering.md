# The Pragmatic Senior: Overengineering & Premature Abstraction

A quick-reference guide to the boundaries of software architecture. Knowing *how* to apply design patterns is a mid-level skill; knowing *when not to* apply them is a senior skill.

---

## 1. YAGNI (You Aren't Gonna Need It)
A core principle of Extreme Programming (XP). Do not add functionality or architectural layers based on a predicted future. Build exactly what is needed for today's requirements. Speculative design creates "dead weight" that the team must maintain.

* **Concept:** Stop writing `IUserRepository`, `UserMongoFactory`, and `BaseRepository<T>` just "in case we switch databases in the future". You probably won't.

---

## 2. Premature Abstraction & "The Wrong Abstraction"
Coined by Sandi Metz: *"Duplication is far cheaper than the wrong abstraction."* Extracting code into generic interfaces too early traps you. When requirements change, unraveling a bad abstraction is significantly harder and more error-prone than modifying duplicated code.

* **Concept:** Wait until the concrete pattern actually emerges before creating an abstraction. 

---

## 3. The Rule of Three (Martin Fowler)
A mathematical rule of thumb for deciding when to refactor and abstract duplicated code:
1. **Write code once:** Just get it done.
2. **Write similar code twice:** Wince at the duplication, but copy, paste, and adapt.
3. **Write similar code a third time:** Stop. Now you understand the true pattern. Refactor, create an interface, and apply SOLID principles.

---

## 4. Ravioli Code & Cognitive Load
The opposite of Spaghetti Code. When you apply Single Responsibility Principle (SRP) to an extreme, you end up with hundreds of tiny, loosely coupled classes (Ravioli). 



While each file is perfectly understandable, the **flow of execution** is completely lost. The complexity hasn't disappeared; it just moved from the files to the *relationships* between the files, drastically increasing the developer's cognitive load.

---

## 5. Accidental vs. Essential Complexity
* **Essential Complexity:** The inherent difficulty of the business problem you are solving (e.g., calculating taxes based on 50 different state laws).
* **Accidental Complexity:** The difficulty introduced by the architecture you chose (e.g., using 5 layers of indirection, DTO mappers, and Event Buses to do a simple CRUD operation).
* **Concept:** A good architecture minimizes accidental complexity.

---

## Code Example: Overengineering vs. Pragmatism

**Scenario:** Creating a new user and saving it to a database.

❌ *Anti-pattern: Overengineered (Premature Abstraction)*
```typescript
// Too many layers for a simple requirement. High cognitive load.
interface IUserRepository { save(user: User): Promise<void>; }
interface IUserFactory { create(name: string): User; }

class SqlUserRepository implements IUserRepository {
  async save(user: User) { /* SQL logic */ }
}

class UserFactory implements IUserFactory {
  create(name: string) { return new User(name); }
}

class CreateUserUseCase {
  constructor(private repo: IUserRepository, private factory: IUserFactory) {}
  
  async execute(name: string) {
    const user = this.factory.create(name);
    await this.repo.save(user);
  }
}

```

✅ *Best Practice: Pragmatic & Cohesive (Until complexity demands otherwise)*

```typescript
// Simple, readable, easy to test, and easy to refactor LATER if needed.
class UserService {
  // If we only have SQL right now, depend on the concrete implementation
  // until "The Rule of Three" or a real business need forces an interface.
  constructor(private db: SqlDatabase) {}

  async createUser(name: string): Promise<User> {
    const user = new User(name);
    await this.db.insert('users', user);
    return user;
  }
}

```
