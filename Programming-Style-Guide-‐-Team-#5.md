**This document defines the official coding style and best practices for the CABA Pro – Basketball Arbitration Management System project.**
**The goal is to ensure consistency, readability, and maintainability across all contributions from the development team.**

# 1. General Principles

- Language: All code, comments, and documentation must be written in English.

- Java Version: Java 21 or higher.

- Style Base: Google Java Style Guide will serve as the reference standard.

- Readability over cleverness: Always prefer clear, simple code over overly complex solutions.

- Self-explanatory code: Variable, class, and method names should clearly reflect their purpose.

# 2. Naming Conventions

- Classes & Interfaces: PascalCase **(e.g., MatchController, PaymentService)**.

- Methods & Variables: camelCase **(e.g., assignReferee, matchDate)**.

- Constants: UPPER_CASE_WITH_UNDERSCORES **(e.g., MAX_REFEREES, DEFAULT_ROLE)**.

- Packages: Lowercase, no underscores **(e.g., com.cabapro.service)**.

- Avoid abbreviations unless they are widely recognized (URL, ID).

# 3. Project Structure

All code must follow a layered architecture consistent with Spring Boot standards:

    src/main/java/com/cabapro/

    controller/   -> REST Controllers (HTTP endpoints)

    service/      -> Business logic (services, orchestration)

    repository/   -> Data access layer (Spring Data JPA, queries)

    model/        -> Domain models, DTOs, entities

    config/       -> Spring Boot configuration classes

    exception/    -> Custom exception handling

**Example:**

- MatchController → Exposes REST API endpoints for matches.

- MatchService → Contains the business logic.

- MatchRepository → Persists Match entities in the database.

# 4. Code Formatting & Style

- Indentation: 4 spaces (no tabs).

- Line Length: Maximum of 100 characters per line.

- Braces: Opening brace on the same line.

  ### Example: Referee assignment logic

```javascript
if (isAvailable) {
  assignReferee();
} else {
  notifyAdmin();
}
```

- One class per file.

- Imports must be explicit (do not use *).

- Fields must be declared private by default, with proper encapsulation.

# 5. Documentation & Comments

- Javadoc is required for all public classes, interfaces, and methods.

- Javadoc must include parameters (@param), return values (@return), and exceptions (@throws) when applicable.

**Example:**

```javascript
/**
 * Assigns a referee to a given match if available.
 *
 * @param refereeId the unique ID of the referee
 * @param matchId the unique ID of the match
 * @return true if the assignment was successful, false otherwise
 */
```

- public boolean assignReferee(Long refereeId, Long matchId) { ... }


- Inline comments (//) may be used sparingly to explain complex logic.

# 6. Git Workflow

## Branch Naming:

- feature/<short-description> → new functionality

- fix/<short-description> → bug fix

- refactor/<short-description> → code restructuring

**Examples:**

- feature/match-scheduling

- fix/payment-calculation

- Commit Messages (English, imperative, short):

**feat: add referee assignment service**

**fix: correct match scheduling validation**

- Pull Requests: Must include a description of the changes, linked issue (if any), and screenshots/tests when relevant.

# 7. Security and Best Practices

- Never hardcode credentials or secrets in the codebase. Use Spring Boot config + environment variables.

- Validate all input from users and external sources.

- Apply proper exception handling (@ControllerAdvice, custom exceptions).

- Always follow SOLID principles and separation of concerns.

# 8. Code Review Guidelines

- Every pull request must be reviewed by at least one team member.

**Reviewers should focus on:**

- Code readability

- Proper naming and structure

- Test coverage

- Adherence to style guidelines