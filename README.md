# LLD Practice: Java Notes

A collection of **Low Level Design (LLD)** problems, design pattern notes, and clean Java implementations. The goal is to build strong object-oriented design skills and prepare for machine coding and LLD interview rounds.

## What's inside

- **Notes** on OOP, SOLID principles, and design patterns
- **Solved LLD problems** with class diagrams and runnable Java code
- **Interview checklist** for approaching any LLD question

## Repository structure

```
lld-practice-java/
├── notes/
│   ├── 01-oop-fundamentals.md
│   ├── 02-solid-principles.md
│   ├── 03-design-patterns/
│   │   ├── creational/
│   │   ├── structural/
│   │   └── behavioral/
│   └── 04-lld-interview-approach.md
├── problems/
│   ├── parking-lot/
│   │   ├── README.md        # requirements, assumptions, design decisions
│   │   ├── diagrams/        # class / sequence diagrams
│   │   └── src/
│   ├── elevator-system/
│   ├── bookmyshow/
│   ├── splitwise/
│   ├── tic-tac-toe/
│   └── ...
├── common/                  # shared utilities
└── README.md
```

## Problems

| # | Problem | Key concepts | Patterns used | Status |
|---|---------|--------------|---------------|--------|
| 1 | Parking Lot | Entities, pricing | Strategy, Factory | ✅ |
| 2 | Elevator System | State machine, scheduling | State, Observer | 🚧 |
| 3 | BookMyShow | Concurrency, seat locking | Singleton, Builder | ⬜ |
| 4 | Splitwise | Graph, settlement | Strategy | ⬜ |
| 5 | Tic Tac Toe | Game loop, extensibility | Strategy | ⬜ |
| 6 | Rate Limiter | Algorithms, thread safety | Strategy | ⬜ |
| 7 | LRU Cache | Data structures | – | ⬜ |

✅ Done  🚧 In progress  ⬜ Planned

## Design patterns covered

- **Creational:** Singleton, Factory, Abstract Factory, Builder, Prototype
- **Structural:** Adapter, Decorator, Facade, Proxy, Composite
- **Behavioral:** Strategy, Observer, State, Command, Chain of Responsibility, Template Method

## How I approach an LLD problem

1. **Clarify requirements:** functional, non-functional, scope, assumptions
2. **Identify entities and actors:** nouns become classes
3. **Define relationships:** is-a, has-a, uses
4. **Apply SOLID:** keep classes focused and extensible
5. **Pick patterns only where they fit:** avoid over-engineering
6. **Draw the class diagram:** attributes, methods, interfaces
7. **Write the code:** clean, testable, with proper exception handling
8. **Discuss extensions and concurrency:** how it scales and what breaks

## Getting started

**Prerequisites**
- JDK 17+
- Maven or Gradle (optional)
- Any IDE (IntelliJ IDEA recommended)

**Run a problem**
```bash
git clone https://github.com/<your-username>/lld-practice-java.git
cd lld-practice-java/problems/parking-lot/src
javac *.java
java Main
```

## Conventions

- One folder per problem, each with its own `README.md`
- Each problem README includes requirements, class diagram, design decisions, and possible extensions
- Code follows SOLID principles and is written to be readable first
- Package-by-feature, with interfaces separated from implementations

## Resources

- *Head First Design Patterns*: Freeman & Robson
- *Clean Code* and *Clean Architecture*: Robert C. Martin
- *Effective Java*: Joshua Bloch
- [Refactoring Guru: Design Patterns](https://refactoring.guru/design-patterns)

## Contributing

This is primarily a personal learning repo, but suggestions and improvements are welcome. Open an issue or a pull request.

## License

MIT, see [LICENSE](LICENSE).

---
⭐ If you find this useful, consider starring the repo!
