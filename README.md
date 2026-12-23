# Relational Database Design

## Project Overview
This project involved designing and implementing a
relational database for a membership and class
registration management system based on a business case.

## Technologies
- MySQL
- MySQL Workbench
- SQL

## Objectives
- Design a relational database architecture
- Develop an entity-relationship diagram
- Establish primary and foreign key relationships
- Populate tables with sample data
- Develop SQL queries for business analysis

## Database Architecture
## Entity Relationship Diagram (ERD)

![Entity Relationship Diagram](ERD.png)

## Logical Data Model (LDM)

![Logical Data Model](LDM.png)

## Database Implementation

## Database Implementation

The physical database was implemented using MySQL
Workbench's Forward Engineering functionality.

- 18 relational database tables created
- 5 tables populated with sample data
- Primary and foreign key relationships established
- 5 SQL queries developed and executed for business analysis

### Sample Data

| Table | Records | Purpose |
|---|---:|---|
| MemberType | 4 | Membership categories, fees and discounts |
| Member | 5 | Member information |
| Course | 5 | Course offerings and pricing |
| Class | 5 | Scheduled classes |
| Registration | 5 | Member class registrations |

## SQL Queries and Business Analysis

The following queries were developed and executed in
MySQL Workbench to address business questions related
to pricing, course demand, member registrations and
class scheduling.

### Query 1: Promotional Pricing Analysis

**Business objective:** Calculate promotional course
fees after applying a hypothetical 10% discount to
all aerobics courses.

**SQL techniques:** Calculated fields, column aliases,
pattern matching and sorting.

```sql
SELECT Course_number,
       CourseName,
       Fee AS OriginalFee,
       Fee * 0.90 AS PromotionalFee
FROM Course
WHERE Course_number LIKE 'AER%'
ORDER BY Fee DESC;
```

**Results:**

| Course | Original Fee | Promotional Fee |
|---|---:|---:|
| Advanced Aerobics | $200 | $180 |
| Introduction to Aerobics | $120 | $108 |

**Business interpretation:** This query supports
promotional pricing decisions by calculating discounted
course fees without modifying the original pricing data.

---

### Query 2: Course Demand Analysis

**Business objective:** Identify courses that have
received at least two class registrations.

**SQL techniques:** Multiple INNER JOIN operations,
COUNT, GROUP BY, HAVING and ORDER BY.

```sql
SELECT c.Course_number,
       c.CourseName,
       COUNT(r.Registrationcode) AS TotalRegistrations
FROM Course c
INNER JOIN Class cl
    ON c.Course_number = cl.Course_Course_number
INNER JOIN Registration r
    ON cl.Referencenumber = r.Class_Referencenumber
GROUP BY c.Course_number, c.CourseName
HAVING COUNT(r.Registrationcode) >= 2
ORDER BY TotalRegistrations DESC, c.CourseName;
```

**Results:**

| Course | Total Registrations |
|---|---:|
| Introduction to Aerobics | 2 |
| Introduction to Yoga | 2 |

**Business interpretation:** Identifying courses with
higher registration volumes can support decisions
regarding course availability, scheduling and resource
allocation.

---

### Query 3: Member Registration and Scheduling

**Business objective:** Identify registered members,
their selected courses and scheduled start dates.

**SQL techniques:** Multi-table INNER JOIN operations,
table aliases and multi-column sorting.

```sql
SELECT m.Name,
       r.Registrationcode,
       cl.Course_Course_number,
       cl.Startdate
FROM Member m
INNER JOIN Registration r
    ON m.Member_ID = r.Member_Member_ID
INNER JOIN Class cl
    ON r.Class_Referencenumber = cl.Referencenumber
ORDER BY cl.Startdate, m.Name;
```

**Results:**

| Member | Registration | Course | Start Date |
|---|---|---|---|
| Emma Davis | 30002 | AER101 | 2026-09-07 |
| James Wilson | 30001 | AER101 | 2026-09-07 |
| Michael Brown | 30003 | AER301 | 2026-09-08 |
| Daniel Taylor | 30005 | YOG101 | 2026-09-09 |
| Sophia Miller | 30004 | YOG101 | 2026-09-09 |

**Business interpretation:** This query consolidates
membership, registration and scheduling information,
supporting operational coordination and communication
with registered members.

---

### Query 4: Above-Average Course Pricing

**Business objective:** Identify courses priced above
the average fee of all available courses.

**SQL techniques:** Nested subqueries, AVG aggregate
function, conditional filtering and sorting.

```sql
SELECT Course_number,
       CourseName,
       Fee
FROM Course
WHERE Fee > (
    SELECT AVG(Fee)
    FROM Course
)
ORDER BY Fee DESC;
```

**Results:**

Average course fee: $136

| Course | Fee |
|---|---:|
| Advanced Aerobics | $200 |
| Weight Training | $180 |

**Business interpretation:** Comparing course fees
against the overall average helps management evaluate
pricing structures and identify relatively high-priced
course offerings.

---

### Query 5: Registration Coverage Analysis

**Business objective:** Identify all scheduled classes,
including those that have not received registrations.

**SQL techniques:** INNER JOIN, LEFT OUTER JOIN,
NULL values and multi-column sorting.

```sql
SELECT c.CourseName,
       cl.Referencenumber,
       r.Registrationcode
FROM Course c
INNER JOIN Class cl
    ON c.Course_number = cl.Course_Course_number
LEFT OUTER JOIN Registration r
    ON cl.Referencenumber = r.Class_Referencenumber
ORDER BY c.CourseName,
         cl.Referencenumber,
         r.Registrationcode;
```

**Results:**

| Course | Class Reference | Registration |
|---|---|---|
| Advanced Aerobics | 10002 | 30003 |
| Introduction to Aerobics | 10001 | 30001 |
| Introduction to Aerobics | 10001 | 30002 |
| Introduction to Tai Chi | 10005 | NULL |
| Introduction to Yoga | 10003 | 30004 |
| Introduction to Yoga | 10003 | 30005 |
| Weight Training | 10004 | NULL |

**Business interpretation:** Using a LEFT OUTER JOIN
preserves classes without registrations, allowing
management to identify potential low-demand offerings
and evaluate scheduling or promotional strategies.

## Key Analytical Findings

Based on the sample dataset:

- 60% of scheduled classes received registrations.
- 40% of scheduled classes had no registrations.
- Introduction to Aerobics and Introduction to Yoga
  had the highest registration counts.
- The average course fee was $136.
- Advanced Aerobics and Weight Training were priced
  above the average course fee.

These findings demonstrate the application of SQL
to descriptive business analytics using a limited
academic sample dataset.

## Limitations and Future Improvements

- Extend sample data to all 18 tables.
- Populate referenced instructor and clerk records
  before inserting dependent records, allowing foreign
  key checks to remain enabled throughout implementation.
- Expand analytical capabilities using window functions,
  common table expressions and database views.
- Connect the database to an analytical dashboard
  using Tableau, Power BI or Python.

## Technical Skills Demonstrated
- Database normalization
- Relational database design
- Primary and foreign keys
- JOIN operations
- Aggregate functions
- GROUP BY and HAVING
- Nested queries and subqueries

## Academic Context
University of Delaware
MISY330 - Database Design
Fall 2026
