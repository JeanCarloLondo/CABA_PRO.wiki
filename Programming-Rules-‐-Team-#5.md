**This document establishes the essential programming rules that must be followed in the development of the CABA Pro project.**
**The rules are divided by project layers (Controllers, Services, Repositories, Views/Templates), followed by global development instructions.**

# 1. Controllers

- Never implement business logic directly in controllers. Controllers must delegate logic to their respective services **(e.g., MatchController → MatchService).**

- Every HTTP route must be associated with its corresponding controller.

- Controllers must only handle request validation, calling services, and returning responses/views.

- Use Spring annotations properly: @Controller for MVC, @RestController for REST APIs.

# 2. Services

- All business logic must reside inside @Service classes.

- Services must orchestrate data from repositories, apply business rules, and provide results to controllers.

- Services must be injected into controllers using constructor-based dependency injection (preferred) or @Autowired.

- Avoid direct access from controllers to repositories; services are the middle layer.

# 3. Repositories

- All persistence operations must be encapsulated in repository interfaces.

- Use Spring Data JPA (JpaRepository or CrudRepository) instead of manually writing queries unless strictly necessary.

- Mark repository interfaces with @Repository.

- Use JPA/Hibernate annotations (@Entity, @Table, @Id, @GeneratedValue, etc.) for domain entities.

- Respect relationships from the domain model **(e.g., @OneToMany, @ManyToOne, @ManyToMany).**

# 4. Views / Templates (Thymeleaf)

- All user-facing pages must be implemented using Thymeleaf templates (.html).

- Templates must not contain business logic; only simple expressions for displaying data.

- Use model attributes passed from controllers to populate the UI.

- Keep HTML clean, structured, and styled using CSS frameworks if necessary **(e.g., Bootstrap).**

- Ensure consistent UI elements across views (header, navigation, footer).

# 5. Dependency Injection

- Always apply dependency injection (@Autowired or constructor injection) instead of manual object creation (new).

**Example (constructor injection – preferred):**

```javascript
@Controller
public class MatchController {

    private final MatchService matchService;

    public MatchController(MatchService matchService) {
        this.matchService = matchService;
    }
}
```
# 6. Global Instructions

- The system must be a Spring Boot 3.x web project with a MySQL database.

- Implement all classes defined in the C4 domain model (Entities, Services, Controllers, etc.).

**A README.md must exist in the root of the repository with:**

- Instructions to run the project (Maven commands or IDE).

- Main route to start (http://localhost:8080/).

- Additional environment variables or configuration needed.

# 7. Collaboration Rules

- Use GitHub Projects to divide tasks and assign responsibilities to each team member.

All commits, branches, and pull requests must follow the style guide (see [Coding Style Guide](https://github.com/JeanCarloLondo/CABA_PRO/wiki/Programming-Style-Guide-%E2%80%90-Team-%235)
).

- Every feature must be tested with dummy data before merging into main.

- Each pull request must be reviewed by at least one team member.