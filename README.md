# BloodLink – Hospital & Blood Bank Collaboration Platform

A Java Swing desktop app with a MySQL database, built with **Apache Ant** (opens directly in NetBeans). It connects **hospitals** and **blood banks** so a patient who needs blood gets the right, compatible units quickly, and every step is tracked.

---

## 1. Problem statement

When a patient needs a transfusion, the hospital usually phones or emails a blood bank. That causes four problems:

- Requests get lost.
- Nobody knows the current stock.
- Incompatible or expired blood can be picked.
- There is no record of who approved what.

**BloodLink** replaces the phone calls with **work requests** that move between people and organisations. Each request has a status and a full history in MySQL.

### Why both enterprises are essential

| Enterprise | What it contributes | Without it… |
|---|---|---|
| **Hospital** (City General Hospital) | Knows the patients, decides who needs blood and how urgently, approves the cost and confirms the transfusion | The blood bank has no idea who needs blood |
| **Blood Bank** (Niagara Regional Blood Bank) | Collects blood from donors, tests and stores it, cross-matches compatible units and dispatches them | The hospital has no blood to give |

Neither organisation can save the patient alone. Together they cover the whole chain: **donor → blood bank → hospital → patient**.

---

## 2. Players (roles)

| Role | Type | Enterprise | Main jobs |
|---|---|---|---|
| System Admin | platform admin | – | CRUD enterprises and user accounts, view all requests |
| **Hospital Admin** | **admin** | Hospital | Approve or reject doctors' requests, order blood, request donor drives, manage doctors |
| **Doctor** | **normal** | Hospital | CRUD patients, request blood, confirm receipt |
| **Blood Bank Manager** | **admin** | Blood Bank | Accept or reject hospital orders, run donor drives, watch stock, manage lab techs |
| **Lab Technician** | **normal** | Blood Bank | CRUD donors and blood units, cross-match and dispatch |

## 3. Work requests (4 types, 2 cross-enterprise)

| # | Work request | From → To | Cross-enterprise? | Status flow |
|---|---|---|---|---|
| WR1 | Blood Request | Doctor → Hospital Admin | No | PENDING → FORWARDED / REJECTED / CANCELLED → DISPATCHED → DELIVERED |
| WR2 | **Blood Order** | Hospital Admin → Blood Bank Manager | **Yes** | PENDING → ACCEPTED / REJECTED → DISPATCHED → DELIVERED |
| WR3 | Cross-Match Test | Blood Bank Manager → Lab Technician | No | PENDING → COMPLETED / REJECTED |
| WR4 | **Donor Drive** | Hospital Admin → Blood Bank Manager | **Yes** | PENDING → SCHEDULED → COMPLETED (or REJECTED) |

Requests are linked through `parent_request_id`, so you can follow the full chain WR1 → WR2 → WR3. Every multi-step change runs inside **one database transaction**, so data is never left half-updated.

### Business rules (real-world logic)

- **Blood compatibility:** O- can give to everyone, and AB+ can receive from everyone. The lab picks the exact group first, then compatible groups, oldest expiry first.
- **Donor eligibility:** age 18–65 and at least **56 days** since the last donation.
- **Expiry:** units past their expiry date are marked `EXPIRED` automatically.
- Reserved or issued units cannot be edited or deleted.
- A request that someone else already handled cannot be processed twice.
- Passwords are stored as **SHA-256 hashes**.

---

## 4. Tech stack & design

- **Java 17+**, **Swing** UI (FlatLaf look-and-feel)
- **MySQL 8** running in **Docker**, connected with **JDBC** (`mysql-connector-j`)
- **Apache Ant** build (`build.xml`) and **JUnit 4** tests

### OOP concepts used

| Concept | Where |
|---|---|
| Abstract classes + inheritance | `User` → 5 role classes, `Enterprise` → `Hospital` / `BloodBank`, `WorkRequest` → 4 request classes, `BaseDashboard` → 5 dashboards, `FormDialog` → 8 dialogs, `BaseDAO` → 6 DAOs |
| Interfaces | `Identifiable`, `Approver` (only admin roles implement it), generic `CrudDAO<T>` |
| Polymorphism | `getRole()`, `getSummary()`, `getContribution()`, `canApprove()` |
| Encapsulation | private fields with getters and setters, validation in `Validator` |
| Design patterns | Singleton (`DBConnection`), Factory (`User.create`, `WorkRequest.create`, `DashboardFactory`), DAO, Template Method (`BaseDashboard`, `FormDialog`) |
| Generics, enums, lambdas, streams, exceptions | `DataTable<T>`, `BloodGroup`, `RequestStatus`, custom `AppException` hierarchy |

### Project structure

```
BloodLink/
├── docker-compose.yml          MySQL 8 container (auto-loads sql/init)
├── build.xml                   Ant build: compile, jar, run, test
├── nbproject/project.xml       lets NetBeans open the folder as a project
├── lib/                        jars (auto-downloaded on the first build)
├── sql/
│   ├── init/01_schema.sql      tables, constraints, views
│   ├── init/02_seed.sql        sample enterprises, users, patients, donors, units, requests
│   ├── init/03_audit_log.sql   change log: records every add / update / delete
│   ├── 03_crud_demo_queries.sql queries to run in MySQL Workbench for the demo
│   └── 04_show_changes.sql     shows added, updated and deleted records
├── diagrams/                   use case, class, ER and workflow diagrams (PNG + PlantUML)
├── screenshots/app/            ← put your app screenshots here
├── screenshots/db/             ← put your MySQL Workbench CRUD screenshots here
├── docs/                       presentation guide, git plan, preview screenshots
├── test/com/bloodlink/         86 JUnit tests (unit, database, UI)
└── src/com/bloodlink/          (db.properties also lives in src/)
    ├── Main.java
    ├── db/          DBConnection (Singleton)
    ├── model/       Enterprise, User + roles, Patient, Donor, BloodUnit, enums
    │   └── workrequest/  WorkRequest + 4 subclasses, RequestType/Status, Priority
    ├── dao/         CrudDAO<T>, BaseDAO, 6 DAOs (all SQL lives here)
    ├── service/     AuthService, UserService, WorkflowService (business rules + transactions)
    ├── ui/          LoginFrame, 5 dashboards, RequestDetails, StaffManager
    │   ├── components/  Theme, DataTable, StockChartPanel, StatCard, DateField, UIHelper
    │   └── dialogs/     FormDialog + 8 add/edit dialogs
    └── util/        Validator, PasswordUtil, exceptions
```

---

## 5. Setup & run

### Prerequisites

- JDK 17 or newer
- Docker Desktop
- Apache Ant 1.10+ (NetBeans already includes Ant)
- MySQL Workbench (for viewing data)

### Step 1 – Start the database

```bash
docker compose up -d
```

This starts MySQL 8 on `localhost:3306` (user `root`, password `root`). On the **first** start it runs `sql/init/01_schema.sql`, `02_seed.sql` and `03_audit_log.sql` automatically.

To reset the database to the sample data:

```bash
docker compose down -v
docker compose up -d
```

### Step 2 – Build and run the app

**NetBeans:** *File → Open Project*, select the `BloodLink` folder, then press **Run** (F6). Use **Test** (Alt+F6) to run the tests.

**Command line:**

```bash
ant              # downloads libraries into lib/, compiles, builds dist/BloodLink.jar
ant run          # starts the app
java -jar dist/BloodLink.jar   # or run the jar directly
```

If your MySQL settings are different, edit `src/db.properties`, or put a `db.properties` file in the project folder.

### Step 2b – Run the tests

```bash
ant test         # all 86 tests (MySQL must be running)
ant test-unit    # only the 23 tests that need no database
```

- The database tests use a **separate schema, `bloodlink_test`**, rebuilt from `sql/init` before each test, so your demo data is never touched.
- The UI tests skip themselves on machines without a screen.
- An HTML report is written to `build/test/reports/junit-noframes.html`.

| Test class | What it checks | Tests |
|---|---|---|
| `unit/BloodGroupTest` | Full 8×8 blood compatibility table | 6 |
| `unit/DonorAndUnitTest` | 56-day donor rule, age limits, expiry | 4 |
| `unit/ModelFactoryTest` | Factories, inheritance, roles, rubric counts (4 work requests, 2 cross-enterprise) | 7 |
| `unit/UtilTest` | Input validation, SHA-256 passwords, friendly SQL error messages | 6 |
| `db/SchemaAndDaoTest` | CRUD on every table, constraints, views, cascades, demo SQL script | 20 |
| `db/AuthAndUserServiceTest` | Login, wrong password, SQL injection attempt, deactivation, user rules | 10 |
| `db/WorkflowServiceTest` | Every work request path, unit allocation, rollback, permissions, other-enterprise access | 20 |
| `ui/UiTest` | All 5 dashboards, every tab, every form with valid and invalid input | 13 |

### Step 3 – Connect MySQL Workbench

Use host `127.0.0.1`, port `3306`, user `root`, password `root`, schema `bloodlink`.

### Demo accounts

| Username | Password | Role |
|---|---|---|
| admin | admin123 | System Admin |
| hadmin | hadmin123 | Hospital Admin – City General Hospital |
| doctor | doctor123 | Doctor – City General Hospital |
| bbmanager | bbm123 | Blood Bank Manager – Niagara Regional Blood Bank |
| labtech | lab123 | Lab Technician – Niagara Regional Blood Bank |

Extra accounts for the second hospital and second blood bank: `hadmin2`, `doctor2`, `bbmanager2`, `labtech2`. They use the same passwords as the matching role above.

---

## 6. Demo script (about 12 minutes)

1. **doctor**: add a patient (Create), edit them (Update), then click *Request Blood for Patient* (WR1).
2. **hadmin**: on the *Overview* tab, show the partner blood bank's live stock chart. In *Approvals*, click *Approve & Order*, pick the blood bank and see the compatible stock. This creates WR2, which crosses enterprises.
3. **bbmanager**: in *Hospital Orders*, click *Accept & Send to Lab* (WR3).
4. **labtech**: in *Cross-Match Tests*, click *Cross-Match & Dispatch*. Units become RESERVED and the stock chart drops.
5. **doctor**: on *My Blood Requests*, click *Confirm Blood Received*. Status becomes DELIVERED and units become ISSUED. Double-click a row to show the full chain.
6. **hadmin**: click *Request Donor Drive* (WR4). Then as **bbmanager**: *Schedule*, then *Mark Completed*.
7. **labtech**: register a donor and use *Record Donation* (Create a unit). Edit a unit to *Discarded* (Update). Delete a test donor (Delete).
8. **admin**: show the network overview, enterprise and user CRUD, and *All Work Requests*.
9. Between steps, switch to MySQL Workbench and run the queries in `sql/03_crud_demo_queries.sql` to show the rows changing.

---

## 7. Screenshots

- `screenshots/app/` – every window of the running application
- `screenshots/db/` – MySQL Workbench before and after each CRUD operation. Every add, edit and delete is recorded automatically in the `audit_log` table (`sql/init/03_audit_log.sql`); run the queries in `sql/04_show_changes.sql` to display them.
- `docs/preview/` – reference screenshots of every screen

## 8. Diagrams

- `diagrams/use_case_diagram.png`
- `diagrams/class_diagram.png`
