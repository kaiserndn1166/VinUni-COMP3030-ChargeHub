# ChargeHub | EV Charging Station Management System

**VinUniversity · COMP3030 · Databases and Database Systems**  
Final Group Project · Milestone 1 · Project proposal

## Overview

A driver needs a compatible charger from 09:00 to 10:00. Two drivers see the same free slot and click **Reserve** at the same time. How can the station confirm exactly one booking and still let another driver book at 10:00?

ChargeHub will use MySQL to coordinate reservations, charging sessions and payments across multiple stations. Drivers will be able to find available chargers and review their costs. Operators will be able to schedule maintenance, track usage and reconcile revenue with completed sessions.

The prototype will use synthetic records, simulated meter readings and mock payments. Live charger control, payment gateways and demand forecasting are outside the initial scope.

## Functional requirements

| ID | User | Planned capability |
| --- | --- | --- |
| FR01 | All users | Sign in and access features assigned to their role. |
| FR02 | Driver | Register vehicles and specify the connector type each vehicle uses. |
| FR03 | Driver | Search by location, connector type and time range. See the price per kWh before booking. |
| FR04 | Driver | Reserve an available charger, view upcoming bookings and cancel before the start time. |
| FR05 | Operator | Manage stations, chargers, operating status and pricing plans. |
| FR06 | Operator | Schedule maintenance and flag affected bookings for resolution when a charger fails. |
| FR07 | Driver | Start a session against a confirmed booking or use an available charger for a walk-in session with a specified end time. |
| FR08 | System | Record meter readings, calculate energy delivered and apply the rate captured at session start. |
| FR09 | Driver | Simulate payment, retry failed attempts and view receipts and past sessions. |
| FR10 | Driver | Leave one rating and an optional comment per completed session. |
| FR11 | Operator | Compare energy delivered, utilization and collected revenue by station and month. |

### Business rules and acceptance examples

- **Availability.** Each charger serves one vehicle at a time. Bookings use half-open intervals. A booking from 09:00 to 10:00 blocks a 09:30 start and permits a 10:00 start. Cancelled bookings release their slots.
- **Conflicts.** A booking, walk-in or maintenance request must check the same charger schedule. A walk-in cannot extend into a confirmed booking. A session linked to a reservation uses that reservation's slot.
- **Billing.** A meter change from 120.0 to 132.5 kWh at an illustrative rate of 3,000 VND/kWh yields **37,500 VND**. Later price changes must leave this charge unchanged.
- **Reporting.** A failed payment followed by a successful retry contributes only the successful amount to revenue. Utilization equals occupied charging minutes divided by available service minutes, excluding downtime. A station with zero service minutes reports utilization as unavailable.

## Non-functional requirements

| Area | Proposed acceptance criterion |
| --- | --- |
| Consistency | Lock the charger row in a MySQL transaction before checking conflicts and writing a booking. Two simultaneous requests for the same slot must yield exactly one confirmation. |
| Integrity | Enforce valid foreign keys, unique account emails, positive time intervals and nondecreasing meter readings. Allow at most one successful payment per session. |
| Access control | Hash passwords, parameterize SQL and restrict drivers to their own records. Operators may manage only their assigned stations. |
| Performance | Target a 95th percentile search time below two seconds over 100 local searches with 10,000 seeded reservations. Document the test environment. |
| Reproducibility | A teammate should be able to rebuild the demo database from versioned schema and seed scripts. Keep credentials outside Git. |

## Planned core entities

The first model assumes one connector per charger and one connector type per vehicle. Each operator account manages one or more stations.

| Entity | Purpose and key relationships |
| --- | --- |
| `Roles` | Defines driver and operator permissions. |
| `Users` | Stores account details and a role reference. |
| `Operators` | Links an operator profile to a unique user account. |
| `Vehicles` | Associates a driver with a vehicle and connector type. |
| `ConnectorTypes` | Provides a shared compatibility lookup for vehicles and chargers. |
| `ChargingStations` | Records location, service hours and responsible operator. |
| `Chargers` | Identifies a station's charging unit, connector, power rating and status. |
| `PricingPlans` | Stores station rates and their effective dates. |
| `Reservations` | Links a vehicle and charger to a time interval and booking status. |
| `ChargingSessions` | Records vehicle, charger, optional reservation, timestamps, readings, plan and applied rate. |
| `Payments` | Tracks each payment attempt, amount, timestamp and outcome for one session. |
| `MaintenanceRecords` | Records scheduled and actual downtime for a charger. |
| `Reviews` | Associates a unique completed session with a rating and comment. |

### Core booking and payment relationships

```mermaid
erDiagram
    USERS ||--o{ VEHICLES : owns
    CHARGING_STATIONS ||--o{ CHARGERS : contains
    CHARGERS ||--o{ MAINTENANCE_RECORDS : requires
    VEHICLES ||--o{ RESERVATIONS : has
    CHARGERS ||--o{ RESERVATIONS : receives
    RESERVATIONS o|--o| CHARGING_SESSIONS : precedes
    VEHICLES ||--o{ CHARGING_SESSIONS : uses
    CHARGERS ||--o{ CHARGING_SESSIONS : hosts
    CHARGING_SESSIONS ||--o{ PAYMENTS : has
    CHARGING_SESSIONS ||--o| REVIEWS : receives
```

## Proposed tech stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Database | MySQL 8.0, InnoDB | Constraints, transactions, indexes, views and analytical queries |
| Design | MySQL Workbench | ER modeling and query plan inspection |
| Backend | Python, Flask, MySQL Connector/Python | Request handling and parameterized SQL |
| Interface | HTML, CSS, JavaScript, Bootstrap 5, Chart.js | Booking forms and operator reports |
| Collaboration | Git, GitHub, Markdown | Version control, peer review and documentation |

## Team members and roles

Proposed allocation pending team registration. For a three-person team, the application developer will own the interface and all members will share testing.

| Member | Role | Primary responsibilities |
| --- | --- | --- |
| TBD | Project lead and database architect | Requirements, ERD, normalization and integration |
| TBD | Database developer | Schema, seed data, booking transactions and reports |
| TBD | Application developer | Flask routes, access control and database integration |
| TBD | Frontend and QA lead | Booking interface, dashboards, test cases and demo |

## Project timeline

Only the first deadline is confirmed. Later weeks are proposed planning targets relative to Milestone 1.

| Target | Planned work | Deliverable |
| --- | --- | --- |
| 13 December 2026, 23:59 | Register team, finalize scope and publish proposal | Public repository link for Canvas |
| Week 2 | Validate business rules and cardinalities | ERD and data dictionary |
| Week 3 | Map entities to relations and review dependencies | Normalized schema and 3NF justification |
| Week 4 | Implement constraints and generate synthetic data | Rebuildable MySQL database |
| Week 5 | Implement booking transactions and reporting queries | SQL tests, views and example results |
| Week 6 | Connect Flask to MySQL and build user workflows | Working reservation and billing demo |
| Week 7 | Test simultaneous bookings, payment retries and search performance | Test results and revised indexes |
| Week 8 | Review findings and rehearse the demonstration | Final report, presentation and demo |
