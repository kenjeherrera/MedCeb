# MedCeb — Software Requirements Specification (SRS)

**Document Version:** 0.1  
**Project:** MedCeb — Medical Cebu  
**Product:** Multi-Clinic Healthcare Platform  
**Initial Market:** Cebu, Philippines  
**Status:** Draft — Requirements to be validated

---

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements of MedCeb.

It describes how the system should behave, the features it must provide, the permissions assigned to different users, and the conditions required for successful operation.

### 1.2 Product Scope

MedCeb will initially support one pilot clinic while preparing the application architecture for multiple independent clinics.

The initial version will provide:

- Public clinic information.
- Doctor profiles.
- Medical specialties and services.
- Doctor schedules.
- Appointment requests.
- Staff dashboard.
- Role-based access control.

### 1.3 Intended Users

- Patients
- Clinic staff
- Doctors
- Platform administrators

---

## 2. System Overview

MedCeb will be a web-based application accessible through modern desktop and mobile browsers.

The application will consist of:

1. Frontend — displays the website and user interface.
2. Backend — processes requests and applies business rules.
3. Database — stores clinic, user, doctor, schedule, and appointment information.

The backend must enforce access permissions. Hiding a button in the frontend does not count as security.

---

## 3. User Roles and Permissions

### 3.1 Patient

Patients can:

- View public clinic information.
- Browse doctor profiles.
- View available published schedules.
- Submit appointment requests.
- Receive instructions about contacting the clinic.

Patients cannot access staff dashboards or private clinic records.

### 3.2 Clinic Staff

Clinic staff can:

- Log in securely.
- View appointment requests belonging to their assigned clinic.
- Review appointment details.
- Confirm or reject requests.
- Propose alternative appointment dates.
- Manage permitted clinic information.
- Manage doctor schedules, subject to their assigned permissions.

### 3.3 Doctor

Doctors can:

- Log in securely.
- View their own assigned schedules.
- View appointment requests assigned to them.
- Access permitted appointment information.
- Review and update their own professional profile, if authorized.

Doctors must not automatically have access to other doctors' private information.

### 3.4 Platform Administrator

Platform administrators can:

- Manage clinic registrations.
- Manage platform-level accounts.
- Activate or deactivate clinic accounts.
- Manage platform configuration.

Platform administrators should not automatically access patient information unless an authorized operational purpose and appropriate controls exist.

---

## 4. Functional Requirements

### FR-001: Public Clinic Website

The system shall display the clinic's:

- Name and description.
- Address and contact information.
- Medical services.
- Announcements.
- Operating hours.

**Acceptance criteria:** A visitor can access the public clinic website without logging in.

### FR-002: Doctor Profiles

The system shall allow authorized clinic staff to create, update, and manage doctor profiles.

A profile may include:

- Full name.
- Professional credentials.
- Specialty.
- Areas of practice.
- Professional photograph.
- Clinic schedule.

**Acceptance criteria:** Visitors can view published doctor profiles, while authorized staff can manage them.

### FR-003: Specialty and Service Management

The system shall allow authorized staff to manage clinic specialties and services.

**Acceptance criteria:** Published services are visible on the public clinic website.

### FR-004: Doctor Schedule Management

The system shall allow authorized users to create and update doctor schedules.

The system should prevent invalid schedule entries and conflicting appointments according to clinic-defined scheduling rules.

**Acceptance criteria:** Visitors can view published schedules, and unauthorized users cannot modify them.

### FR-005: Appointment Request Submission

The system shall provide an appointment request form.

Initial proposed fields:

- Patient name.
- Mobile number.
- Preferred doctor.
- Preferred appointment date.
- New or existing patient status.

The system shall:

- Validate required fields.
- Validate submitted data on the server.
- Save valid requests.
- Assign a pending status.
- Display a submission acknowledgement.

**Acceptance criteria:** A valid submission is saved and receives a pending status. Invalid submissions are rejected with understandable error messages.

### FR-006: Appointment Request Management

The system shall allow authorized clinic staff to:

- View appointment requests.
- Review request details.
- Confirm requests.
- Reject requests.
- Propose alternative dates.
- Update appointment statuses.

**Acceptance criteria:** Staff can manage requests belonging to their clinic only.

### FR-007: User Authentication

The system shall provide secure login for authorized staff, doctors, and platform administrators.

The system shall:

- Verify user credentials.
- Store passwords securely using password hashing.
- Restrict access to protected pages.
- Provide a secure logout process.

**Acceptance criteria:** Unauthorized visitors cannot access protected dashboards.

### FR-008: Role-Based Access Control

The system shall enforce permissions based on user roles and clinic membership.

**Acceptance criteria:** Users cannot access or modify resources outside their authorized permissions, even by manually changing a URL or sending a request directly to the backend.

### FR-009: Clinic Data Separation

The system shall associate clinic-owned records with the appropriate clinic.

Examples include:

- Doctors.
- Schedules.
- Appointment requests.
- Announcements.
- Clinic information.

**Acceptance criteria:** Users belonging to one clinic cannot access another clinic's restricted records.

### FR-010: Announcements and FAQs

The system shall allow authorized clinic staff to publish, edit, and remove announcements and frequently asked questions.

**Acceptance criteria:** Visitors can view published announcements and FAQs.

---

## 5. Business Rules

### BR-001: Appointment Requests

Submitting a request does not automatically confirm an appointment.

### BR-002: Appointment Status

Proposed statuses:

- Pending
- Confirmed
- Rejected
- Alternative Proposed
- Cancelled

### BR-003: Clinic Ownership

Every clinic-owned record must be associated with the appropriate clinic.

### BR-004: Doctor Access

Doctors may access only the information authorized for their account and clinic membership.

### BR-005: Staff Permissions

Staff permissions must be limited to their assigned responsibilities.

### BR-006: Data Validation

Important validation must happen on the backend, even if frontend validation is also implemented.

---

## 6. Non-Functional Requirements

### NFR-001: Usability

The interface must be understandable, consistent, and easy to navigate.

### NFR-002: Responsiveness

The application must work on mobile phones, tablets, and desktop screens.

### NFR-003: Security

The application must use secure authentication, authorization, input validation, and appropriate protection against common web attacks.

### NFR-004: Privacy

The application must follow applicable Philippine data protection requirements.

Only necessary information should be collected, and access must be restricted to authorized users.

### NFR-005: Performance

Common website pages should load efficiently under the expected initial clinic workload.

### NFR-006: Maintainability

The codebase must be organized, documented, and testable.

### NFR-007: Reliability

The application should handle invalid input and unexpected errors without exposing sensitive technical information.

### NFR-008: Accessibility

The interface should support readable text, keyboard navigation, clear labels, and appropriate color contrast.

---

## 7. Error Handling

The system must handle situations such as:

- Missing required form fields.
- Invalid mobile number formats.
- Invalid appointment dates.
- Unauthorized access attempts.
- Database connection failures.
- Duplicate or conflicting appointment requests.

Users should receive understandable messages without seeing sensitive server or database details.

---

## 8. Initial Data Requirements

The initial system is expected to manage the following information:

1. Clinics
2. Users
3. Clinic memberships
4. Doctors
5. Medical specialties
6. Doctor schedules
7. Appointment requests
8. Announcements
9. Frequently asked questions

Detailed database relationships will be defined in the Database Design document.

---

## 9. External and Technical Constraints

- Frontend: HTML, CSS, JavaScript.
- Backend: Python and Flask.
- Initial database: SQLite.
- Future production database: PostgreSQL.
- Version control: Git and GitHub.
- Development must use fictional patient information.

---

## 10. Out of Scope

The first release will not include:

- Electronic medical records.
- Prescription management.
- Diagnosis or treatment recommendations.
- Telemedicine.
- Insurance claims.
- Online payments.
- Automated medical decision-making.

---

## 11. Requirement Validation

Before production development, the following must be confirmed with the pilot clinic:

- Actual appointment workflow.
- Required patient information.
- Doctor and staff permissions.
- Schedule and conflict-handling rules.
- Appointment cancellation and rescheduling rules.
- Privacy notice and consent requirements.
- Data retention and deletion policies.
- Backup and recovery requirements.

---

## 12. Document Status

This SRS is a preliminary specification based on the current MedCeb product direction.

Requirements must be reviewed and approved with the pilot clinic before they are treated as final.

**End of Document — MedCeb SRS v0.1**