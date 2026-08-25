# Design Principles — Practical Implementation

A practical JavaScript implementation of fundamental software engineering design principles covered in the **Software Engineering Best Practices** module.

This repository demonstrates the practical application of:

- SOLID Principles
- DRY — Don't Repeat Yourself
- YAGNI — You Aren't Gonna Need It
- KISS — Keep It Simple
- SoC — Separation of Concerns

The goal is not only to implement the principles, but also to demonstrate how they improve maintainability, testability, extensibility, readability, and separation of responsibilities.

---

## Table of Contents

- [Overview](#overview)
- [Learning Objectives](#learning-objectives)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Practical Tasks](#practical-tasks)
- [Getting Started](#getting-started)
- [Running Tests](#running-tests)
- [Design Principles Demonstrated](#design-principles-demonstrated)
- [SOLID](#solid)
- [DRY](#dry)
- [YAGNI](#yagni)
- [KISS](#kiss)
- [Separation of Concerns](#separation-of-concerns)
- [Verification](#verification)
- [Engineering Principles](#engineering-principles)
- [Author](#author)
- [License](#license)

---

## Overview

This project contains practical implementations for 15 design-principle tasks.

The implementation focuses on writing code that is:

- Easy to understand
- Easy to test
- Easy to extend
- Easy to modify
- Loosely coupled
- Highly cohesive
- Free from unnecessary duplication
- Free from unnecessary complexity

The examples use modern JavaScript with ES modules.

---

## Learning Objectives

By completing this project, the following concepts are demonstrated:

### SOLID

- Single Responsibility Principle
- Open/Closed Principle
- Liskov Substitution Principle
- Interface Segregation Principle
- Dependency Inversion Principle

### DRY

- Extracting duplicated logic
- Creating a single source of truth
- Recognizing when similar code represents different concerns

### YAGNI

- Removing unnecessary parameters
- Avoiding speculative abstractions
- Implementing only the currently required functionality

### KISS

- Replacing clever expressions with readable code
- Simplifying dense logic
- Understanding when additional complexity is justified

### SoC

- Separating business logic from presentation
- Unit testing pure business logic
- Replacing one presentation layer with another without changing business logic

---

## Tech Stack

| Technology | Purpose |
|---|---|
| JavaScript | Implementation language |
| Node.js | Runtime environment |
| npm | Package management |
| Vitest | Unit testing |
| ES Modules | JavaScript module system |
| Git | Version control |
| GitHub | Repository hosting |

---

## Project Structure

```text
design-principles-practical/
│
├── src/
│   ├── solid/
│   │   ├── srp.js
│   │   ├── ocp.js
│   │   └── dip.js
│   │
│   ├── dry/
│   │   ├── shared-logic.js
│   │   ├── constants.js
│   │   └── intentional-duplication.js
│   │
│   ├── yagni/
│   │   ├── minimal-function.js
│   │   ├── abstraction.js
│   │   └── minimal-feature.js
│   │
│   ├── kiss/
│   │   ├── clear-expression.js
│   │   ├── readable-function.js
│   │   └── justified-complexity.js
│   │
│   └── soc/
│       ├── report.js
│       └── presentation.js
│
├── tests/
│   └── report.test.js
│
├── .gitignore
├── package.json
├── package-lock.json
└── README.md