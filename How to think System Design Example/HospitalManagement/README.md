# Database Normalization & REST API Design

## Hospital Management System

---

# 1. Project Overview

This document covers Database Normalization (1NF → 2NF → 3NF) and REST API Design for a Hospital Management System.

### Main Objectives

1. Understand Database Normalization.
2. Reduce Data Redundancy.
3. Prevent Insert, Update, and Delete Anomalies.
4. Maintain Data Integrity.
5. Design RESTful APIs.
6. Understand HTTP Methods and Status Codes.
7. Establish relationships between Database Tables and API Endpoints.

### Technology Stack

| Layer | Technology |
|---|---|
| Backend | Node.js |
| Framework | Express.js |
| Database | PostgreSQL |
| API Architecture | REST API |
| Data Format | JSON |
| Authentication | JWT |
| API Testing | Postman |

---

# 2. Database Normalization

Database Normalization is the process of organizing data into multiple related tables to reduce data redundancy and improve data integrity.

## 2.1 Normalization Process

```text
Initial Table
     |
     v
Check 1NF
     |
     v
Check 2NF
     |
     +------------------+
     |                  |
    Pass               Fail
     |                  |
     v                  v
 Check 3NF       Remove Partial
     |           Dependency
     |                  |
     +------------------+
              |
              v
          Check 3NF
              |
          +---+---+
          |       |
         Pass    Fail
          |       |
          |       v
          |   Remove Transitive
          |      Dependency
          |       |
          +---+---+
              |
              v
       Final 3NF Tables
```

## 2.2 Important Concepts

### Functional Dependency

When one attribute determines another attribute.

```text
patient_id → patient_name
```

### Candidate Key

A minimal attribute or combination of attributes that uniquely identifies a row.

### Partial Dependency

A Non-key Attribute depends on only a part of a Composite Candidate Key.

```text
(appointment_id, service_id)

service_id → service_name
```

### Transitive Dependency

A Non-key Attribute depends on another Non-key Attribute.

```text
appointment_id → doctor_id

doctor_id → doctor_name
```

---

# 3. Initial Database: Five Tables

The initial database contains:

1. `departments`
2. `doctors`
3. `patients`
4. `appointments`
5. `bill_items`

---

# 4. Table 1: departments

## Initial Table

| Department ID | Department Name | Department Code | Location | Phone |
|---|---|---|---|---|
| D001 | Cardiology | CARD01 | Floor 2 | 01711111111 |
| D002 | Neurology | NEUR01 | Floor 3 | 01722222222 |
| D003 | Orthopedics | ORTH01 | Floor 4 | 01733333333 |

### 1NF Check

- Every cell contains an atomic value.
- No multiple values in a single cell.
- Every department has a unique ID.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
department_id
```

Candidate Keys:

```text
department_id
department_code
```

Both Candidate Keys are single attributes. No Partial Dependency exists.

**Result: 2NF PASS**

### 3NF Check

```text
department_id → department_name, department_code,
                location, phone
```

No Transitive Dependency exists.

**Result: 3NF PASS**

### Final Table

`departments` remains unchanged.

---

# 5. Table 2: doctors

## Initial Table

| Doctor ID | Doctor Name | BMDC No | Department Name | Department Phone | Specialization |
|---|---|---|---|---|---|
| DOC001 | Dr. Rahim | BMDC101 | Cardiology | 01711111111 | Heart |
| DOC002 | Dr. Karim | BMDC102 | Neurology | 01722222222 | Brain |
| DOC003 | Dr. Hasan | BMDC103 | Orthopedics | 01733333333 | Bone |

### 1NF Check

All cells contain atomic values.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
doctor_id
```

Candidate Keys:

```text
doctor_id
bmdc_no
```

No Composite Candidate Key exists.

**Result: 2NF PASS**

### 3NF Check

Functional Dependencies:

```text
doctor_id → department_name

department_name → department_phone
```

Dependency Flow:

```text
doctor_id
    |
    v
department_name
    |
    v
department_phone
```

Department Phone depends on Department Name.

This is Transitive Dependency.

**Result: 3NF FAIL**

### Convert into 3NF

Remove Department Name and Department Phone from the Doctor table.

Use `department_id` as a Foreign Key.

### Final Table: doctors

| Doctor ID | Doctor Name | BMDC No | Department ID | Specialization |
|---|---|---|---|---|
| DOC001 | Dr. Rahim | BMDC101 | D001 | Heart |
| DOC002 | Dr. Karim | BMDC102 | D002 | Brain |
| DOC003 | Dr. Hasan | BMDC103 | D003 | Bone |

**Result: 3NF PASS**

---

# 6. Table 3: patients

## Initial Table

| Patient ID | National ID | Patient Name | Date of Birth | Gender | Phone |
|---|---|---|---|---|---|
| P001 | NID1001 | Murad Hosen | 2000-05-10 | Male | 01711111111 |
| P002 | NID1002 | Rahim Ahmed | 1998-03-15 | Male | 01722222222 |
| P003 | NID1003 | Karim Hasan | 2001-08-20 | Male | 01733333333 |

### 1NF Check

All cells contain atomic values.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
patient_id
```

Candidate Keys:

```text
patient_id
national_id
```

No Composite Candidate Key exists.

**Result: 2NF PASS**

### 3NF Check

```text
patient_id → national_id, patient_name,
             date_of_birth, gender, phone
```

No Transitive Dependency exists.

**Result: 3NF PASS**

### Final Table

`patients` remains unchanged.

---

# 7. Table 4: appointments

## Initial Table

| Appointment ID | Patient Name | Doctor Name | Department Name | Appointment Date | Time | Status |
|---|---|---|---|---|---|---|
| A001 | Murad Hosen | Dr. Rahim | Cardiology | 2027-01-10 | 10:00 | BOOKED |
| A002 | Rahim Ahmed | Dr. Karim | Neurology | 2027-01-11 | 11:00 | COMPLETED |
| A003 | Karim Hasan | Dr. Hasan | Orthopedics | 2027-01-12 | 12:00 | BOOKED |

### 1NF Check

All cells contain atomic values.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
appointment_id
```

No Composite Candidate Key exists.

**Result: 2NF PASS**

### 3NF Check

Functional Dependencies:

```text
appointment_id → patient_id

patient_id → patient_name
```

Similarly:

```text
appointment_id → doctor_id

doctor_id → doctor_name, department_id

department_id → department_name
```

Transitive Dependency exists.

**Result: 3NF FAIL**

### Convert into 3NF

Remove Patient Name, Doctor Name, and Department Name.

Use Foreign Keys:

- `patient_id`
- `doctor_id`

### Final Table: appointments

| Appointment ID | Patient ID | Doctor ID | Appointment Date | Time | Status |
|---|---|---|---|---|---|
| A001 | P001 | DOC001 | 2027-01-10 | 10:00 | BOOKED |
| A002 | P002 | DOC002 | 2027-01-11 | 11:00 | COMPLETED |
| A003 | P003 | DOC003 | 2027-01-12 | 12:00 | BOOKED |

**Result: 3NF PASS**

---

# 8. Table 5: bill_items

## Initial Table

| Appointment ID | Service ID | Patient Name | Service Name | Unit Price | Quantity | Total |
|---|---|---|---|---:|---:|---:|
| A001 | SV001 | Murad Hosen | Consultation | 1000 | 1 | 1000 |
| A001 | SV002 | Murad Hosen | Blood Test | 500 | 2 | 1000 |
| A002 | SV001 | Rahim Ahmed | Consultation | 1000 | 1 | 1000 |
| A002 | SV003 | Rahim Ahmed | X-Ray | 800 | 1 | 800 |

### 1NF Check

All cells contain atomic values.

**Result: 1NF PASS**

### 2NF Check

Composite Primary Key:

```text
(appointment_id, service_id)
```

Functional Dependencies:

```text
(appointment_id, service_id)
    → quantity, total

service_id → service_name, unit_price

appointment_id → patient_name
```

Partial Dependencies:

```text
service_id → service_name, unit_price

appointment_id → patient_name
```

Both dependencies use only part of the Composite Key.

**Result: 2NF FAIL**

### Convert into 2NF

Create a separate Service table.

### New Table: hospital_services

| Service ID | Service Name | Unit Price |
|---|---|---:|
| SV001 | Consultation | 1000 |
| SV002 | Blood Test | 500 |
| SV003 | X-Ray | 800 |

Primary Key:

```text
service_id
```

### Final Table: bill_items

| Appointment ID | Service ID | Quantity | Total |
|---|---|---:|---:|
| A001 | SV001 | 1 | 1000 |
| A001 | SV002 | 2 | 1000 |
| A002 | SV001 | 1 | 1000 |
| A002 | SV003 | 1 | 800 |

Composite Primary Key:

```text
(appointment_id, service_id)
```

### 3NF Check

```text
service_id → service_name, unit_price

(appointment_id, service_id)
    → quantity, total
```

No Transitive Dependency exists in either table.

**Result: 3NF PASS**

---

# 9. Final Normalized Database

After normalization, we have six tables.

| Table | Responsibility |
|---|---|
| `departments` | Department Information |
| `doctors` | Doctor Information |
| `patients` | Patient Information |
| `appointments` | Appointment Information |
| `hospital_services` | Medical Service Information |
| `bill_items` | Appointment-wise Service Details |

## 9.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    DEPARTMENTS ||--o{ DOCTORS : has
    DOCTORS ||--o{ APPOINTMENTS : handles
    PATIENTS ||--o{ APPOINTMENTS : books
    APPOINTMENTS ||--o{ BILL_ITEMS : contains
    HOSPITAL_SERVICES ||--o{ BILL_ITEMS : includes

    DEPARTMENTS {
        int department_id PK
        string department_name
        string department_code UK
        string location
        string phone
    }

    DOCTORS {
        int doctor_id PK
        int department_id FK
        string doctor_name
        string bmdc_no UK
        string specialization
    }

    PATIENTS {
        int patient_id PK
        string national_id UK
        string patient_name
        date date_of_birth
        string gender
        string phone
    }

    APPOINTMENTS {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        date appointment_date
        time appointment_time
        string status
    }

    HOSPITAL_SERVICES {
        int service_id PK
        string service_name
        decimal unit_price
    }

    BILL_ITEMS {
        int appointment_id PK, FK
        int service_id PK, FK
        int quantity
        decimal total
    }
```

---

# 10. REST API Design

A REST API allows the frontend application to communicate with the backend server using HTTP requests.

For our Hospital Management System, we will create RESTful APIs to perform CRUD operations.

CRUD means:

| Operation | HTTP Method | Purpose |
|---|---|---|
| Create | POST | Insert new data |
| Read | GET | Retrieve data |
| Update | PUT / PATCH | Modify existing data |
| Delete | DELETE | Remove data |

## 10.1 Base API URL

```text
http://localhost:5000/api/v1
```

Example:

```text
GET http://localhost:5000/api/v1/patients
```

## 10.2 API Architecture

```mermaid
flowchart TD
    A[Frontend Application] -->|HTTP Request| B[Express API Server]
    B --> C[Routes]
    C --> D[Middleware]
    D --> E[Controllers]
    E --> F[Services]
    F --> G[PostgreSQL Database]
    G --> F
    F --> E
    E --> H[JSON Response]
    H --> A
```

### Request Flow

1. Frontend sends an HTTP request.
2. Express receives the request.
3. Router matches the API endpoint.
4. Middleware validates authentication and permissions.
5. Controller handles the request.
6. Service performs business logic.
7. PostgreSQL executes the database query.
8. Backend returns a JSON response.

---

# 11. API Endpoints

We will create APIs based on our six normalized database tables.

## 11.1 Department APIs

Base Route:

```text
/api/v1/departments
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/departments` | Get all departments |
| GET | `/departments/:id` | Get department by ID |
| POST | `/departments` | Create department |
| PUT | `/departments/:id` | Update department |
| DELETE | `/departments/:id` | Delete department |

### Create Department

**POST**

```text
/api/v1/departments
```

Request Body:

```json
{
  "departmentName": "Cardiology",
  "departmentCode": "CARD01",
  "location": "Floor 2",
  "phone": "01711111111"
}
```

Success Response:

```json
{
  "success": true,
  "message": "Department created successfully",
  "data": {
    "departmentId": 1,
    "departmentName": "Cardiology",
    "departmentCode": "CARD01",
    "location": "Floor 2",
    "phone": "01711111111"
  }
}
```

### Get All Departments

**GET**

```text
/api/v1/departments
```

Response:

```json
{
  "success": true,
  "message": "Departments retrieved successfully",
  "data": [
    {
      "departmentId": 1,
      "departmentName": "Cardiology",
      "departmentCode": "CARD01"
    },
    {
      "departmentId": 2,
      "departmentName": "Neurology",
      "departmentCode": "NEUR01"
    }
  ]
}
```

---

## 11.2 Doctor APIs

Base Route:

```text
/api/v1/doctors
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/doctors` | Get all doctors |
| GET | `/doctors/:id` | Get doctor by ID |
| POST | `/doctors` | Create doctor |
| PUT | `/doctors/:id` | Update doctor |
| DELETE | `/doctors/:id` | Delete doctor |

### Create Doctor

**POST**

```text
/api/v1/doctors
```

Request Body:

```json
{
  "doctorName": "Dr. Rahim",
  "bmdcNo": "BMDC101",
  "departmentId": 1,
  "specialization": "Heart"
}
```

Success Response:

```json
{
  "success": true,
  "message": "Doctor created successfully",
  "data": {
    "doctorId": 1,
    "doctorName": "Dr. Rahim",
    "bmdcNo": "BMDC101",
    "departmentId": 1,
    "specialization": "Heart"
  }
}
```

### Get Doctors by Department

**GET**

```text
/api/v1/doctors?departmentId=1
```

This endpoint retrieves all doctors belonging to a particular department.

---

## 11.3 Patient APIs

Base Route:

```text
/api/v1/patients
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/patients` | Get all patients |
| GET | `/patients/:id` | Get patient by ID |
| POST | `/patients` | Register new patient |
| PUT | `/patients/:id` | Update patient |
| DELETE | `/patients/:id` | Delete patient |

### Register Patient

**POST**

```text
/api/v1/patients
```

Request Body:

```json
{
  "nationalId": "NID1001",
  "patientName": "Murad Hosen",
  "dateOfBirth": "2000-05-10",
  "gender": "Male",
  "phone": "01711111111"
}
```

Success Response:

```json
{
  "success": true,
  "message": "Patient registered successfully",
  "data": {
    "patientId": 1,
    "nationalId": "NID1001",
    "patientName": "Murad Hosen",
    "dateOfBirth": "2000-05-10",
    "gender": "Male",
    "phone": "01711111111"
  }
}
```

---

## 11.4 Appointment APIs

Base Route:

```text
/api/v1/appointments
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/appointments` | Get all appointments |
| GET | `/appointments/:id` | Get appointment by ID |
| POST | `/appointments` | Create appointment |
| PUT | `/appointments/:id` | Update appointment |
| PATCH | `/appointments/:id/status` | Update appointment status |
| DELETE | `/appointments/:id` | Cancel or remove appointment |

### Create Appointment

**POST**

```text
/api/v1/appointments
```

Request Body:

```json
{
  "patientId": 1,
  "doctorId": 1,
  "appointmentDate": "2027-01-10",
  "appointmentTime": "10:00",
  "status": "BOOKED"
}
```

Success Response:

```json
{
  "success": true,
  "message": "Appointment created successfully",
  "data": {
    "appointmentId": 1,
    "patientId": 1,
    "doctorId": 1,
    "appointmentDate": "2027-01-10",
    "appointmentTime": "10:00",
    "status": "BOOKED"
  }
}
```

### Get Appointment Details

**GET**

```text
/api/v1/appointments/1
```

Response:

```json
{
  "success": true,
  "message": "Appointment retrieved successfully",
  "data": {
    "appointmentId": 1,
    "appointmentDate": "2027-01-10",
    "appointmentTime": "10:00",
    "status": "BOOKED",
    "patient": {
      "patientId": 1,
      "patientName": "Murad Hosen"
    },
    "doctor": {
      "doctorId": 1,
      "doctorName": "Dr. Rahim"
    },
    "department": {
      "departmentId": 1,
      "departmentName": "Cardiology"
    }
  }
}
```

Note: This is a joined API response. Patient, Doctor, and Department information are retrieved from their respective normalized tables.

### Update Appointment Status

**PATCH**

```text
/api/v1/appointments/1/status
```

Request Body:

```json
{
  "status": "COMPLETED"
}
```

Possible Status Values:

```text
BOOKED
COMPLETED
CANCELLED
```

---

## 11.5 Hospital Service APIs

Base Route:

```text
/api/v1/services
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/services` | Get all services |
| GET | `/services/:id` | Get service by ID |
| POST | `/services` | Create service |
| PUT | `/services/:id` | Update service |
| DELETE | `/services/:id` | Delete service |

### Create Hospital Service

**POST**

```text
/api/v1/services
```

Request Body:

```json
{
  "serviceName": "Blood Test",
  "unitPrice": 500
}
```

Success Response:

```json
{
  "success": true,
  "message": "Service created successfully",
  "data": {
    "serviceId": 2,
    "serviceName": "Blood Test",
    "unitPrice": 500
  }
}
```

---

## 11.6 Bill Items APIs

Base Route:

```text
/api/v1/appointments/:appointmentId/bill-items
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/appointments/:appointmentId/bill-items` | Get appointment bill items |
| POST | `/appointments/:appointmentId/bill-items` | Add service to appointment |
| PATCH | `/appointments/:appointmentId/bill-items/:serviceId` | Update quantity |
| DELETE | `/appointments/:appointmentId/bill-items/:serviceId` | Remove service |

### Add Bill Item

**POST**

```text
/api/v1/appointments/1/bill-items
```

Request Body:

```json
{
  "serviceId": 2,
  "quantity": 2
}
```

Success Response:

```json
{
  "success": true,
  "message": "Bill item added successfully",
  "data": {
    "appointmentId": 1,
    "serviceId": 2,
    "serviceName": "Blood Test",
    "unitPrice": 500,
    "quantity": 2,
    "total": 1000
  }
}
```

### Bill Calculation

```text
Total = Unit Price × Quantity
```

Example:

```text
Unit Price = 500
Quantity   = 2

Total = 500 × 2
      = 1000
```

The backend should calculate the total instead of trusting a client-supplied total.

---

# 12. Complete API Endpoint Summary

| Module | Method | Endpoint |
|---|---|---|
| Departments | GET | `/api/v1/departments` |
| Departments | GET | `/api/v1/departments/:id` |
| Departments | POST | `/api/v1/departments` |
| Departments | PUT | `/api/v1/departments/:id` |
| Departments | DELETE | `/api/v1/departments/:id` |
| Doctors | GET | `/api/v1/doctors` |
| Doctors | GET | `/api/v1/doctors/:id` |
| Doctors | POST | `/api/v1/doctors` |
| Doctors | PUT | `/api/v1/doctors/:id` |
| Doctors | DELETE | `/api/v1/doctors/:id` |
| Patients | GET | `/api/v1/patients` |
| Patients | GET | `/api/v1/patients/:id` |
| Patients | POST | `/api/v1/patients` |
| Patients | PUT | `/api/v1/patients/:id` |
| Patients | DELETE | `/api/v1/patients/:id` |
| Appointments | GET | `/api/v1/appointments` |
| Appointments | GET | `/api/v1/appointments/:id` |
| Appointments | POST | `/api/v1/appointments` |
| Appointments | PUT | `/api/v1/appointments/:id` |
| Appointments | PATCH | `/api/v1/appointments/:id/status` |
| Appointments | DELETE | `/api/v1/appointments/:id` |
| Services | GET | `/api/v1/services` |
| Services | GET | `/api/v1/services/:id` |
| Services | POST | `/api/v1/services` |
| Services | PUT | `/api/v1/services/:id` |
| Services | DELETE | `/api/v1/services/:id` |
| Bill Items | GET | `/api/v1/appointments/:appointmentId/bill-items` |
| Bill Items | POST | `/api/v1/appointments/:appointmentId/bill-items` |
| Bill Items | PATCH | `/api/v1/appointments/:appointmentId/bill-items/:serviceId` |
| Bill Items | DELETE | `/api/v1/appointments/:appointmentId/bill-items/:serviceId` |

---

# 13. HTTP Status Codes

HTTP Status Codes indicate the result of an API request.

| Status Code | Meaning | Example |
|---|---|---|
| 200 | OK | Data retrieved successfully |
| 201 | Created | Patient registered |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid request body |
| 401 | Unauthorized | Missing or invalid JWT |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Patient does not exist |
| 409 | Conflict | Duplicate National ID |
| 422 | Unprocessable Entity | Business validation failed |
| 500 | Internal Server Error | Unexpected server error |

### Example: Error Response

```json
{
  "success": false,
  "message": "Patient not found",
  "error": {
    "code": "PATIENT_NOT_FOUND"
  }
}
```

---

# 14. API Query Parameters

Query Parameters help retrieve filtered and paginated data.

### Pagination

```text
GET /api/v1/patients?page=1&limit=10
```

### Search Patients

```text
GET /api/v1/patients?search=Murad
```

### Filter Doctors by Department

```text
GET /api/v1/doctors?departmentId=1
```

### Filter Appointments by Date

```text
GET /api/v1/appointments?date=2027-01-10
```

### Filter Appointments by Status

```text
GET /api/v1/appointments?status=BOOKED
```

### Combined Filtering

```text
GET /api/v1/appointments?page=1&limit=10&status=BOOKED&date=2027-01-10
```

---

# 15. API Authentication and Authorization

JWT (JSON Web Token) can be used to authenticate users.

### Authentication Flow

```mermaid
flowchart TD
    A[User Login] --> B[POST /api/v1/auth/login]
    B --> C[Validate Credentials]
    C --> D{Valid?}
    D -->|Yes| E[Generate JWT]
    D -->|No| F[Return 401]
    E --> G[Client Stores Token Securely]
    G --> H[Send Authorization Header]
    H --> I[JWT Middleware]
    I --> J{Token Valid?}
    J -->|Yes| K[Access Protected API]
    J -->|No| F
```

### Login Endpoint

**POST**

```text
/api/v1/auth/login
```

Request Body:

```json
{
  "email": "admin@hospital.com",
  "password": "your-password"
}
```

Response:

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "accessToken": "your-jwt-token",
    "user": {
      "id": 1,
      "email": "admin@hospital.com",
      "role": "ADMIN"
    }
  }
}
```

### Authorization Header

Protected API requests should include:

```http
Authorization: Bearer your-jwt-token
```

### Example Roles

| Role | Permissions |
|---|---|
| ADMIN | Manage hospital resources |
| DOCTOR | Manage appointments and clinical records |
| RECEPTIONIST | Register patients and manage appointments |
| BILLING_STAFF | Manage billing and payments |
| PATIENT | View personal information and appointments |

These roles are proposed application-level permissions and require a separate user and role design in the database.

---

# 16. Backend Project Structure

Suggested Node.js and Express.js project structure:

```text
hospital-management-system/
│
├── backend/
│   │
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   │
│   │   ├── routes/
│   │   │   ├── department.routes.js
│   │   │   ├── doctor.routes.js
│   │   │   ├── patient.routes.js
│   │   │   ├── appointment.routes.js
│   │   │   ├── service.routes.js
│   │   │   └── bill-item.routes.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── department.controller.js
│   │   │   ├── doctor.controller.js
│   │   │   ├── patient.controller.js
│   │   │   ├── appointment.controller.js
│   │   │   ├── service.controller.js
│   │   │   └── bill-item.controller.js
│   │   │
│   │   ├── services/
│   │   │   ├── department.service.js
│   │   │   ├── doctor.service.js
│   │   │   ├── patient.service.js
│   │   │   ├── appointment.service.js
│   │   │   ├── service.service.js
│   │   │   └── bill-item.service.js
│   │   │
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.js
│   │   │   ├── role.middleware.js
│   │   │   └── error.middleware.js
│   │   │
│   │   ├── utils/
│   │   │   └── response.js
│   │   │
│   │   └── app.js
│   │
│   ├── .env
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
└── README.md
```

### Responsibility of Each Layer

| Layer | Responsibility |
|---|---|
| Routes | Define API endpoints |
| Middleware | Authentication, authorization, validation |
| Controllers | Handle HTTP requests and responses |
| Services | Implement business logic |
| Config | Database configuration |
| Utils | Reusable helper functions |

---

# 17. API Testing with Postman

Postman can be used to test all REST API endpoints.

### Example Testing Checklist

- [ ] Create a Department.
- [ ] Get All Departments.
- [ ] Get Department by ID.
- [ ] Update Department.
- [ ] Create a Doctor.
- [ ] Get Doctors by Department.
- [ ] Register a Patient.
- [ ] Get All Patients.
- [ ] Create an Appointment.
- [ ] Get Appointment Details.
- [ ] Update Appointment Status.
- [ ] Create a Hospital Service.
- [ ] Add a Bill Item.
- [ ] Update Bill Item Quantity.
- [ ] Get Appointment Bill Items.
- [ ] Test Invalid Foreign Keys.
- [ ] Test Duplicate National ID.
- [ ] Test Unauthorized API Requests.

---

# 18. Important Backend Business Rules

The following rules should be implemented in the backend.

### 1. Department Validation

A Doctor must belong to an existing Department.

### 2. Doctor Validation

An Appointment must reference an existing Doctor.

### 3. Patient Validation

An Appointment must reference an existing Patient.

### 4. Appointment Validation

The system should prevent conflicting appointments for the same Doctor at the same date and time.

This should be enforced using appropriate database constraints and transaction-safe logic.

### 5. Bill Validation

A Bill Item must reference an existing Appointment and Service.

### 6. Bill Calculation

```text
total = unit_price × quantity
```

The backend must calculate the total using the trusted service price.

### 7. Database Transactions

When an operation modifies multiple related records, use a database transaction to maintain consistency.

---

# 19. Final Learning Summary

## Database Normalization

| Normal Form | Rule |
|---|---|
| 1NF | Atomic Values |
| 2NF | Remove Partial Dependency |
| 3NF | Remove Transitive Dependency |

## REST API

| Concept | Meaning |
|---|---|
| GET | Retrieve Data |
| POST | Create Data |
| PUT | Replace or Update Resource |
| PATCH | Partially Update Resource |
| DELETE | Delete Resource |
| Route | Defines API Endpoint |
| Controller | Handles HTTP Request |
| Service | Contains Business Logic |
| Middleware | Handles Cross-cutting Request Logic |
| JWT | Authentication Token |
| JSON | API Data Exchange Format |

## Final Architecture

```text
Frontend
   |
   | HTTP / JSON
   v
Express.js REST API
   |
   v
Routes
   |
   v
Middleware
   |
   v
Controllers
   |
   v
Services
   |
   v
PostgreSQL
   |
   v
Normalized Database
```

---

# 20. Conclusion

Database Normalization helps create a structured and consistent database by reducing duplicate data and removing unnecessary dependencies.

REST APIs provide a standard way for frontend and backend applications to communicate.

By combining:

- Database Normalization (1NF, 2NF, 3NF)
- PostgreSQL Relationships
- REST API Architecture
- CRUD Operations
- JWT Authentication
- Backend Validation
- Database Transactions

We can build a maintainable Hospital Management System with a clear separation between database design, business logic, and API communication.

**Recommended Development Order:**

1. Design and normalize the database.
2. Create PostgreSQL tables and relationships.
3. Configure the Express.js server.
4. Implement CRUD APIs.
5. Add validation and error handling.
6. Implement authentication and authorization.
7. Test APIs using Postman.
8. Connect the frontend application.