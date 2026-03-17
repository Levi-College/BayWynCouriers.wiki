## 1. Home (Project Overview)
BayWyn_Couriers is a WPF desktop application designed to manage courier delivery operations. The system enables managers, administrators, logistics coordinators, and couriers to manage delivery jobs, clients, and daily operations efficiently.

* Problem Statement: Why was this system built? (e.g., "Replacing manual ledger-based tracking with a centralised digital solution").
* Core Objectives: Automating order booking, real-time tracking, and route optimisation.
* Target Audience: Describe the users of this system (Admins, Couriers, and Customers).

## 2. User Roles & Permissions. 
This is crucial for a management system to explain who can do what. 
* Owner/Manager: View all the jobs, reports, couriers, clients and contracts
* Admin: Manage all jobs, couriers, clients and contracts
* Logistics Coordinator: Assign jobs, manage assigned jobs and view completed jobs
* Courier: View assigned deliveries, accept deliveries, reject deliveries, and view completed jobs

## 3. System Architecture & Design. 
* System developed using the MVVM architecture. The application is developed in WPF, and the database used is Microsoft SQL Server. 
* For detailed info, visit the system design page

## 4. Workflow & Logic (The "How it Works")
* Lifecycle of a job: Job created and approved by admin → Logistics coordinator assigns the job to a courier with date and time specified → Courier accepts the job → Courier completes the job during shift → Job completed.
* Diagrams used for the development : [Diagrams.pdf](https://github.com/user-attachments/files/26063556/A2_SE_Diagrams.pdf)

## 5. User Guide/Manual
* How to create a Job 👍 
* How to assign a Job to a Courier
* Generate reports, etc
* Visit the page for detailed walkthrough