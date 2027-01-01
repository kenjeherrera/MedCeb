# MedCeb — Database Design

**Version:** 0.1  
**Status:** Initial Draft  
**Database:** SQLite (MVP), PostgreSQL (future production)

## 1. Purpose

This document describes the proposed relational database structure for MedCeb.

The database must support multiple clinics, patients, doctors, clinic staff, appointment requests, and clinic-specific schedules.

## 2. Database Tables

### 2.1 users

Stores registered user accounts.

| Column | Purpose |
|---|---|
| id | Primary Key |
| full_name | User's full name |
| email | Unique email address |
| mobile_number | Contact number |
| password_hash | Secure password hash |
| created_at | Account creation timestamp |
| updated_at | Last update timestamp |

### 2.2 clinics

Stores registered clinic information.

| Column | Purpose |
|---|---|
| id | Primary Key |
| clinic_name | Clinic name |
| address | Clinic address |
| contact_number | Clinic contact number |
| email | Clinic email |
| description | Clinic description |
| is_active | Clinic availability |
| created_at | Creation timestamp |

### 2.3 doctors

Stores doctor profile information and connects each profile to a user account.

| Column | Purpose |
|---|---|
| id | Primary Key |
| user_id | Foreign Key referencing users.id |
| specialization | Medical specialty |
| professional_bio | Doctor introduction |
| license_number | Professional identification, subject to validation |
| created_at | Creation timestamp |

### 2.4 clinic_doctors

Connects doctors to clinics.

| Column | Purpose |
|---|---|
| id | Primary Key |
| clinic_id | Foreign Key referencing clinics.id |
| doctor_id | Foreign Key referencing doctors.id |
| is_active | Whether the association is active |

A doctor can work at multiple clinics. A clinic can have multiple doctors.

The clinic_id and doctor_id combination must be unique.

### 2.5 clinic_memberships

Connects users to clinics and defines their clinic-specific permissions.

| Column | Purpose |
|---|---|
| id | Primary Key |
| user_id | Foreign Key referencing users.id |
| clinic_id | Foreign Key referencing clinics.id |
| role | Clinic-specific role |
| is_active | Membership status |
| created_at | Membership creation timestamp |

A user can belong to multiple clinics.

Example roles: clinic_admin and secretary.

Memberships must be checked by the backend before allowing access to clinic information.

### 2.6 doctor_schedules

Stores doctor working schedules for each clinic.

| Column | Purpose |
|---|---|
| id | Primary Key |
| clinic_doctor_id | Foreign Key referencing clinic_doctors.id |
| day_of_week | Working day |
| start_time | Starting time |
| end_time | Ending time |
| is_active | Schedule availability |

### 2.7 appointments

Stores patient appointment requests.

| Column | Purpose |
|---|---|
| id | Primary Key |
| patient_id | Foreign Key referencing users.id |
| clinic_doctor_id | Foreign Key referencing clinic_doctors.id |
| preferred_date | Requested appointment date |
| preferred_time | Requested appointment time |
| status | Appointment status |
| created_at | Request creation timestamp |
| updated_at | Last update timestamp |

Initial statuses:
- Pending
- Confirmed
- Rejected
- Alternative Proposed

Appointment requests must be reviewed by authorized clinic staff.

### 2.8 announcements

Stores clinic announcements.

### 2.9 faqs

Stores frequently asked questions and answers for individual clinics.

Both tables will reference clinics.id.

## 3. Database Relationships

- One user can submit multiple appointments.
- One user can have a doctor profile.
- One doctor can work at multiple clinics.
- One clinic can have multiple doctors.
- One user can have memberships at multiple clinics.
- One clinic can have multiple staff members.
- One doctor-clinic association can have multiple schedules.
- One patient can submit multiple appointment requests.

## 4. Security and Data Protection

- Passwords must never be stored as plain text.
- Backend authorization must verify clinic membership.
- Clinic-owned records must be protected from unauthorized access.
- Patient information must only be accessible to authorized users.
- Database operations must use appropriate validation and constraints.
- Only fictional data will be used during development.

## 5. Important Business Rules

1. Patients must be registered before submitting appointment requests.
2. Appointment requests begin with Pending status.
3. Only authorized clinic staff can manage appointments belonging to their clinic.
4. Doctors can access only appointments they are authorized to view.
5. Doctors may work at multiple clinics.
6. Staff may belong to multiple clinics.
7. Deactivating a doctor-clinic association must not silently change historical appointments.
8. Clinic memberships must be independently managed.

## 6. Future Improvements

- Appointment cancellation and rescheduling.
- Appointment conflict prevention.
- Audit logs.
- More detailed role and permission management.
- Database migrations.
- PostgreSQL deployment.
- Backup and recovery procedures.

**Note:** This is a preliminary database design. Relationships, constraints, privacy requirements, and actual clinic workflows must be reviewed before production implementation.