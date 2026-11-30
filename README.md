# Security Incident Management System

A MySQL-based database project designed to store, manage, and track security incidents generated from suspicious login activities. The system maintains login-event records, manages security incidents, tracks targeted usernames, and identifies suspicious IP addresses.

## Project Overview

Security Incident Management System is a database management project that helps organize and monitor suspicious login activities. It stores login attempts, maintains incident records, tracks the IP addresses associated with security incidents, and manages incident severity and status.

The project uses MySQL to maintain structured data and demonstrates how SQL concepts can be applied to a security monitoring system.

## Objectives

- Store and manage login activity records.
- Maintain security incident information.
- Identify and track suspicious IP addresses.
- Record usernames targeted during suspicious login attempts.
- Monitor incident severity, risk scores, and status.
- Maintain relationships between login events and security incidents.

## Key Features

- **Login Event Management:** Stores successful and failed login attempts.
- **Incident Management:** Maintains incident types, severity levels, risk scores, and status.
- **Suspicious IP Tracking:** Records IP addresses associated with suspicious activities.
- **Target Username Tracking:** Stores usernames targeted during security incidents, including unknown usernames.
- **Event Mapping:** Links login events with their corresponding incidents.
- **Database Automation:** Uses stored procedures and triggers for selected operations.
- **Data Integrity:** Uses primary keys, foreign keys, constraints, and indexes.

## Technology Stack

- **Database:** MySQL 8.x
- **Query Language:** SQL
- **Tools:** MySQL Command Line Client, MySQL Workbench, VS Code

## Database Design

The project contains seven tables:

| Table Name         | Description                                           |
| ------------------ | ----------------------------------------------------- |
| `accounts`         | Stores registered user account details.               |
| `ip_addresses`     | Stores source IP addresses and location information.  |
| `login_events`     | Stores login attempts and event classifications.      |
| `incidents`        | Stores security incident details and severity levels. |
| `incident_events`  | Connects incidents with related login events.         |
| `incident_targets` | Stores usernames targeted by incidents.               |
| `suspicious_ips`   | Maintains records of flagged IP addresses.            |

## Entity Relationships

- One IP address can generate multiple login events.
- One IP address can be associated with multiple incidents.
- One incident can be associated with multiple login events.
- One login event can be linked to multiple incidents.
- One incident can target multiple usernames.
- One IP address can have zero or one suspicious IP record.

## SQL Concepts Implemented

This project covers the following MySQL concepts:

1. Database and Table Creation
2. Primary Keys and Foreign Keys
3. Constraints and Indexes
4. INSERT, UPDATE, and DELETE Operations
5. SELECT Queries
6. Aggregate Functions and GROUP BY
7. Joins
8. Subqueries
9. Views
10. Stored Procedures
11. Triggers
12. Transactions (COMMIT and ROLLBACK)

## Project Structure

```text
SecurityIncidentManagement/
│
├── README.md
│
├── SecurityIncidentManagement_Full_Project.sql
│
└── documentation/
    ├── requirement_analysis.md
    └── er_diagram.md
```

## How to Run the Project

### Prerequisites

- MySQL Server 8.x
- MySQL Command Line Client or MySQL Workbench
- VS Code (optional)

### Step 1: Clone the Repository

```bash
git clone https://github.com/vinita31-tungala/SecurityIncidentManagement.git
```

### Step 2: Open the Project

Navigate to the downloaded project folder.

### Step 3: Execute the SQL Script

Open MySQL Command Line Client and execute:

```sql
SOURCE C:/path/to/SecurityIncidentManagement_Full_Project.sql;
```

Alternatively, open the SQL file in MySQL Workbench and execute the script.

### Step 4: Verify the Database

```sql
USE SecurityIncidentDB;

SHOW TABLES;
```

To view the stored records:

```sql
SELECT * FROM accounts;
SELECT * FROM ip_addresses;
SELECT * FROM login_events;
SELECT * FROM incidents;
SELECT * FROM incident_events;
SELECT * FROM incident_targets;
SELECT * FROM suspicious_ips;
```

## Sample Data

The project includes sample records for:

- Registered user accounts
- Source IP addresses
- Successful and failed login attempts
- Security incidents
- Targeted usernames
- Suspicious IP addresses

The sample data demonstrates how login activities can be organized and associated with security incidents.

**Note:** The sample IP addresses belong to documentation/test ranges and do not represent real attackers.

## Future Enhancements

- Integrate the MySQL database with the Python Real-Time Log Monitoring and Incident Detection Engine.
- Replace CSV-based storage with MySQL database storage.
- Develop a Flask or FastAPI backend.
- Implement user authentication and role-based access control.
- Create interactive security dashboards using Power BI.
- Improve incident tracking and automated alert management.

## Author

**Vinita Tungala**

---

**Project:** Security Incident Management System
**Domain:** Database Management and Cybersecurity
**Database:** MySQL
