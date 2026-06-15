# Football Ticket Booking System - Database Design & SQL Queries

## 📋 Project Overview

This project implements a comprehensive **Football Ticket Booking System** database that manages users, football matches, and ticket reservations. It demonstrates core database design principles including **Entity Relationship Diagrams (ERD)**, **SQL query optimization**, and **real-world business logic** implementation.

## 📊 Database Design

### Entity Relationship Diagram (ERD)

The system uses three interconnected tables that model the complete ticket booking workflow:

```
┌─────────────────────────┐
│       Users             │
├─────────────────────────┤
│ PK: user_id (SERIAL)    │
│    full_name            │
│    email (UNIQUE)       │
│    role                 │
│    phone_number         │
└────────────┬────────────┘
             │ 1
             │
             │ (One User)
             │
             ├─────────────────────────────────────────┐
             │                                         │
             │ Many                              Many  │
             │                                         │
             ▼                                         ▼
    ┌─────────────────────────┐      ┌──────────────────────────────┐
    │     Bookings (FK)       │      │      Matches                 │
    ├─────────────────────────┤      ├──────────────────────────────┤
    │ PK: booking_id (SERIAL) │      │ PK: match_id (SERIAL)        │
    │ FK: user_id ─────┬──────┼──────┤ (References Users)           │
    │ FK: match_id ────┼──────┼──────┤                              │
    │    seat_number   │      │      │ (References Matches)         │
    │    payment_status│      │      │    fixture                   │
    │    total_cost    │      │      │    tournament_category       │
    └─────────────────────────┘      │    base_ticket_price         │
                                      │    match_status              │
                                      └──────────────────────────────┘
```

### Relationship Summary

| Relationship           | Type           | Description                                                           |
| ---------------------- | -------------- | --------------------------------------------------------------------- |
| **Users → Bookings**   | 1-to-Many      | One user can make multiple ticket bookings                            |
| **Matches → Bookings** | 1-to-Many      | One match can have many booking records                               |
| **Bookings Entry**     | Logical 1-to-1 | Each booking row represents one user's booking for one specific match |

---

## 📋 Schema Architecture

### 1. Users Table

Tracks all administrative staff and customers on the platform.

| Field            | Type        | Constraints                                 | Purpose                         |
| ---------------- | ----------- | ------------------------------------------- | ------------------------------- |
| **user_id**      | SERIAL      | PRIMARY KEY                                 | Unique identifier for each user |
| **full_name**    | VARCHAR(50) | NOT NULL                                    | First and last name             |
| **email**        | VARCHAR(50) | UNIQUE, NOT NULL                            | Login credentials & contact     |
| **role**         | VARCHAR(20) | CHECK IN ('Football Fan', 'Ticket Manager') | Access control                  |
| **phone_number** | VARCHAR(20) | NULLABLE                                    | Optional contact number         |

**Sample Data:**

```
user_id | full_name      | email              | role           | phone_number
--------|----------------|--------------------|----------------|----------------
1       | Tanvir Rahman  | tanvir@mail.com    | Football Fan   | +8801711111111
2       | Asif Haque     | asif@mail.com      | Football Fan   | +8801722222222
3       | Sajjad Rahman  | sajjad@mail.com    | Ticket Manager | +8801733333333
4       | Jannat Ara     | jannat@mail.com    | Football Fan   | NULL
```

### 2. Matches Table

Catalogs tournament events, stadium logistics, and baseline ticket pricing.

| Field                   | Type          | Constraints                                                     | Purpose                                            |
| ----------------------- | ------------- | --------------------------------------------------------------- | -------------------------------------------------- |
| **match_id**            | SERIAL        | PRIMARY KEY                                                     | Unique identifier for each match                   |
| **fixture**             | VARCHAR(50)   | NOT NULL                                                        | Teams competing (e.g., "Real Madrid vs Barcelona") |
| **tournament_category** | VARCHAR(50)   | NOT NULL                                                        | League/Cup (e.g., "Champions League")              |
| **base_ticket_price**   | DECIMAL(10,2) | CHECK (≥0), NOT NULL                                            | Standard seat price                                |
| **match_status**        | VARCHAR(20)   | CHECK IN ('Available', 'Selling Fast', 'Sold Out', 'Postponed') | Ticket availability                                |

**Sample Data:**

```
match_id | fixture                  | tournament_category | base_ticket_price | match_status
---------|--------------------------|---------------------|--------------------|---------------
101      | Real Madrid vs Barcelona | Champions League    | 150.00             | Available
102      | Man City vs Liverpool    | Premier League      | 120.00             | Selling Fast
103      | Bayern Munich vs PSG     | Champions League    | 130.00             | Available
104      | AC Milan vs Inter Milan  | Serie A             | 90.00              | Sold Out
105      | Juventus vs Roma         | Serie A             | 80.00              | Available
```

### 3. Bookings Table

Transactional records linking users to their matched ticket purchases.

| Field              | Type          | Constraints                                                | Purpose                               |
| ------------------ | ------------- | ---------------------------------------------------------- | ------------------------------------- |
| **booking_id**     | SERIAL        | PRIMARY KEY                                                | Unique transaction identifier         |
| **user_id**        | INT           | FOREIGN KEY → Users                                        | Links to purchasing user              |
| **match_id**       | INT           | FOREIGN KEY → Matches                                      | Links to specific match               |
| **seat_number**    | VARCHAR(10)   | NULLABLE                                                   | Allocated stadium seat (e.g., "A-12") |
| **payment_status** | VARCHAR(20)   | CHECK IN ('Pending', 'Confirmed', 'Cancelled', 'Refunded') | Payment state                         |
| **total_cost**     | DECIMAL(10,2) | NOT NULL                                                   | Final invoice amount                  |

**Sample Data:**

```
booking_id | user_id | match_id | seat_number | payment_status | total_cost
-----------|---------|----------|-------------|----------------|----------
501        | 1       | 101      | A-12        | Confirmed      | 150.00
502        | 1       | 102      | B-04        | Confirmed      | 120.00
503        | 2       | 101      | A-13        | Confirmed      | 150.00
504        | 2       | 101      | NULL        | NULL           | 150.00
505        | 3       | 102      | C-20        | Pending        | 120.00
```

---

## 🚀 Getting Started

### 1. Database Setup

```bash
# Open your SQL client (PostgreSQL, MySQL, etc.)
# Copy contents of QUERY.sql and execute
```

### 2. Verify Table Creation

```sql
-- Check if tables exist
\dt  -- PostgreSQL
SHOW TABLES;  -- MySQL
```

### 3. Insert Sample Data

```sql
-- Sample data is provided in QUERY.sql template
-- Replace with actual INSERT statements
```

### 4. Run Queries

```sql
-- Execute each query from QUERY.sql file
-- Compare results with expected output
```

---

## 📊 Key Concepts Summary

| Concept               | Purpose                     | Example                                    |
| --------------------- | --------------------------- | ------------------------------------------ |
| **Primary Key**       | Unique row identifier       | `user_id SERIAL PRIMARY KEY`               |
| **Foreign Key**       | Reference integrity         | `user_id INT REFERENCES Users(user_id)`    |
| **CHECK Constraint**  | Validate data values        | `CHECK(base_ticket_price >= 0)`            |
| **UNIQUE Constraint** | Prevent duplicate values    | `email VARCHAR(50) UNIQUE`                 |
| **INNER JOIN**        | Common records only         | Records present in both tables             |
| **LEFT JOIN**         | Keep all left table records | Include unmatched right table rows as NULL |
| **COALESCE**          | Provide default for NULL    | `COALESCE(payment_status, 'Pending')`      |
| **Subquery**          | Nested query logic          | `WHERE total_cost > (SELECT AVG(...))`     |

---

## 👨‍💻 Author

## SAMIBYTE
