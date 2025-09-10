## 1. Admin Dashboard (Interesting Functionality)

**Description:**

The Admin Dashboard provides a centralized overview of the system. Unlike simple CRUD operations, this section aggregates and visualizes critical data such as tournaments, referees, and assignments in one place.
It’s interesting because it allows administrators to quickly monitor system activity, performance, and potential bottlenecks, turning raw data into actionable insights.

**Route:**

http://localhost:8080/admin/dashboard

**Class and starting method:**

- Class: AdminDashboardController (assumed, based on naming convention)

**Method:**

@GetMapping("/admin/dashboard")
public String dashboard(Model model)

- Collects data across multiple entities (tournaments, referees, assignments).

- Prepares aggregated statistics and metrics.

- Returns the admin/dashboard template with all insights.

**Why it’s interesting:**

- Moves beyond basic CRUD into data aggregation and visualization.

- Provides real-time management insights to Admins.

- Central hub for decision-making, not just data entry.

<img width="1888" height="750" alt="image" src="https://github.com/user-attachments/assets/25b896f0-405f-4694-8396-25b6adde2da9" />
