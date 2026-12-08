<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Flight Booking System — MySQL 8.0 Relational Database Management System. Normalized schema. Automated triggers. ACID transactions." width="100%">
</p>

<p align="center">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8.0-007BA7?style=flat-square&labelColor=050505&logo=mysql&logoColor=F8FAFC">
  <img alt="Normalization" src="https://img.shields.io/badge/Schema-3NF%20Normalized-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Triggers" src="https://img.shields.io/badge/Automation-SQL%20Triggers-8B5CF6?style=flat-square&labelColor=050505">
  <img alt="ACID" src="https://img.shields.io/badge/Transactions-COMMIT%20%2F%20ROLLBACK-FF2D75?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A normalized 3NF MySQL 8.0 relational database system for airline reservations, seat inventory triggers, and transactional integrity.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-relational-schema-triggers">Relational Schema & Triggers</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Manual or unnormalized airline booking records store duplicate passenger and flight attributes across disconnected logs, causing update anomalies, invalid seat counts, and conflicting reservations.

The core database engineering challenge is guaranteeing consistency across every booking:

**How do we eliminate redundancy, enforce valid seat counts, and keep bookings atomic?**

---

## ◆ The solution

The Flight Booking System (`airline_db`) models airline operations as a fully normalized (1NF -> 2NF -> 3NF) MySQL 8.0 relational schema with database-level automation:

- 5 core relational tables: `registration_info`, `flight_info`, `reservation_info`, `cancellation_info`, and `transaction_info`
- Strict constraints: `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` email/contact, `CHECK (seats >= 0)`, `CHECK (seats_booked > 0)`, `CHECK (amount > 0)`
- Automated `reduce_seats` trigger updating `flight_info.seats` after every new reservation
- Reusable SQL views (`customer_bookings`, `flight_summary`) and stored procedure (`GetCustomerBookings`)
- ACID transaction control via `COMMIT` and `ROLLBACK`
- Full ER model, 3NF proof, query outputs, and test summary documented in `flight.pdf`

```text
Customer Registration (registration_info)
       ↓
Flight Schedule & Seat Lookup (flight_info)
       ↓
Reservation Insert (reservation_info)
       ↓
Trigger Execution (reduce_seats)
       ↓
Payment & Cancellation Logs
       ↓
Analytical Views & Reports
```

Complete schema DDL, sample seed data (30 customers, 30 flights, reservations, transactions, cancellations), and verified MySQL CLI outputs are captured in [`flight.pdf`](./flight.pdf).

---

## ◆ How it works

<p align="center">
  <b>Model ER → Normalize 3NF → Enforce Keys → Automate Triggers → Query Views → Commit</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**3NF Schema Design**

Separates passengers (`registration_info`), flights (`flight_info`), bookings (`reservation_info`), payments, and cancellations with zero transitive dependencies.

</td>
<td width="33%" valign="top">

**Seat Inventory Trigger**

`reduce_seats` (`AFTER INSERT ON reservation_info`) automatically decrements `flight_info.seats` on every confirmed booking.

</td>
<td width="33%" valign="top">

**Constraint Enforcement**

Prevents negative seat counts, invalid quantities, and duplicate customer emails at the storage engine level.

</td>
</tr>
<tr>
<td valign="top">

**Analytical Views**

`customer_bookings` and `flight_summary` aggregate passenger flight assignments and route counts cleanly.

</td>
<td valign="top">

**Join & Subquery Reports**

Supports `INNER JOIN`, `LEFT JOIN`, `GROUP BY ... HAVING`, aggregate revenue (`SUM(amount)`), and unbooked flight discovery.

</td>
<td valign="top">

**ACID Transactions**

Uses explicit `COMMIT` and `ROLLBACK` boundaries so partial failures never corrupt seat counts or payment records.

</td>
</tr>
</table>

---

## ◆ Relational Schema & Triggers

All business invariants live directly inside `airline_db` through constraints, views, stored procedures, and triggers:

- `registration_info`: `customer_id` PK, `email` UNIQUE, `contact_no` NOT NULL, `country` DEFAULT `'India'`.
- `flight_info`: `flight_num` PK, route (`origin`, `destination`), schedule (`departure_time`, `arrival_time`), `seats INT CHECK (seats >= 0)`.
- `reservation_info` & `cancellation_info`: FK references to both `registration_info` and `flight_info`.
- `transaction_info`: `transaction_id` PK, `card_type`, `amount DECIMAL(10,2) CHECK (amount > 0)`.

```text
CREATE TRIGGER reduce_seats
AFTER INSERT ON reservation_info
FOR EACH ROW
BEGIN
  UPDATE flight_info
  SET seats = seats - NEW.seats_booked
  WHERE flight_num = NEW.flight_num;
END;
```

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/schema-erd.svg" alt="5-Table Normalized Schema" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/triggers-transactions.svg" alt="Triggers, Views & ACID" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Flight Booking System Workflow" width="100%">
</p>

Every reservation passes domain checks, triggers automatic seat updates, and preserves transactional integrity across linked tables.

---

## ◆ Why Flight Booking System

Application code alone cannot guarantee data consistency if the underlying tables allow orphaned foreign keys or negative seat balances.

Flight Booking System enforces integrity where data lives—inside the MySQL relational schema.

**One normalized schema. Automated seat math. Zero booking anomalies.**

---

## ◆ Product

### Core Tables (`airline_db`)

`registration_info`, `flight_info`, `reservation_info`, `cancellation_info`, and `transaction_info` with PK/FK/CHECK/UNIQUE rules.

### Triggers, Views & Procedures

`reduce_seats` trigger, `customer_bookings` & `flight_summary` views, and `GetCustomerBookings` stored procedure.

### Complete Project Report (`flight.pdf`)

31-page academic DBMS documentation covering ER diagrams, 1NF–3NF normalization, DDL/DML SQL statements, and MySQL 8.0 CLI screenshots.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Database Engine | MySQL 8.0 (`airline_db`) |
| Data Modeling | Entity-Relationship (ER) Modeling, 1NF / 2NF / 3NF Normalization |
| SQL Features | DDL, DML, INNER/LEFT JOINs, Subqueries, Views, Triggers, Stored Procedures |
| Integrity & Safety | PRIMARY/FOREIGN KEY, CHECK, UNIQUE, COMMIT / ROLLBACK Transactions |
| Documentation | Complete Project Report & MySQL CLI Outputs (`flight.pdf`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Flight Booking System System Architecture" width="100%">
</p>

- Foreign keys bind `reservation_info`, `cancellation_info`, and `transaction_info` to valid parent records.
- All 10 verification test cases—from table creation and triggers to `ROLLBACK` and views—are documented as passing in [`flight.pdf`](./flight.pdf).

---

## ◆ Local Setup & Usage

```bash
git clone https://github.com/pothireddybhavyasri/Flight-booking-system.git
cd Flight-booking-system
# Open flight.pdf for full DDL, sample INSERTs, triggers, views, and CLI outputs
mysql -u root -p -e "CREATE DATABASE airline_db; USE airline_db;"
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/Flight-booking-system**](https://github.com/pothireddybhavyasri/Flight-booking-system)

---

## ◆ Built with purpose

> **Reliable reservation systems begin with disciplined relational design—where constraints, triggers, and transactions protect every seat.**

**One normalized schema. Automated triggers. Consistent reservations.**
