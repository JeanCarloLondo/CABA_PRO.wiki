## Login

**Description:**

Authentication screen where referees and administrators enter their credentials. Depending on the assigned role, the system redirects the user to the appropriate dashboard.

**Route:**

http://localhost:8080/login

**Class and starting method:**

- Class: SecurityConfig

- Method: securityFilterChain(HttpSecurity http, CustomLoginSuccessHandler successHandler)

This method configures the custom login page (.loginPage("/login")) and defines the successHandler that manages redirection based on the user role.

<img width="1919" height="953" alt="image" src="https://github.com/user-attachments/assets/0110f049-d797-4f5b-a6a4-257f29848569" />

----

## Admin Dashboard

**Description:**

Main administration panel where administrators can view an overview of the system, including alerts, management options, and access to detailed statistics of matches, referees, and tournaments.

**Route:**

http://localhost:8080/admin/dashboard

**Class and starting method:**

- Class: AdminDashboardController

- Method: dashboard(Model model, @ModelAttribute("success") String success, @ModelAttribute("error") String error)

This method initializes the admin dashboard view, handling optional success/error messages passed from other operations.

<img width="1915" height="886" alt="image" src="https://github.com/user-attachments/assets/7001acad-f132-4ace-8af3-aafaa51cbc33" />

----

##  Referee Dashboard

**Description:**

This is the referee’s main panel, where each referee can view their personal profile information, manage assignments (accept/reject matches), and update their contact details. The referee must have received their account details from the Admin in order to access this section.

**Route:**

http://localhost:8080/referee/dashboard/{id}

**Class and starting method:**

- Class: RefereeDashboardController

- Method:

@GetMapping("/referee/dashboard/{id}")
public String dashboard(@PathVariable Long id, Model model)

Retrieves the referee by their id, loads their personal information, and lists all the matches assigned to them. The method then returns the referee/dashboard template.

### **Additional functionalities in this controller:**

- GET /referee/matches → Shows only the logged-in referee’s assignments (based on authentication).

- POST /referee/dashboard/{refId}/assignments/{aId}/accept → Accept an assignment.

- POST /referee/dashboard/{refId}/assignments/{aId}/reject → Reject an assignment.

- POST /referee/dashboard/{id}/update → Update referee profile information (email and phone number).

<img width="1911" height="911" alt="image" src="https://github.com/user-attachments/assets/c502a331-9f61-40b9-afbc-1e56768558ac" />

----

## Tournament Management

**Description:**

This section allows Administrators to manage tournaments (create, edit, list, delete). Each tournament can later have referees assigned to it.

**Route:**

http://localhost:8080/admin/tournaments

**Class and starting method:**

- Class: TournamentController

- Method (List):

@GetMapping
public String list(@ModelAttribute("success") String success,
                   @ModelAttribute("error") String error,
                   Model model)


- Loads all tournaments from the database.

- Passes success/error flash messages when necessary.

- Returns the admin/tournaments/list template.

**Additional functionalities:**

**Create tournament:**

- GET /admin/tournaments/new → Form for a new tournament.

- POST /admin/tournaments → Create tournament in DB.

**Edit tournament:**

- GET /admin/tournaments/{id}/edit → Form for editing tournament.

- POST /admin/tournaments/{id} → Update tournament.

- Delete tournament:

- POST /admin/tournaments/{id}/delete → Delete tournament.

<img width="1901" height="569" alt="image" src="https://github.com/user-attachments/assets/67fef765-d4fa-49b3-8732-ad9266b5e3bc" />

----
## Tournament Referee Assignment

**Description:**

This section allows administrators to assign referees to a tournament or remove them.

**Route:**

http://localhost:8080/admin/tournaments/{id}/referees

**Class and starting method:**

- Class: TournamentController

**Method (Referees):**

@GetMapping("/{id}/referees")
public String referees(@PathVariable Long id, Model model)

- Retrieves tournament details.

- Retrieves assigned referees and available referee candidates.

- Returns the admin/tournaments/referees template.

**Additional functionalities:**

- Add referee:

- POST /admin/tournaments/{id}/referees/add → Assign a referee to the tournament.

- Remove referee:

- POST /admin/tournaments/{id}/referees/{refId}/remove → Remove a referee from the tournament.

<img width="1862" height="505" alt="image" src="https://github.com/user-attachments/assets/f79277da-6ab7-4b17-a28a-8689bd50c5f7" />

