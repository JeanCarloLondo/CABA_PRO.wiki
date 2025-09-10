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
