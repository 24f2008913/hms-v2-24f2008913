# App Dev Project Report

## 1. Student Details
- Name: [Your Name]
- Roll Number: [Your Roll Number]
- Email: [Your Email]
- About Me: [1-2 lines about yourself and your interest in web applications / data-driven systems]

## 2. Project Details
- Project Title: Hospital Management System - V2
- Problem Statement:
  - To design and build a hospital management web application that allows Admins, Doctors, and Patients to manage appointments, treatments, doctor availability, patient history, medical documents, and reports in a single system.
- Approach:
  - The application was built with Flask as the backend framework and VueJS as the frontend UI.
  - The system uses role-based authentication for Admin, Doctor, and Patient users.
  - Admins can manage doctors, patients, appointments, and search records.
  - Doctors can manage availability, review appointments, and record treatments.
  - Patients can register, log in, search doctors by specialization and availability, book/reschedule/cancel appointments, upload documents, and export treatment history.
  - Background jobs using Celery and Redis handle daily reminders, monthly reports, and CSV export.

## 3. AI/LLM Declaration
- I used ChatGPT (GPT-5.4 mini) to assist in writing some documentation text, improving naming consistency, and generating a few code suggestions during development.
- The extent of AI/LLM usage was limited and supportive.
- Final implementation logic, integration, debugging, and testing were completed manually.

## 4. Technologies and Frameworks Used
| Technology / Library | Purpose |
|---|---|
| Flask | Core backend web framework |
| SQLAlchemy | ORM for database modeling |
| SQLite | Local relational database |
| VueJS | Frontend UI |
| Jinja2 | Entry-point template rendering |
| Bootstrap 5 | Responsive styling and layout |
| Flask-JWT-Extended | Authentication and role-based access control |
| Flask-Mail | Email notifications |
| Celery | Background job execution |
| Redis | Celery broker/backend and caching |
| Chart.js | Optional analytics visualization support |

## 5. Database Schema / ER Diagram
### Tables
- Users: stores login and role information.
- Departments: stores specialization/department details.
- Doctors: stores doctor profile details and department mapping.
- Patients: stores patient profile details.
- DoctorAvailability: stores 7-day availability windows for doctors.
- Appointments: stores appointment records and status.
- Treatments: stores diagnosis, prescription, notes, and follow-up information.
- MedicalDocuments: stores uploaded patient documents.

### Relationships
- One User has one Doctor profile or one Patient profile.
- One Department has many Doctors.
- One Doctor has many Availability records.
- One Doctor has many Appointments.
- One Patient has many Appointments.
- One Appointment can have one Treatment.
- One Patient has many MedicalDocuments.

### Mermaid ER Diagram Prompt
```mermaid
erDiagram
    USERS {
        int id PK
        string username
        string email
        string password_hash
        string role
        boolean is_active
    }

    DEPARTMENTS {
        int id PK
        string name
        string description
    }

    DOCTORS {
        int id PK
        int user_id FK
        int department_id FK
        string name
        string specialization
        int experience_years
        string bio
    }

    PATIENTS {
        int id PK
        int user_id FK
        string name
        string contact
        date date_of_birth
        string address
    }

    DOCTOR_AVAILABILITY {
        int id PK
        int doctor_id FK
        date date
        string morning_start
        string morning_end
        string evening_start
        string evening_end
    }

    APPOINTMENTS {
        int id PK
        int patient_id FK
        int doctor_id FK
        int department_id FK
        date date
        string time_slot
        string status
        datetime created_at
    }

    TREATMENTS {
        int id PK
        int appointment_id FK
        string diagnosis
        string prescription
        string notes
        date next_visit_date
        datetime created_at
    }

    MEDICAL_DOCUMENTS {
        int id PK
        int patient_id FK
        string original_filename
        string stored_filename
        string content_type
        datetime uploaded_at
    }

    USERS ||--o| DOCTORS : has
    USERS ||--o| PATIENTS : has
    DEPARTMENTS ||--o{ DOCTORS : contains
    DOCTORS ||--o{ DOCTOR_AVAILABILITY : sets
    DOCTORS ||--o{ APPOINTMENTS : handles
    PATIENTS ||--o{ APPOINTMENTS : books
    DEPARTMENTS ||--o{ APPOINTMENTS : classifies
    APPOINTMENTS ||--o| TREATMENTS : produces
    PATIENTS ||--o{ MEDICAL_DOCUMENTS : uploads
```

## 6. API Resource Endpoints
| Endpoint | Method | Description |
|---|---|---|
| /api/auth/register | POST | Register a patient |
| /api/auth/login | POST | Authenticate user and issue token |
| /api/admin/dashboard | GET | Fetch admin summary counts |
| /api/admin/doctors | GET/POST | List doctors or add a doctor |
| /api/admin/doctors/<id> | PUT/DELETE | Update or blacklist a doctor |
| /api/admin/doctors/<id>/delete | DELETE | Hard delete a doctor |
| /api/admin/doctors/<id>/availability | GET/POST | View or set doctor availability |
| /api/admin/patients | GET/POST | List patients or add a patient |
| /api/admin/patients/<id> | PUT/DELETE | Update or blacklist a patient |
| /api/admin/search | GET | Search doctors and patients |
| /api/admin/appointments | GET | List all appointments |
| /api/doctor/dashboard | GET | Doctor dashboard summary |
| /api/doctor/appointments | GET | List doctor appointments |
| /api/doctor/appointments/<id>/complete | PUT | Mark appointment completed |
| /api/doctor/appointments/<id>/cancel | PUT | Mark appointment cancelled |
| /api/doctor/appointments/<id>/treatment | POST | Save diagnosis and prescription |
| /api/doctor/patients/<id>/history | GET | View patient history |
| /api/doctor/availability | GET/POST | View or set own availability |
| /api/patient/dashboard | GET | Patient dashboard data |
| /api/patient/doctors | GET | Search doctors by specialization/name |
| /api/patient/available-doctors | GET | Fetch available doctors for a date |
| /api/patient/doctors/<id>/available-slots | GET | Fetch free slots for a doctor/date |
| /api/patient/appointments | GET/POST | List or book appointments |
| /api/patient/appointments/<id> | PUT/DELETE | Reschedule or cancel appointment |
| /api/patient/history | GET | View patient treatment history |
| /api/patient/profile | PUT | Update patient profile |
| /api/patient/medical-documents | GET/POST | List or upload medical documents |
| /api/patient/medical-documents/<id>/download | GET | Download uploaded document |
| /api/patient/export-csv | GET | Trigger async CSV export |
| /api/patient/export-csv/status/<task_id> | GET | Check export task status |

## 7. Architecture and Features
### Architecture Overview
- `backend/app.py` - Flask application factory and route registration
- `backend/models.py` - SQLAlchemy database models
- `backend/routes/` - Blueprints for auth, admin, doctor, and patient APIs
- `backend/jobs/` - Celery background jobs for reminders, reports, and CSV export
- `frontend/index.html` - VueJS-based single page UI entry point
- `frontend/src/components/` - Component files for the submission structure
- `create_db.py` - Programmatic database creation and seeding

### Implemented Features
- Role-based login for Admin, Doctor, and Patient
- Admin can add, update, blacklist, and delete doctors and patients
- Admin can view and manage appointments
- Doctors can manage availability and treatment history
- Patients can search doctors, book, reschedule, and cancel appointments
- Patients can upload medical documents and export records as CSV
- Daily reminders and monthly report emails via Celery
- Redis caching for selected API responses
- Responsive Bootstrap-based frontend

### Additional Features
- Hard delete for doctors in addition to blacklist behavior
- Admin-side doctor availability management
- Polished monthly HTML email reports
- CSV export with follow-up fields and notes
- Sticky patient quick-navigation controls in UI

## 8. Video Presentation
- Drive Link: [Insert your shared video link here]
- The link should be accessible to anyone with the link.

## 9. Submission Note
- Keep the final project ZIP structured with one root folder named `hms-v2-24f2008913`.
- Include the required source files, but exclude runtime artifacts such as logs, database files, and exports if your portal expects only source code.
