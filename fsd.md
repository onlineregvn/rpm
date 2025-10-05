📘 Functional Specification Document (FSD)
ELV Construction Management System (ELV CMS)
1. General Information
Item	Detail
System Name	ELV Construction Management System (ELV CMS)
Objective	Centralize project management, work progress, BOQ, purchasing, vendor, bidding, milestone, and reporting. Enable automation of workflows for construction supervision teams.
Version	3.0
Date	05/10/2025
Created by	Coding Partner
Technologies	Backend: Directus (Node.js + PostgreSQL)
Frontend: Appsmith (Low-code, SPA)
2. User Roles & Permissions
Role	Description	Permissions
Admin	System configuration & user management	Full CRUD on all modules, manage BU/Brand/Store hierarchy, manage system configs
Supervisor	Oversees projects and milestones	CRUD Project, BOQ, Vendor, Milestones; View Audit Log
Engineer	Executes and updates tasks at site	R/U Checklist & assigned tasks
Purchaser	Handles purchasing & vendors	CRUD Vendor, Bidding Vendor, Purchase Orders
Vendor	External contractor	Upload bidding docs, update progress if assigned
Viewer	Read-only	Read-only access to dashboard and reports
3. Core Functional Modules
3.1. System Configuration & Audit Log

Dynamic Project Status Management (Admin only)

Checklist per Status (auto-generate tasks when project status changes)

Email Templates Config (HTML/Markdown, with placeholders)

Audit Log: Full CRUD history (user, action, before/after values, timestamp)

BU/Brand/Store Hierarchy Config: Admin defines BU → Brand → Store structure

3.2. Project Management

Fields per Project:

Project Name

BU / Brand / Store (hierarchical relation)

Project Type: Project, CR, BAU

Budget Approved / Budget Actual

Vendor (main contractor)

Bidding Vendors (multi-relation)

Milestones (Inbound, Grand Opening, Acceptance…)

BOQ (linked, with versioning)

Status (dynamic, configurable)

Functions:

Create / Update / Archive Project

Manage Milestones (add/remove flexible milestones per project)

Attach Vendors (main + bidding)

Track Budget (approved vs actual, compare variance)

Store History of Changes (BOQ updates saved as versions)

3.3. Dashboard & Task Tracking

KPI Dashboard: Active projects, % completion, overdue tasks, budget variance

Status Tracking View: Group projects by current status (Kanban/Gantt style)

Engineer Checklist: Engineer marks checklist items complete (auto updates project progress)

Notification System: Email/in-app notification for tasks due in 24h or overdue

3.4. BOQ (Bill of Quantity) & Device Management

BOQ Fields:

Item Code, Item Name, Unit, Quantity, Unit Price, Model, Notes

Version No (auto increment)

Linked to Project

Functions:

CRUD BOQ per Project

Versioning: Any update saves as new BOQ version

Export to Excel/CSV

Trigger Notifications when critical fields change (Model, Quantity, ETA)

3.5. Vendor & Purchasing

Vendor Fields:

Name, Address, Tax Code, Contact Info

Functions:

CRUD Vendor (approved vendors)

CRUD Bidding Vendors (submit quotation, upload docs)

Manage Purchase Orders (PO) from BOQ → assign to vendor

Track Delivery ETA vs Actual

Notification Trigger when ETA changes

4. Non-Functional Requirements

Scalability: ≥ 50 concurrent users, ≥ 100 active projects

Security: RBAC, password encryption, audit log mandatory

Performance: API < 500ms, UI load < 3s

Flexibility: Milestones, Project Type, BU/Brand/Store, BOQ, Vendors are dynamic (add/edit/remove without code change)

5. Database Schema (ERD)
erDiagram
    BU ||--o{ Brand : contains
    Brand ||--o{ Store : contains
    Store ||--o{ Project : manages
    Project ||--o{ Milestone : has
    Project ||--o{ BOQ : includes
    Project ||--o{ Vendor : uses
    Project ||--o{ BiddingVendor : bids
    Vendor ||--o{ PurchaseOrder : provides
    BOQ ||--o{ BOQ_Version : tracks
    User ||--o{ Project : assigned_to
    User ||--o{ Checklist : performs

    BU {
      int id
      string name
    }
    Brand {
      int id
      string name
      int bu_id
    }
    Store {
      int id
      string name
      int brand_id
    }
    Project {
      int id
      string name
      enum type
      decimal budget_approved
      decimal budget_actual
      int store_id
      int vendor_id
      string status
    }
    Milestone {
      int id
      string name
      date due_date
      int project_id
    }
    BOQ {
      int id
      int project_id
      string item_code
      string item_name
      string unit
      decimal quantity
      decimal unit_price
    }
    BOQ_Version {
      int id
      int boq_id
      int version_no
      json details
    }
    Vendor {
      int id
      string name
      string tax_code
      string contact
    }
    BiddingVendor {
      int id
      int project_id
      string name
      decimal quotation
      string docs_url
    }
    PurchaseOrder {
      int id
      int vendor_id
      int project_id
      date eta
      date actual_delivery
    }
    User {
      int id
      string username
      string role
    }
    Checklist {
      int id
      int project_id
      int user_id
      string task
      boolean completed
    }