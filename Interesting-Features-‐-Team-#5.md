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

----

## 2. PDF Liquidation Reports (Interesting Functionality)

**Description:**

The Liquidation module enables administrators to generate a monthly PDF report for each referee, summarizing all matches officiated, applied fees (ranking, tournament, and per-assignment), and the total payment amount.

This is not a simple CRUD operation — it combines business logic (fees calculation), data aggregation (matches and assignments), and document generation (PDF export). The result is a professional, ready-to-send financial document for referees.

**Route:**

List liquidations: http://localhost:8080/admin/liquidations

- Export PDF: http://localhost:8080/admin/liquidations/export/{refereeId}?period=yyyy-MM

**Class and starting methods:**

- Class: LiquidationController

**Methods:**

@GetMapping("/admin/liquidations")
public String index(...)

- Aggregates assignments for the selected month, computes totals, and displays results.

@GetMapping("/admin/liquidations/export/{refereeId}")
public void exportPdf(Long refereeId, YearMonth period, HttpServletResponse response)

- Builds a styled PDF document using iText (lowagie) with tables and totals.

- Automatically downloads the file as liquidation-{email}-{period}.pdf.

**Why it’s interesting:**

- Implements automated financial reporting for referees.

- Integrates with iText to produce real PDF documents.

- Moves beyond CRUD into value-added functionality for the end-user (payment evidence, transparency, professionalism).

- Adds business intelligence: calculation of base fees by ranking/tournament and per-assignment rules

<img width="1903" height="511" alt="image" src="https://github.com/user-attachments/assets/5190508b-72dd-453f-abd3-795ccc37f3b7" />
<img width="977" height="399" alt="image" src="https://github.com/user-attachments/assets/c4bfb281-6595-4431-8883-ee60a3fefc82" />

---
## 3. Referee & Tournament Statistics (Interesting Functionality)

**Description:**

The Statistics module provides administrators with a real-time overview of the system’s activity. Instead of only showing stored records, it analyzes and summarizes data to reveal patterns and performance indicators.

Specifically, it shows:

- Scheduled vs. Completed matches (activity overview).

- Top-5 referees of the month (based on the number of matches officiated).

- Active tournaments (with matches scheduled for the future).

This functionality goes beyond CRUD by giving business intelligence to the admin — helping with performance tracking, referee workload distribution, and tournament monitoring.

**Route:**

http://localhost:8080/admin/statistics

**Class and starting method:**

- Class: AdminDashboardController

Method:

@GetMapping("/statistics")
public String statistics(Model model)

- Aggregates and processes match, referee, and tournament data to compute statistics.

- Prepares DTOs like TopRefRow for easy rendering in the view.

**Why it’s interesting:**

- Provides KPIs (key performance indicators) to administrators.

- Introduces data aggregation and filtering by date ranges (current month, future tournaments).

- Enhances decision-making:

- Identifying referees with the highest activity.

- Monitoring how many matches are yet to be played vs. already completed.

- Detecting ongoing tournaments.

- Shifts the system from data storage to data analysis.

<img width="1903" height="779" alt="image" src="https://github.com/user-attachments/assets/a2ebee6e-8d13-4027-9f26-001abd57427c" />

---

## 4. Search Referees by Email

**Description:**

The system allows administrators to quickly find referees by typing part or all of their email address in a search bar. This functionality improves usability when the referee list becomes large, avoiding manual scrolling.

**Why It’s Interesting**

Unlike standard CRUD operations, this feature improves data accessibility and administrator productivity. By supporting partial and case-insensitive matches, it provides a more intuitive experience for users who may not remember exact referee emails. This goes beyond basic list display and demonstrates attention to usability in real-world scenarios.

Status: Implemented and tested at endpoint

**http://localhost:8080/admin/referees?q=<email>**

<img width="1904" height="444" alt="image" src="https://github.com/user-attachments/assets/cdce393e-a457-4eb1-b557-6a30dba10763" />
