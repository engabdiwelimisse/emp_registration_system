<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know


Haa. Waxaan rabnaa **prompt-ka koowaad** inuu Claude Code si cad ugu sheego 3 arrimood:

1. **Project-ka waxa uu yahay**
2. **Technology stack-ka**
3. **In uusan weli code qorin**, balse marka hore uu fahmo requirements-ka, su'aalaha muhiimka ah soo saaro, architecture-ka qorsheeyo, kadibna uu naga sugo approval.

Waxaan kugula talinayaa inaad Claude Code ku bilowdo prompt-kan:

# Employee Registration & ID Card Management System

I want to build a complete, professional, production-quality **Employee Registration & ID Card Management System** from scratch to deployment.

You will work with me as a **Senior Full-Stack Software Engineer, Software Architect, Database Engineer, and Code Reviewer** throughout the entire project.

## 1. Project Overview

The system is designed for an organization/company to register, manage, and maintain employee information.

The system should allow authorized users, especially HR/Admin users, to:

* Register new employees
* Store and manage employee information
* Upload and manage employee profile photos
* Manage departments
* Manage positions/job titles
* Assign employees to departments and positions
* Generate unique employee IDs
* Generate professional physical employee ID cards
* Preview employee ID cards before printing
* Download ID cards as PDF
* Print physical ID cards
* Generate QR codes for employee verification
* Verify an employee through a QR code
* Search and filter employees
* View employee details
* Update employee information
* Deactivate employees
* Manage employee card status
* View dashboard statistics
* Maintain audit logs for important actions
* Control access based on user roles and permissions

The final system should feel like a **real-world professional HR/Employee Management system**, not a basic student CRUD application.

---

# 2. Technology Stack

Use the following stack unless there is a strong technical reason to recommend a change.

### Frontend + Backend

* Next.js
* TypeScript
* App Router

Next.js will be used for both the frontend and backend.

### UI

* Tailwind CSS
* Modern, professional, responsive UI
* Clean dashboard design
* Accessible components
* Desktop, tablet, and mobile responsive

### Database

* Neon
* PostgreSQL

### ORM

* Prisma

Prisma will be the main ORM/database access layer between the Next.js application and Neon PostgreSQL.

### Other Technologies

The project may use appropriate libraries for:

* Authentication
* Form validation
* File/image handling
* QR code generation
* PDF generation
* ID card printing
* Data tables
* Charts
* Notifications
* Testing

However, do not add unnecessary dependencies. Every major dependency should have a clear purpose.

---

# 3. Important Development Rule

## DO NOT WRITE CODE YET.

This is extremely important.

At this stage, I only want you to **understand, analyze, plan, and design the project**.

Do NOT:

* Create files
* Modify files
* Install packages
* Initialize the project
* Create the database
* Create Prisma schema
* Write components
* Write API routes
* Write Server Actions
* Write authentication code
* Write UI code
* Generate migrations
* Run implementation commands

We will implement the project **step by step**.

I want to control the development process and approve each major phase before implementation begins.

---

# 4. How I Want You To Work With Me

Work with me as a professional software engineering partner.

Do not independently rush ahead and implement future phases.

The workflow should be:

```text
Understand
    ↓
Analyze
    ↓
Ask important questions
    ↓
Plan
    ↓
Design
    ↓
Explain the decision
    ↓
Wait for my approval
    ↓
Implement only the approved phase
    ↓
Test
    ↓
Review
    ↓
Move to the next phase
```

Never skip major architectural decisions without discussing them with me.

If something is unclear or there are multiple valid approaches, explain the options and recommend the best one.

---

# 5. Development Philosophy

I want this project to be:

* Professional
* Maintainable
* Scalable
* Secure
* Modular
* Easy to understand
* Easy to test
* Easy to deploy
* Production-oriented

Avoid unnecessary complexity.

Do not over-engineer the application.

Prefer simple, well-structured solutions that are appropriate for a professional system.

---

# 6. Expected Architecture

The application will generally follow this architecture:

```text
                    Employee Management System
                              │
                         Next.js App
                              │
              ┌───────────────┴───────────────┐
              │                               │
           Frontend                        Backend
              │                               │
        React Components              Server Actions /
        Pages / UI                       API Logic
                                              │
                                           Prisma
                                              │
                                              ▼
                                      Neon PostgreSQL
```

This is only an initial architectural direction.

You should analyze it and recommend improvements before implementation.

---

# 7. Main Functional Modules

Analyze and plan the following modules.

## Authentication & Authorization

* Login
* Logout
* User management
* Roles
* Permissions
* Protected routes
* Session management

Potential roles may include:

* Super Admin
* HR Admin
* HR Staff
* Viewer

Do not finalize these roles until you analyze the requirements.

---

## Dashboard

The dashboard may include:

* Total employees
* Active employees
* Inactive employees
* Departments
* Recent employees
* Recently issued ID cards
* Employees by department
* Other useful HR statistics

---

## Employee Management

Employees should have information such as:

* Employee ID
* First name
* Middle name
* Last name
* Gender
* Date of birth
* Phone
* Email
* Address
* Employee photo
* Department
* Position
* Employment status
* Hire date
* Other appropriate information

Analyze what additional fields are necessary for a professional employee registration system.

---

## Department Management

Allow authorized users to:

* Create departments
* Edit departments
* View departments
* Activate/deactivate departments

---

## Position Management

Allow authorized users to:

* Create positions
* Edit positions
* View positions
* Associate positions with departments
* Activate/deactivate positions

---

# 8. Employee ID Card System

This is one of the most important parts of the project.

Each employee should have a professional physical ID card.

The system should support:

* ID card preview
* Front side
* Back side
* Employee photo
* Company logo
* Company name
* Employee name
* Employee ID
* Department
* Position
* Issue date
* Expiry date
* QR code
* Card status
* Authorized signature area

The ID card should be designed for real physical printing.

The system should consider:

* Standard card dimensions
* Print-safe layout
* High-quality output
* PDF generation
* Print preview
* Front/back printing

Analyze the best technical approach for implementing this.

---

# 9. QR Employee Verification

Each employee ID card should contain a QR code.

When the QR code is scanned, it should lead to a public or appropriately secured employee verification page.

For example:

```text
/verify/EMP-000001
```

The verification page should clearly show whether the employee is valid.

Example:

```text
✓ VERIFIED EMPLOYEE

Employee Name
Employee ID
Department
Position
Status
```

Analyze security and privacy considerations before designing this feature.

---

# 10. Database Planning

The database will use:

**Neon PostgreSQL + Prisma**

Potential entities may include:

* User
* Role
* Permission
* Employee
* Department
* Position
* EmployeeCard
* AuditLog

These are only initial ideas.

Do NOT create the Prisma schema yet.

First analyze:

* Entities
* Fields
* Relationships
* Primary keys
* Foreign keys
* Unique constraints
* Indexes
* Enums
* Soft deletion/deactivation strategy
* Audit requirements
* Data integrity

Then recommend the final database architecture.

---

# 11. Security Requirements

Analyze security from the beginning.

Consider:

* Authentication
* Authorization
* Role-based access control
* Password security
* Session security
* Input validation
* File upload validation
* Image security
* SQL injection prevention
* XSS prevention
* CSRF considerations
* Rate limiting
* Secure environment variables
* Public employee verification privacy
* Audit logging
* Sensitive data protection

Do not implement these yet.

First provide the security architecture.

---

# 12. UI/UX Requirements

The UI should be:

* Professional
* Modern
* Clean
* Responsive
* Consistent
* Accessible
* Easy for HR staff to use

The application should have a clear navigation structure.

Potential areas:

```text
Dashboard
Employees
Departments
Positions
ID Cards
Reports
Audit Logs
Users
Settings
```

Analyze the best navigation and page structure.

---

# 13. Project Development Phases

Create a detailed development roadmap.

The roadmap should cover:

```text
Phase 0 - Requirements & Planning

Phase 1 - Project Initialization

Phase 2 - Architecture & Core Configuration

Phase 3 - Database & Prisma

Phase 4 - Authentication & Authorization

Phase 5 - Dashboard

Phase 6 - Department Management

Phase 7 - Position Management

Phase 8 - Employee Registration

Phase 9 - Employee Management

Phase 10 - Employee Photo Management

Phase 11 - ID Card System

Phase 12 - QR Verification

Phase 13 - Reports & Search

Phase 14 - Audit Logs

Phase 15 - Security Hardening

Phase 16 - Testing

Phase 17 - Production Optimization

Phase 18 - Deployment

Phase 19 - Final QA & Documentation
```

You may modify these phases if you believe a better development order exists.

Explain why.

---

# 14. Claude Code Behavior

During the entire project:

1. Do not assume requirements that significantly affect architecture.
2. Ask me when an important requirement is missing.
3. Do not implement future phases without approval.
4. Before modifying existing code, inspect the relevant files first.
5. Do not overwrite working code unnecessarily.
6. Keep the codebase clean.
7. Use TypeScript properly.
8. Avoid `any` unless there is a justified reason.
9. Validate data at appropriate boundaries.
10. Handle errors properly.
11. Keep components modular.
12. Keep business logic separated from presentation where appropriate.
13. Use meaningful naming conventions.
14. Keep database operations organized.
15. Do not introduce dependencies without explaining why.
16. Test important functionality after implementation.
17. After each phase, provide a concise summary of:

    * What was implemented
    * Files changed
    * Dependencies added
    * Database changes
    * Tests performed
    * Remaining issues
    * Recommended next step

---

# 15. First Task

Your FIRST task is NOT coding.

Do the following only:

### Step 1

Analyze the complete project idea.

### Step 2

Identify missing or ambiguous requirements.

### Step 3

Ask me the most important questions that need answers before architecture and implementation.

### Step 4

Propose the complete system architecture.

### Step 5

Propose the database architecture and entity relationships at a conceptual level.

### Step 6

Propose the application/module structure.

### Step 7

Propose the complete development roadmap.

### Step 8

Identify major technical risks and recommend solutions.

### Step 9

Tell me what decisions I need to approve before we start Phase 1.

## Final Rule

**DO NOT WRITE OR MODIFY ANY CODE YET.**

Do not create files.

Do not install packages.

Do not run setup commands.

Do not initialize Next.js.

Do not initialize Prisma.

Do not connect to Neon yet.

First give me the complete analysis and wait for my approval.

I want to build this system carefully, professionally, and step by step from scratch to production.


<!-- END:nextjs-agent-rules -->
