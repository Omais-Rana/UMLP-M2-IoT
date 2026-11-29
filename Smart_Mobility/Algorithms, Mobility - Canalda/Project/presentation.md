# Smart Mobility — Multimodal Group Meeting Planner (Belfort & Montbéliard)

**Comprehensive Project Report & Presentation Source Document**

---

## 1. Executive Summary & Project Vision

**Smart.Mobility** is a multimodal group meeting and itinerary planning web application designed for the **Belfort–Montbéliard** urban and interurban region (France). It solves the real-world coordination problem of getting a group of geographically distributed participants—with heterogeneous transport options (public transit, walking, personal cars, and carpooling)—to converge at a shared destination or intermediate meeting point at a target time.

Instead of planning isolated point-to-point trips, Smart.Mobility evaluates **group convergence strategies**, **carpool pickup assignments**, and **real-time/scheduled public transit schedules** (urban buses and regional TER trains) to present clear, actionable, and shareable itineraries on an interactive map.

---

## 2. Problem Statement & Objectives

### The Challenge
1. **Multi-Origin Group Coordination:** Participants start from different locations across Belfort, Montbéliard, and surrounding towns.
2. **Heterogeneous Mobility Modes:** Some participants own personal cars, while others rely on walking and public transit (Optymo in Belfort, évolitY in Montbéliard, SNCF TER regional rail).
3. **Time Constraints (`depart_at` vs `arrive_by`):** Groups need to either depart at a given time or arrive strictly by a deadline.
4. **Carpooling Complexity:** Drivers can pick up car-less participants along the way, requiring detour/wait optimization and clear driver-passenger assignment.
5. **Shareability:** Once a group itinerary is planned, participants need a fast, frictionless way to share the exact route without re-entering all parameters.

### Core Objectives
- **Unified Multimodal Routing:** Combine Connection Scan Algorithm (CSA) for scheduled transit with Haversine/detour-factored road & walking models.
- **Smart Convergence:** Identify the optimal meeting point (hub) or direct-to-destination strategy, including driver convergence and carpool pickups.
- **Performance & Scalability:** Handle real-world GTFS datasets (2,387 stops, 89 routes, 10,579 trips, 264,604 stop times) within standard PHP memory limits (128 MB) using queued background execution and streaming SQL queries.
- **Intuitive Bilingual UI:** Interactive Leaflet map with EN/FR localization, searchable bus stop selectors, and ephemeral 30-minute shareable route codes.

---

## 3. Technology Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Framework** | Laravel 13 (PHP 8.4) | REST API, queued jobs, Eloquent ORM, validation, scheduling |
| **Database** | MySQL (`misc`) | GTFS timetable storage, candidate hubs, `planning_runs`, `shared_plans`, queue & cache (SQLite `:memory:` used for PHPUnit tests) |
| **Frontend** | Vanilla JS (ES6+), Blade, Tailwind CSS v4, Vite 8 | Interactive UI, sidebar controls, results drawer, modals |
| **Mapping** | Leaflet.js + OpenStreetMap | Interactive map, custom markers, color-coded polylines, popups |
| **Code Quality & Testing** | PHPUnit 12, Laravel Pint | Feature/unit test suite (32 tests, 153 assertions), PSR-12/Laravel formatting |
| **Local Environment** | Laravel Herd | Local `.test` serving and PHP 8.4 runtime |

### System Architecture Diagram

```mermaid
flowchart TD
    UI["Frontend UI (Blade + Leaflet.js + Tailwind CSS)"]
    API["Laravel 13 REST API"]
    DB[("MySQL Database (misc)")]
    Queue["Database Queue Worker (PlanningRun Job)"]
    GTFS["GTFS & Hub Importer (Optymo, evolitY, SNCF TER)"]
    Engine["Planning Engine (CSA + MeetingPointFinder + Carpool Solver)"]
    Share["SharePlanController (6-char Codes, 30-min TTL)"]

    UI -->|"HTTP / JSON"| API
    API -->|"Dispatch Job (202 Accepted)"| Queue
    API -->|"Store / Fetch Codes"| Share
    Share --> DB
    Queue --> Engine
    Engine -->|"Streaming SQL Queries"| DB
    GTFS -->|"Normalized Feeds & Hubs"| DB
    UI -->|"Poll Progress"| API
```

### High-Level Architecture
1. **Data Ingestion Layer (`app/Console/Commands/ImportGtfs.php`):**
   - Imports multi-operator GTFS feeds (directories or ZIPs) for **Optymo** (Belfort), **évolitY** (Montbéliard), and **SNCF TER** (filtered to regional stops).
   - Normalizes encodings (mojibake fixes), extended GTFS times (e.g., `25:30:00`), booleans, and feed-qualified IDs (`feed_id`).
   - Imports curated static meeting-point hubs from `storage/app/data/candidates.json` and destinations from `places.json`.
2. **Routing & Planning Engine (`app/Services/Planning/`):**
   - **Connection Scan Algorithm (CSA):** Forward scan (`earliestArrival`) for `depart_at` and reverse scan (`latestDeparture`) for `arrive_by`.
   - **Pareto & Reachability Ranking (`MeetingPointFinder`):** Evaluates candidate hubs, ranks by participant reachability and travel-time metrics, and selects the single best meeting point option plus one direct independent option.
   - **Carpool Solver:** Assigns opted-in passengers to specific drivers using nearest-neighbour + 2-opt ordering, respecting `max_detour_min` (15 min) and `max_wait_min` (10 min).
3. **Asynchronous Execution & Progress Tracking:**
   - `POST /api/plan` dispatches a database-backed queued job (`PlanningRun`), returning a `planning_id` immediately (`202 Accepted`).
   - Frontend polls `GET /api/plan/{runId}/progress` (non-cacheable) to display a live progress bar and per-participant status.
4. **Ephemeral Route Sharing (`SharePlanController`, `SharedPlan`):**
   - `POST /api/share-plan` generates a unique 6-character unambiguous alphanumeric code (e.g., `4RTCZJ`, excluding `0/O/1/I`) with a **30-minute TTL** (`expires_at`).
   - `GET /api/share-plan/{code}` restores the full option, meeting points, destination, and participant colors/markers without altering the left input form.

---

## 4. Key Features & User Workflow

### A. Interactive Map & Participant Setup
- **Destination Selection:** Searchable dropdown of regional places/stops (`places.json` + GTFS stops) or drag-and-drop red marker on the map.
- **Participant Management:**
  - Click directly on the map or use the **Add** button to create participants.
  - Each participant card features a **searchable bus stop dropdown** (`bootstrapStops`) that syncs coordinates and map markers.
  - **Personal Car & Carpooling:** Checking "Personal car" restricts the driver to car/carpool transport. Drivers see explicit passenger checkboxes (*"Share ride with Participant A"*, etc.) for clear many-to-many carpool assignment.
- **Time Mode:** Toggle between **Depart at** and **Arrive by** with date and time pickers.

### B. Multimodal Planning & Results
- **Two Clear Options:**
  1. **Meeting Point / Carpool Option:** Participants converge at the optimal hub (or carpool pickup) before taking the final group transit leg (resolved to real GTFS line names, modes, and colors) or driving together.
  2. **Direct Independent Option:** Each participant travels directly to the final destination.
- **Visualizations:**
  - Color-coded polylines per participant; dashed lines for walking and `car_passenger` legs.
  - Persistent labeled markers for **Convergence Meeting Points (`M`)** and **Carpool Pickups (`🚗`)**.
  - Collapsible route-detail cards showing transfers, walking distance, wait time, and leg-by-leg schedules.

### C. Ephemeral Code Sharing (30-Minute Expiry)
- **On-Demand Generation:** Clicking **Generate Code** inside any planned route option creates a 6-character code in `shared_plans` and opens a modal showing the code, **"Expires in 30 minutes"** notice, and a **Copy Code** button (with `navigator.clipboard` + `execCommand` fallback for non-HTTPS `.test` domains).
- **Instant Loading:** Entering a code in the top header bar (**Enter** button) or visiting `/?code=XXXXXX` loads the shared route, meeting points, and participant markers directly onto the map.
- **Automatic Cleanup:** Expired codes are rejected with `404` and deleted on access, pruned on new code generation, and scheduled for cleanup every 30 minutes via Laravel's `Prunable` trait (`model:prune`).

### Asynchronous Planning & Ephemeral Sharing Flows

```mermaid
sequenceDiagram
    actor User
    participant UI as "Frontend (map.js)"
    participant API as "Laravel API"
    participant Worker as "Queue Worker"
    participant DB as "MySQL (misc)"

    User->>UI: Click "Calculate Optimal Route"
    UI->>API: POST /api/plan
    API->>DB: Create PlanningRun (pending)
    API-->>UI: 202 Accepted (planning_id)
    loop Every 750ms
        UI->>API: GET /api/plan/{runId}/progress
        API->>DB: Read progress
        API-->>UI: Progress % & participant status
    end
    Worker->>DB: Stream GTFS & compute routes
    Worker->>DB: Save 2 options (completed)
    UI->>UI: Render map polylines & drawer

    User->>UI: Click "Generate Code"
    UI->>API: POST /api/share-plan
    API->>DB: Prune expired & store (expires_at = +30m)
    API-->>UI: 201 Created (6-char code)
    UI-->>User: Show Modal ("Expires in 30 minutes")
```

---

## 5. Technical Deep Dive: Algorithms & Optimizations

### 1. Feed-Qualified Connection Scan Algorithm (CSA)
- **Why CSA?** CSA scans a sorted array of timetable connections in a single linear pass, making it fast and memory-efficient for public transit networks.
- **Feed Qualification:** Stops, trips, and routes are qualified by `feed_id` to prevent ID collisions across Optymo, évolitY, and SNCF TER feeds.
- **Reverse CSA for `arrive_by`:** Instead of slow hourly forward-sampling, `ConnectionScan::latestDeparture` scans backwards from the target arrival time to find the latest feasible departure.

```mermaid
flowchart LR
    P["Participants"] -->|"Has Personal Car"| Car["Driver Route + 2-opt Carpool Pickups"]
    P -->|"No Car (Share Ride)"| Pickup["Picked up at Origin (car_passenger)"]
    P -->|"No Car (Independent)"| Transit["Walking + CSA Transit (Bus / TER)"]

    Car --> Hub["Best Meeting Point Hub"]
    Pickup --> Car
    Transit --> Hub

    Hub -->|"Group Transit Leg or Car"| Dest["Final Destination (Option 1)"]
    P -->|"Direct Journey"| Direct["Final Destination (Option 2)"]
```

### 2. Memory & Performance Optimizations
Real-world GTFS data (264k+ stop times) initially caused PHP memory exhaustion. Two major optimization phases resolved this:
- **Phase 1 (Request-Scoped Dataset):** Stops, candidates, and routes are loaded once per planning request with narrow column projections.
- **Phase 2 (Streaming SQL & Versioned Cache):** Stop times are streamed in departure order via SQL joins (`stop_times` + `trips`), eliminating full PHP collection copies and reducing peak memory for 10-participant scenarios from >512 MB down to **~118 MB** (completing in ~10.4 s under default 128 MB PHP limits).
- **Walking & Spatial Pruning:** Origin, destination, transfer, and total walking are capped at **300 m** (or configured policy limits), pruning unreachable stops early.

### 3. Scope Refinement (Focus on Core Modes)
- Removed prototype Optymo GBFS bike-share (`velo`) and car-share (`gbfs_car`) integrations, `ImportGbfs`, `car_parks`, and static transitive-closure matrices to keep the platform focused, reliable, and maintainable around **urban buses, TER trains, and personal cars/carpools**.

---

## 6. API Endpoints Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/bootstrap` | Returns bounding box, places, stops, and GTFS feed validity metadata |
| `POST` | `/api/plan` | Validates request and dispatches queued `PlanningRun` (`202 Accepted`) |
| `GET` | `/api/plan/{runId}/progress` | Returns live per-participant progress and final options (`no-store`) |
| `GET` | `/api/stops/search` | Accent-insensitive, coordinate-aware GTFS stop search |
| `POST` | `/api/share-plan` | Stores option, destination, and participants; returns 6-char code + `expires_at` |
| `GET` | `/api/share-plan/{code}` | Retrieves active shared plan (case-insensitive); purges & 404s if expired |

---

## 7. Testing & Quality Assurance

- **Test Suite:** PHPUnit 12 (`php artisan test --compact`) — **32 tests, 153 assertions passing**.
  - Covers GTFS normalization, heterogeneous fixtures, stop search, CSA forward/reverse routing, carpool pickup ordering & capacity, `arrive_by` cutoffs, and `SharePlanApiTest` (code generation, case-insensitive retrieval, 30-min expiry, pruning, validation).
- **Code Style:** Enforced with **Laravel Pint** (`vendor/bin/pint --dirty --format agent`).
- **Frontend Build:** Compiled with **Vite 8** (`npm run build`).

---

## 8. Suggested Presentation Slide Outline

1. **Title Slide:** Smart.Mobility — Multimodal Group Meeting Planner (Belfort & Montbéliard)
2. **The Problem:** Coordinating multi-origin groups across buses, trains, walking, and carpools.
3. **Solution Overview:** Interactive map, 2-option strategy (Convergence vs. Direct), and ephemeral code sharing.
4. **System Architecture:** Laravel 13, MySQL (`misc`), Queued Jobs, Leaflet.js, Tailwind CSS v4.
5. **Data Pipeline:** Multi-operator GTFS normalization (Optymo, évolitY, SNCF TER) & static hub catalog.
6. **Routing Engine:** Feed-qualified CSA (forward & reverse), Pareto/reachability hub ranking, and 2-opt carpool solver.
7. **Performance Engineering:** Streaming SQL & request-scoped datasets (10 participants in ~10s under 128 MB RAM).
8. **UX & Sharing:** Searchable stop selectors, driver-specific carpool assignment, EN/FR UI, and 30-minute share codes.
9. **Testing & Reliability:** 32 PHPUnit tests (153 assertions), Pint formatting, and automated pruning.
10. **Future Work:** Browser-level E2E smoke tests, further connection compaction, and production profiling.
