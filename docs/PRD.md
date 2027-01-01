**Document Version:** 0.1  
**Project Name:** MedCeb — Medical Cebu  
**Product Type:** Healthcare Clinic Management and Appointment Platform  
**Initial Market:** Cebu, Philippines  
**Project Status:** Planning and Discovery  
**Prepared By:** MedCeb Development Team

---

## 1. Product Overview

MedCeb is a web-based healthcare platform designed to connect patients, doctors, and healthcare clinics through one accessible digital system.

The platform will initially be developed for one pilot clinic in Cebu, with an architecture designed to support multiple independent clinics in the future.

MedCeb aims to help clinics establish an online presence, manage doctor information, publish schedules, and handle appointment requests.

## 2. Problem Statement

Many clinics still rely heavily on phone calls, text messages, and social media to communicate with patients and manage appointment requests.

This can lead to:

- Repeated inquiries about clinic schedules and services.
- Difficulty finding reliable doctor information.
- Time-consuming appointment coordination.
- Disorganized appointment requests.
- Limited online accessibility for patients.

MedCeb aims to reduce these difficulties through a centralized online platform.

## 3. Product Vision

To build an accessible and reliable healthcare platform that makes it easier for patients to find healthcare providers and for clinics to manage their online services.

Long-term vision: Expand MedCeb into a multi-clinic SaaS platform that can serve different medical specialties and healthcare providers.

## 4. Target Users

### 4.1 Patients
- Browse available clinics.
- View doctor profiles and specialties.
- Check clinic schedules.
- Submit appointment requests.
- Read clinic announcements and information.

### 4.2 Clinic Staff
- Manage appointment requests.
- Update clinic information.
- Manage doctor schedules.
- Publish announcements.

### 4.3 Doctors
- View their assigned appointment requests.
- Manage or review their professional profiles.
- View their schedules.

### 4.4 Platform Administrator
- Manage registered clinics.
- Manage platform-level accounts.
- Monitor platform operations.

## 5. Core Features — Initial Release

### 5.1 Public Clinic Website
- Clinic homepage.
- Clinic information.
- List of doctors.
- Medical specialties and services.
- Contact information.
- Announcements and FAQs.

### 5.2 Doctor Management
- Add and update doctor profiles.
- Display professional credentials.
- Display specialties and areas of practice.
- Display clinic schedules.

### 5.3 Appointment Request System
- Patient appointment request form.
- Select preferred doctor.
- Select preferred appointment date.
- Staff review of submitted requests.
- Appointment status tracking.

**Important:** Submitting a request does not automatically confirm an appointment. Clinic staff must review and confirm it.

### 5.4 Staff Dashboard
- View appointment requests.
- Review patient-submitted information.
- Update appointment statuses.
- Manage clinic information and schedules.

### 5.5 Role-Based Access
- Patients: public browsing and appointment requests.
- Staff: manage clinic operations.
- Doctors: access their permitted information.
- Platform administrators: manage platform-level operations.

## 6. Future Features

The following features are outside the initial release:

- SMS appointment reminders.
- Online consultations.
- Online payments.
- Patient accounts and portals.
- Clinic subscription and billing.
- Multiple clinic branches.
- Advanced reports and analytics.

These features may be considered in future versions.

## 7. Non-Functional Requirements

### 7.1 Usability
- Simple and understandable navigation.
- Mobile-friendly interface.
- Readable text and accessible controls.
- Suitable for users with different levels of technical experience.

### 7.2 Security
- Secure authentication.
- Role-based authorization.
- Clinic data separation.
- Server-side input validation.
- Secure password storage.
- Protection against common web vulnerabilities.

### 7.3 Performance
- Reasonable page loading times.
- Efficient database queries.
- Responsive user interface.

### 7.4 Maintainability
- Organized and understandable code.
- Reusable components where appropriate.
- Clear project documentation.
- Automated tests for important functionality.

### 7.5 Scalability
- Architecture prepared for multiple clinics.
- Ability to add specialties and healthcare providers.
- Database design that supports future expansion.

## 8. Initial Technology Stack

| Area | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python and Flask |
| Initial Database | SQLite |
| Future Database | PostgreSQL |
| Version Control | Git and GitHub |
| Development Environment | Visual Studio Code |

## 9. Privacy and Data Protection

MedCeb may process personal information submitted through appointment requests.

The system must be designed with appropriate privacy and security safeguards and assessed against applicable Philippine data protection requirements.

Initial development should use fictional test data only.

The platform should collect only information necessary for the intended appointment workflow.

## 10. Initial Project Scope

### Included
- Public clinic website.
- Doctor profiles.
- Specialty and service information.
- Clinic schedules.
- Appointment request form.
- Staff dashboard.
- Basic doctor-specific access.
- Foundation for multiple clinics.

### Excluded
- Electronic medical records.
- Diagnosis and treatment management.
- Prescription management.
- Telemedicine.
- Insurance claims.
- Online payments.
- Automated medical decision-making.

## 11. Success Criteria

The initial release will be considered successful when:

1. Patients can access the clinic website on desktop and mobile.
2. Patients can view doctor profiles and clinic information.
3. Patients can submit appointment requests.
4. Staff can review and update appointment requests.
5. Doctors can access only the information permitted to their role.
6. Clinic data is separated from other clinics.
7. The application passes its essential functional and security tests.

## 12. Assumptions and Open Questions

The following are planning assumptions that must be validated with the pilot clinic:

- The first customer will be a clinic in Cebu.
- The clinic will have multiple doctors.
- Clinic staff will review appointment requests.
- The clinic will manage its own information.
- Patient accounts are not required for the first release.

Questions requiring confirmation:

- What is the actual pilot clinic's workflow?
- Who will be responsible for managing the platform?
- What information must an appointment request collect?
- What are the clinic's privacy and data-retention requirements?
- What is the pilot clinic's budget and expected launch date?

---

**End of Document — MedCeb PRD v0.1**