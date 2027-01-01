# MedCeb — System Architecture

**Document Version:** 0.1  
**Project:** MedCeb — Medical Cebu  
**Status:** Initial Architecture Proposal  
**Architecture Type:** Multi-Tenant Web Application

---

## 1. Introduction

### 1.1 Purpose

This document describes the proposed technical architecture of MedCeb.

It explains the system's main components, their responsibilities, communication flow, user access control, and multi-clinic structure.

This document will guide the development of the MedCeb MVP and its future evolution into a multi-clinic healthcare SaaS platform.

### 1.2 Product Overview

MedCeb is a web-based healthcare platform designed to help patients discover doctors, view clinic information, and request appointments.

It also provides clinics with tools to manage doctor profiles, schedules, appointment requests, announcements, and frequently asked questions.

The initial implementation will support a pilot clinic while preparing the architecture for multiple clinics.

---

## 2. Architecture Overview

MedCeb will use a three-layer web application architecture:

1. Presentation Layer — Frontend
2. Application Layer — Backend
3. Data Layer — Database

### 2.1 Presentation Layer (Frontend)

**Technologies:**
- HTML
- CSS
- JavaScript

**Responsibilities:**
- Display clinic information.
- Display doctor profiles and specialties.
- Display doctor schedules.
- Provide appointment request forms.
- Display appointment statuses.
- Provide dashboards for authorized clinic users.
- Communicate with the backend through HTTP requests.

The frontend is responsible for the user interface and user interaction.

It must not directly access the database.

### 2.2 Application Layer (Backend)

**Technologies:**
- Python
- Flask

**Responsibilities:**
- Process incoming requests.
- Validate submitted information.
- Authenticate users.
- Enforce user permissions.
- Enforce clinic-level data separation.
- Manage appointment requests.
- Manage doctors and schedules.
- Communicate with the database.
- Return appropriate responses to the frontend.

The backend is responsible for application logic and security enforcement.

### 2.3 Data Layer (Database)

**Initial Technology:** SQLite  
**Future Production Database:** PostgreSQL

**Responsibilities:**
- Store clinic information.
- Store user accounts.
- Store clinic memberships and roles.
- Store doctor profiles.
- Store specialties.
- Store doctor schedules.
- Store appointment requests.
- Store announcements and FAQs.

The database must maintain relationships and data integrity.

---

## 3. User Roles

### 3.1 Patient

Patients can:
- Browse clinics and doctors.
- View doctor profiles.
- View available schedules.
- Submit appointment requests.
- View their own appointment request statuses.

Patients cannot directly confirm or reject their own requests.

### 3.2 Doctor

Doctors can:
- View their own assigned appointments.
- View their clinic schedules.
- Manage permitted profile information.
- Access information only within their authorized clinic memberships.

Doctors may be associated with multiple clinics.

### 3.3 Clinic Staff

Authorized clinic staff can:
- Manage appointment requests for their assigned clinic.
- Confirm appointment requests.
- Reject appointment requests.
- Propose alternative schedules.
- Manage permitted doctor information.
- Manage announcements and FAQs.

### 3.4 Platform Administrator

Platform administrators can:
- Manage platform-level clinic accounts.
- Manage platform users and system configuration.
- Perform authorized administrative operations.

Platform administration must be separated from ordinary clinic-level access.

---

## 4. Multi-Tenant Architecture

MedCeb will use a multi-tenant architecture.

Each clinic represents an independent tenant.

Clinic information and operational records must be isolated from other clinics.

### 4.1 Clinic Data Separation

Each clinic-owned record must be associated with the appropriate clinic.

Examples:
- Appointment requests belong to a clinic.
- Clinic announcements belong to a clinic.
- Clinic schedules belong to a clinic.
- Clinic staff memberships belong to a clinic.

The backend must verify clinic membership and authorization before accessing or modifying clinic-owned records.

A user must never gain access simply by changing a URL, form field, or record ID.

### 4.2 User and Clinic Relationships

A user may have membership in one or more clinics, depending on their role.

A doctor may work with multiple clinics.

A separate membership or association table will connect users and clinics.

### 4.3 Doctor and Clinic Relationships

A doctor may be associated with multiple clinics.

Each clinic may have its own relationship with that doctor, including:
- Clinic-specific schedules.
- Clinic-specific appointment availability.
- Clinic-specific profile or service information, where needed.

A doctor working at one clinic must not automatically receive access to another clinic's records.

---

## 5. High-Level Application Flow

### 5.1 Patient Appointment Request

1. Patient opens the MedCeb website.
2. Patient selects a clinic and doctor.
3. Patient views the doctor's available schedule.
4. Patient submits an appointment request.
5. Frontend sends the request to the Flask backend.
6. Backend validates the submitted information.
7. Backend verifies the clinic and doctor relationship.
8. Backend saves the request in the database.
9. Backend returns a response to the frontend.
10. Authorized clinic staff reviews the request.

### 5.2 Appointment Management

Initial appointment statuses:

- Pending
- Confirmed
- Rejected
- Alternative Proposed

Only authorized clinic staff may confirm, reject, or propose an alternative schedule.

Status changes must be validated by the backend.

---

## 6. Security and Access Control

MedCeb must apply security controls throughout the application.

Initial security requirements:

- Passwords must be securely hashed.
- Authentication must be required for protected dashboards.
- Role-based access control must be enforced by the backend.
- Clinic membership must be verified before accessing tenant data.
- Doctors must only access their authorized appointments.
- Patients must only access their own appointment information.
- Input must be validated on the backend.
- Database queries must use safe parameterized operations or an ORM.
- Secrets and credentials must not be stored in source control.
- Sensitive information must not be exposed through error messages.

The frontend may hide unavailable actions for usability, but the backend must enforce all permissions.

---

## 7. Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Initial Database | SQLite |
| Future Database | PostgreSQL |
| Version Control | Git |
| Code Hosting | GitHub |
| Development Environment | Windows 11, VS Code |

The technology stack may evolve as the application grows.

---

## 8. Initial Project Structure

The proposed application structure:

```text
MedCeb/
│
├── backend/
│   └── app/
│       ├── models/
│       ├── routes/
│       ├── services/
│       ├── templates/
│       └── static/
│
├── database/
│
├── docs/
│
├── frontend/
│   ├── assets/
│   ├── pages/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── tests/
│
├── requirements.txt
└── README.md
```

This structure is a proposed direction. We will introduce folders and files gradually as the application requires them.

---

## 9. Out-of-Scope Features for the Initial MVP

The initial MVP will not include:

- Electronic medical records.
- Prescription management.
- Telemedicine.
- Online payments.
- Insurance claims.
- Automated medical decisions.
- Advanced analytics.
- Patient medical history management.

These features may be considered in future versions after appropriate requirements, privacy, and security assessments.

---

## 10. Privacy and Data Protection

MedCeb is intended for healthcare-related use.

The development process must consider the Philippine Data Privacy Act and applicable National Privacy Commission requirements.

Development and testing must use fictional data.

Before handling actual patient information, the responsible clinic and platform operator must establish appropriate privacy responsibilities, access policies, retention rules, security safeguards, and incident procedures.

---

## 11. Future Scalability

MedCeb should be designed to support:

- Multiple clinics.
- Multiple doctors per clinic.
- Doctors associated with multiple clinics.
- Multiple clinic staff members.
- Clinic-specific schedules and appointment workflows.
- Future subscription and billing functionality.
- Future notification integrations.

The initial MVP should remain simple while avoiding architectural decisions that unnecessarily prevent future expansion.

---

## 12. Open Architectural Questions

The following decisions require further validation:

1. Can a doctor have different profile information at different clinics?
2. Can clinic administrators invite and remove staff members?
3. Can one staff member belong to multiple clinics?
4. How should clinic ownership and administrator roles be transferred?
5. What happens when a doctor leaves a clinic?
6. How should appointment rescheduling and cancellation work?

These questions will be addressed during detailed requirements and database design.

---

**End of Document — MedCeb System Architecture v0.1**