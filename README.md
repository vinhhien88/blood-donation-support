# 🩸 Blood Donation Support System — Donor, Event, and Blood-Inventory Management Platform

> A full-stack web platform that connects blood donors, healthcare staff, and administrators to coordinate donations, blood inventory, emergency requests, and donor outreach.

## Overview

Blood Donation Support System digitizes key blood-donation workflows, including donor registration, event scheduling, donation check-in, blood inventory management, emergency blood requests, and certificate issuance. It supports three role-based user groups—Members, Staff, and Administrators—through dedicated workflows and dashboards. The platform is designed for blood-donation organizations that need to manage both online and offline donation activities in one system.

## Links


- Source code (Backend): https://github.com/Nhwngocne/swp2/tree/master
- Source code (Frontend): https://github.com/Nhwngocne/swp2/tree/FE_Hien

## 📸 Demo

[▶️ Watch video demo](https://youtu.be/MysxRsEf8iM)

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

```text
React 19 + Vite SPA
        |
        v
Spring Boot REST API
        |
        +-- Controller
        +-- Service
        +-- Repository
        +-- Entity / DTO / Mapper
        |
        v
MySQL
```

The backend follows a layered **Controller → Service → Repository → Entity** architecture. DTO and MapStruct mapper layers separate API contracts from persistence models, while Spring Security centralizes JWT authentication and role-based authorization. The React client uses route-level protection and Context-based state providers for authentication, notifications, events, donation flows, and related features.

## My Role

**Full-stack Developer — Authentication, Donation Operations, Events, and Location Features**

- Implemented JWT authentication flows, including token configuration, introspection, refresh tokens, logout, email verification, forgot-password flow, and password encryption.
- Developed donation-event workflows: event APIs/UI, event registration, staff check-in, donation history, result handling, offline registration, and validation improvements.
- Built location-enabled donor lookup using Goong Maps, including map integration and nearby-donor search functionality.
- Contributed administrative and operational modules, including staff/member management, Q&A, feedback, blogs, emergency requests, role authorization, and frontend API integration.

## Project Scale

The current backend source contains:

- **19** controller classes
- **26** JPA entity classes
- **26** repository classes
- **22** service classes
- **127** REST API mappings
