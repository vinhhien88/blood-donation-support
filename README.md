# 🩸 Blood Donation Support System

> A web platform where donors, patients and medical staff can register donations, run events, track blood stock and find compatible donors nearby.

![Demo](images/demo.gif)

## Overview

Donors, people who need blood and medical staff often work through separate channels. This system gives them one place to register for donation events, check in, manage blood stock, handle emergency requests and issue certificates. It has three roles: **Member, Staff and Administrator**.

Team project, June–July 2025.

## Links


- Source code (Backend): https://github.com/Nhwngocne/swp2/tree/master
- Source code (Frontend): https://github.com/Nhwngocne/swp2/tree/FE_Hien

## 📸 Demo

[▶️ Short demo (36 seconds)](demo/demo.mp4) · [Full demo on YouTube](https://youtu.be/MysxRsEf8iM)

| Home page | Donor benefits |
| --- | --- |
| ![Home page](images/home.webp) | ![Donor benefits](images/benefits.webp) |
| **Blood type compatibility** | **Blood stock dashboard** |
| ![Blood type compatibility](images/compatibility.webp) | ![Blood stock dashboard](images/dashboard.webp) |

Screens were recorded locally with sample data.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 17, Spring Boot 3.5, Spring MVC, Spring Security, OAuth2 Resource Server, Spring Data JPA, Spring Validation, Spring Mail, JJWT |
| Frontend | React 19, JavaScript, Vite, React Router, Axios, React Context, Recharts, CKEditor |
| Database | MySQL |
| Integrations | Firebase Cloud Messaging, Cloudinary, Goong Maps / Geocoding / Distance Matrix API, Gmail SMTP |
| Tooling | Maven, npm, ESLint, MapStruct, Lombok |

## Highlights

- **Role-based access control:** JWT-based authentication with BCrypt password hashing, refresh-token support, token introspection/logout, and authorization rules for Member, Staff, and Admin roles.
- **End-to-end donation operations:** manages blood-donation registration, event participation, staff check-in, donation results/history, offline registration, and downloadable donation certificates.
- **Blood inventory and compatibility management:** supports blood types, blood components, inventory records, compatibility mappings, and donor blood-intent forms.
- **Emergency donor discovery:** integrates Goong Geocoding and Distance Matrix APIs to locate and rank nearby donors for emergency blood requests.
- **Operational automation and notifications:** Firebase Cloud Messaging notifications, SMTP-based OTP/password-recovery emails, plus scheduled event-status and cleanup tasks.
- **Content and administrative workflows:** includes Q&A handling, feedback, blog/news management, member/staff administration, event dashboards, and Cloudinary-backed image upload/delete operations.

## Architecture

```mermaid
flowchart TD
    Web[React web app] -->|REST + JWT| API[Spring Boot API]
    API --> DB[(MySQL)]
    API --> Goong[Goong Maps]
    API --> FCM[Firebase Cloud Messaging]
    API --> Media[Cloudinary]
    API --> Mail[Gmail SMTP]
```

The backend follows a layered **Controller → Service → Repository → Entity** structure. DTOs and MapStruct mappers keep the API separate from the database model, and Spring Security handles JWT login and roles.

### Finding a nearby donor

```mermaid
sequenceDiagram
    actor Staff
    participant API as Spring Boot API
    participant DB as MySQL
    participant Goong as Goong Maps
    Staff->>API: Blood type and address
    API->>DB: Look up compatible blood types
    DB-->>API: Matching donors
    API->>Goong: Geocode the address
    API->>Goong: Distance to each donor
    Goong-->>API: Distances
    API-->>Staff: Donors, nearest first
```

## My Role

**Full-stack Developer — Authentication, Donation Operations, Events, and Location Features**

- Implemented JWT authentication flows, including token configuration, introspection, refresh tokens, logout, email verification, forgot-password flow, and password encryption.
- Developed donation-event workflows: event APIs/UI, event registration, staff check-in, donation history, result handling, offline registration, and validation improvements.
- Built location-enabled donor lookup using Goong Maps, including map integration and nearby-donor search functionality.
- Contributed administrative and operational modules, including staff/member management, Q&A, feedback, blogs, emergency requests, role authorization, and frontend API integration.

**The hardest part** was the token flow (refresh, introspection, logout) and the path from event to check-in. I reworked these two the most.

## Project Scale

The current backend source contains:

- **19** controller classes
- **26** JPA entity classes
- **26** repository classes
- **22** service classes
- **127** REST API mappings
