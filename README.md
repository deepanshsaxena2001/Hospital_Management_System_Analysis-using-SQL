Hospital Management System (PostgreSQL)

A complete SQL-based Hospital Management System built using PostgreSQL. This project demonstrates database design, normalization, relationships, SQL querying, and healthcare data management using realistic datasets.

---

Project Overview

The system manages various hospital operations including:

- Patient Management
- Doctor Management
- Department Management
- Room & Ward Management
- Bed Allocation
- Appointment Scheduling
- Medical Records
- Surgery Records
- Staff Shift Management
- Revenue Tracking

The project is designed using relational database concepts with proper Primary Keys and Foreign Keys to maintain data integrity.

---

Technologies Used

- PostgreSQL
- SQL
- pgAdmin
- Python (Excel to CSV conversion)
- Microsoft Excel

---

Database Tables

| Table | Description |
|--------|-------------|
| Department | Hospital departments |
| Doctor | Doctor information |
| Nurse | Nurse information |
| Helpers | Hospital helper staff |
| Patients | Patient records |
| Room | Hospital rooms |
| Ward | Hospital wards |
| Bed | Bed details |
| Appointment | Patient appointments |
| MedicalRecord | Patient diagnosis & treatment |
| SurgeryRecord | Surgery information |
| StaffShift | Doctor/Nurse/Helper shifts |
| RoomRecords | Room admission history |
| BedRecords | Bed allocation history |

---

Database Relationships

- Department → Doctor
- Department → Nurse
- Department → Helpers
- Department → Room
- Department → Ward
- Ward → Bed
- Patient → Appointment
- Patient → Medical Record
- Patient → Surgery Record
- Patient → Room Record
- Patient → Bed Record
- Doctor → Appointment
- Doctor → Surgery
- Doctor → Medical Record

---

SQL Concepts Covered

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- Aggregate Functions
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- UNION
- Subqueries
- CASE Statements
- COALESCE
- Date Functions
- Foreign Keys
- Constraints
- Primary Keys

---

Analytical Queries

Examples include:

- Department-wise appointment statistics
- Doctor workload analysis
- Staff shift reports
- Surgery reports
- Bed occupancy analysis
- Room utilization
- Revenue reports
- Patient visit history
- Department performance
- Hospital resource utilization

---

Dataset

The project includes realistic hospital datasets in CSV format for all database tables along with the original Excel workbook.

Learning Outcomes

- Relational Database Design
- SQL Query Optimization
- Database Normalization
- Healthcare Data Modeling
- Reporting & Analytics
- Real-world PostgreSQL Project Development


**Deepansh Saxena**

If you found this project helpful, feel free to ⭐ the repository.
