## 1. Home (Project Overview)
The Courier Management System is a WPF desktop application designed to manage courier delivery operations. The system enables managers, administrators, logistics coordinators, and couriers to manage delivery jobs, clients, and daily operations efficiently.

* Problem Statement: Why was this system built? (e.g., "Replacing manual ledger-based tracking with a centralised digital solution").
* Core Objectives: Automating order booking, real-time tracking, and route optimisation.
* Target Audience: Describe the users of this system (Admins, Couriers, and Customers).

## 2. User Roles & Permissions. 
This is crucial for a management system to explain who can do what. 
* Owner/Manager: 
* Admin: Manage branches, onboard staff/drivers, view global analytics, and resolve disputes.
* Logistics Coordinator: 
* Courier: View assigned deliveries, update delivery status (Picked up, In Transit, Delivered), and capture Proof of Delivery (POD).
* Customer: Book shipments, track packages via ID, and manage their profile. 

## 3. System Architecture & Design. 
This page is for developers. Use Markdown to embed diagrams. System Architecture: Is it a Monolith or Microservices? (e.g., Order Service, Tracking Service, User Service) .Database Schema: A table or image showing the relationship between Users, Shipments, Branches, and TrackingLogs.Technology Stack: Detailed versions of your tools (e.g., Java 17, Spring Boot, React, MySQL, Docker).

## 4. API Documentation:
If you aren't using a tool like Swagger, document your endpoints here.
* Authentication: How to log in (JWT, OAuth2).
* Endpoints Table:| Method | Endpoint | Description || :--- | :--- | :--- || POST | /api/orders | Create a new courier booking || GET | /api/track/{id} | Get real-time status of a package || PATCH | /api/status | Update delivery status (Courier only) |

## 5. Workflow & Logic (The "How it Works")
Describe the lifecycle of a parcel. 
* Order Lifecycle: Draft → Booked → Picked Up → In Transit → Out for Delivery → Delivered.
* Tracking Logic: How is the tracking ID generated? Is it a UUID or a custom alphanumeric string? 
* Pricing Engine: How are costs calculated? (e.g., Weight $\times$ Distance $+$ Fuel Surcharge).

## 6. Installation & Setup (Advanced)
Move the "deep" setup details here to keep the README clean. 
* Environment Variables: A list of all required .env keys (API keys for Google Maps, database credentials).
* Database Migration: How to run scripts to seed initial data (like default branches or admin accounts).
* Testing: Instructions for running Unit, Integration, and End-to-End tests.

## 7. [[User Guide/Manual]]
* How to create a Job 👍 
* How to assign a Job to a Courier
* How to 
* How to Book a Courier: A Step-by-Step Guide for New Customers.
* Admin Dashboard Tour: Explaining what the charts and reports mean (e.g., "On-time delivery rate").