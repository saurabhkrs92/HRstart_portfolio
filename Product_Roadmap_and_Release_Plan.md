# Product Roadmap & Release Plan: Holistart

## Overview
This document outlines the chronological product roadmap for Holistart — the enterprise HR Onboarding & Offboarding system. The roadmap covers the phased evolution from core onboarding to asset management, mobile approval, and the deboarding module.

---

## Roadmap Timeline

```mermaid
gantt
    title Holistart Product Roadmap
    dateFormat  YYYY-MM
    axisFormat  %b %Y
    
    section Phase 1 - Core Onboarding
    MRF Creation & Approval Chain       :done, p1a, 2022-01, 2022-03
    Onboarding Form & Candidate Link    :done, p1b, 2022-02, 2022-04
    Manager Detail Entry & LOB Approval :done, p1c, 2022-03, 2022-05
    HR Verification Workflow            :done, p1d, 2022-04, 2022-06
    Offer Letter & Salary Annexure      :done, p1e, 2022-05, 2022-07
    Bulk Onboarding (Excel Upload)      :done, p1f, 2022-06, 2022-08

    section Phase 2 - Asset Management
    IT Asset Allocation Module          :done, p2a, 2022-08, 2022-10
    Office Admin Asset Module           :done, p2b, 2022-09, 2022-11
    Employee Self-Service Asset Request :done, p2c, 2022-10, 2022-12
    Manager Asset Approval Window       :done, p2d, 2022-11, 2023-01

    section Phase 3 - Enhanced Features
    HAT Score Integration               :done, p3a, 2023-01, 2023-03
    UAN/ESIC Validation Integration     :done, p3b, 2023-02, 2023-04
    Dormant MRF & Onboarding Rules      :done, p3c, 2023-03, 2023-05
    Dashboard & Status Tiles            :done, p3d, 2023-04, 2023-06

    section Phase 4 - Deboarding
    Exit Initiation & Clearance Flow    :done, p4a, 2023-06, 2023-08
    Multi-Dept Clearance Engine         :done, p4b, 2023-07, 2023-09
    NOC Generation                      :done, p4c, 2023-08, 2023-10

    section Phase 5 - Mobile App
    Mobile Approval App (MRF)           :done, p5a, 2024-06, 2024-09
    Mobile Onboarding Approval          :done, p5b, 2024-08, 2024-11
    Auto-Escalation Logic               :done, p5c, 2024-09, 2024-12
    Mobile Reports & Analytics          :done, p5d, 2024-10, 2025-01
```

---

## Phase 1: Core Onboarding Engine

**Goal:** Digitize the end-to-end onboarding process from MRF to offer letter acceptance.

### Features Delivered

| Feature | Description | Priority |
| :--- | :--- | :--- |
| MRF Creation | Managers create Manpower Request Forms with position, department, cost center, and coworker type | Must Have |
| Multi-Level Approval | LOB Head → Management approval chain with DOPEX auto-escalation | Must Have |
| Candidate Onboarding Form | Unique link sent to candidate for self-service data entry (personal, documents, address) | Must Have |
| Manager Detail Entry | Salary, Tentative DOJ, Reporting Manager, and asset requirement input | Must Have |
| HR Verification | Checkbox-based verification of all candidate fields against uploaded documents | Must Have |
| Offer Letter Engine | System-set and Excel-upload annexure with auto-PDF generation (Holisol logo + digital signature) | Must Have |
| Email Automation | Auto-mail to candidate with offer letter; acceptance trigger to HR & Manager | Must Have |
| Bulk Onboarding | Excel upload for batch onboarding with same validation rules | Should Have |
| Role-Based Access | 11 roles with distinct module access and data visibility | Must Have |
| Role Switching | Side panel menu for users with multiple roles | Should Have |

### Key Metrics
- **Onboarding Cycle Time:** Reduced from ~15 days (manual) to ~3 days (digital)
- **Offer Letter Accuracy:** 99%+ via system-calculated annexures
- **Approval SLA Compliance:** 95%+ with DOPEX auto-escalation

---

## Phase 2: Asset Management & Provisioning

**Goal:** Centralize all IT and admin asset tracking with automated provisioning workflows.

### Features Delivered

| Feature | Description | Priority |
| :--- | :--- | :--- |
| IT Asset Window | Dedicated portal for IT to allocate laptops, desktops, email, DOPEX, INSITE, D-talk, Holibook, Holistart | Must Have |
| Laptop Configuration Modal | 24-field hardware configuration capture (CPU, RAM, SSD, warranty, peripherals) | Must Have |
| Office Admin Window | SIM card, data card, ID card allocation with detailed tracking | Must Have |
| Official Email Activation | On email allocation, personal email deactivated system-wide; user role upgrades to Employee | Must Have |
| Employee Asset View | Self-service view of all allocated assets with details | Should Have |
| Employee Asset Request | Additional asset request flow: Employee → Manager Approval → IT/Admin | Should Have |
| Asset Excel Download | Export all asset details per employee | Could Have |
| 2-Day SLA Tickets | Auto DOPEX tickets to IT/Admin with 2-day response SLA | Must Have |

---

## Phase 3: Enhanced Features

**Goal:** Integrate assessment scoring, compliance validation, and smart dormancy management.

### Features Delivered

| Feature | Description | Priority |
| :--- | :--- | :--- |
| HAT Score Integration | HAT Score text field + file upload during onboarding for hiring quality tracking | Must Have |
| CV/Resume Upload | Resume upload field in onboarding form | Should Have |
| UAN & ESIC Validation | Conditional mandatory fields based on Last Organization; portal links for validation | Must Have |
| Last Organization Logic | If Last Org added → UAN/ESIC mandatory; if not → fields disabled with tooltip | Must Have |
| Dormant MRF Rules | MRFs inactive 90+ days auto-archived to "Dormant MRF" module with logs | Should Have |
| Dormant Onboarding Rules | Onboardings inactive 90+ days auto-archived similarly | Should Have |
| Dashboard Tiles | Color-coded tiles: Onboarding Requests, New Coworkers, Joining This Month/Week, Assets, Pending Requests, Returns | Must Have |
| Super Admin User Cleanup | Auto-purge user data if dormant/not updated for 15 days | Could Have |

---

## Phase 4: Deboarding Module

**Goal:** Complete the employee lifecycle with systematic exit management.

### Features Delivered

| Feature | Description | Priority |
| :--- | :--- | :--- |
| Exit Initiation | Manager/HR triggers deboarding for departing employees | Must Have |
| Parallel Clearance Engine | Simultaneous clearance requests to IT, Office Admin, Finance, CRM, HR | Must Have |
| Asset Recovery Tracking | Verification of returned vs. outstanding hardware and system access | Must Have |
| NOC Generation | PDF No Objection Certificate generated only after all departments clear | Must Have |
| Employee Deactivation | System-wide data deactivation upon exit completion | Must Have |

---

## Phase 5: Mobile Approval App

**Goal:** Enable on-the-go approvals via a dedicated mobile-first application.

### Features Delivered

| Feature | Description | Priority |
| :--- | :--- | :--- |
| Mobile MRF Approval | Mobile-optimized MRF list, detail, and approval UI | Must Have |
| Mobile Onboarding Approval | Candidate review, document verification, asset allocation on mobile | Must Have |
| Auto-Escalation Logic | Salary > ₹35,000 auto-escalates to Director; no manual override | Must Have |
| Role-Based Mobile Views | Manager, LOB Head, Director see role-specific content | Must Have |
| Approval Statistics | Reports dashboard with approval volume, processing time, escalation frequency | Should Have |
| Touch-Optimized Design | 44px minimum touch targets; bottom navigation; card-based layouts | Must Have |

---

## MoSCoW Prioritization Summary

| Priority | Count | Examples |
| :--- | :--- | :--- |
| **Must Have** | 25 | MRF workflow, HR verification, offer letter, asset allocation, RBAC, mobile approval |
| **Should Have** | 8 | Bulk onboarding, employee self-service, dormant rules, role switching |
| **Could Have** | 3 | Asset Excel download, super admin cleanup, advanced analytics |
| **Won't Have (This Release)** | — | Payroll integration, multi-language support, offline mobile, external HRMS sync |

---

## Future Roadmap Considerations

| Feature | Description | Estimated Timeline |
| :--- | :--- | :--- |
| HRMS Integration | Sync with external HR systems (SAP SuccessFactors, Workday) | TBD |
| Advanced Analytics | Custom dashboards, predictive onboarding analytics, hiring funnel metrics | TBD |
| Native Mobile App | iOS/Android native app replacing current web-based mobile app | TBD |
| Multi-Entity Support | Support for multiple company entities beyond HLPL/HTSPL | TBD |
| Payroll Integration | Direct salary data flow to payroll systems | TBD |
