# Product Requirement Document (PRD): Holistart — Offboarding (Deboarding) Module

## 1. Product Overview

The Offboarding (Deboarding) module extends Holistart's employee lifecycle management to handle the complete exit process. When an employee leaves the organization — whether through resignation, termination, or contract completion — the system orchestrates a structured multi-department clearance workflow to ensure asset recovery, system access revocation, financial settlement, and compliance documentation.

---

## 2. User Roles in Offboarding

| Role | Offboarding Capabilities |
| :--- | :--- |
| **Manager** | Initiate exit process; confirm last working day; verify team-level handover. |
| **HR** | Coordinate overall exit; generate NOC; verify document completion; process final settlement triggers. |
| **IT Support** | Revoke system access (Email, DOPEX, INSITE, D-talk, Holibook, Holistart); recover IT hardware (laptop, desktop, peripherals). |
| **Office Admin** | Recover physical assets (SIM card, data card, ID card); revoke facility access. |
| **Finance** | Process final settlement; verify pending reimbursements; close cost center allocation. |
| **CRM** | CRM-specific exit clearance; client relationship handover verification. |
| **Super Admin** | View and manage all exit processes across the organization. |

---

## 3. Offboarding Lifecycle

```
[1. Exit Initiation (Manager / HR)]
        │
        ▼
[2. Clearance Requests Sent (Parallel to All Departments)]
        │
        ├── IT Support: System Access Revocation & Hardware Recovery
        ├── Office Admin: Physical Asset Recovery & Facility Access
        ├── Finance: Settlement Processing & Reimbursement Check
        ├── CRM: Client Handover Verification
        └── HR: Documentation & Compliance Check
        │
        ▼ (All Departments Cleared)
[3. NOC (No Objection Certificate) Generated]
        │
        ▼
[4. Final Settlement Processed]
        │
        ▼
[5. Employee Deactivated → Exit Complete ✓]
```

---

## 4. Functional Specifications

### 4.1 Exit Initiation
- Manager or HR initiates the deboarding process for an employee.
- System generates parallel clearance requests to all relevant departments.
- Each department receives the request in their respective window.

### 4.2 IT Clearance
- **System Access Revocation:** Email, DOPEX, INSITE, D-talk, Holibook, Holistart accounts deactivated.
- **Hardware Recovery Checklist:** Laptop/Desktop (with configuration verification against original allocation), adapters, keyboards, mice, external drives, pen drives, bags.
- **Verification:** IT marks each item as Returned/Not Returned with remarks.

### 4.3 Office Admin Clearance
- **Physical Asset Recovery:** SIM Card, Data Card, ID Card.
- **Facility Access:** Building access, parking pass revoked.
- **Verification:** Admin marks each item with return status.

### 4.4 Finance Clearance
- **Pending Reimbursements:** Verify and close all pending expense claims.
- **Final Settlement Calculation:** Based on last working day, pending leaves, and outstanding advances.
- **Cost Center Closure:** Remove employee from active cost center allocation.

### 4.5 CRM Clearance
- Verify client relationship handover is complete.
- Ensure no pending CRM tasks or open client tickets.

### 4.6 HR Final Processing
- **Document Verification:** Ensure all exit documents are signed and filed.
- **NOC Generation:** Once all departments have cleared, HR generates the No Objection Certificate.
- **Employee Deactivation:** Employee status set to Inactive; all system data deactivated.
- **Exit Interview:** Optional exit feedback capture.

### 4.7 Dormant Handling
- Offboarding requests inactive for 90+ days are auto-moved to "Dormant Offboarding" with timestamp logs.
- Visible in HR, Manager (for their team), and Super Admin windows.

---

## 5. NOC (No Objection Certificate)

### 5.1 NOC Form Contents
- Employee Name and EMP Code
- Department, Cost Center, and LOB
- Date of Joining and Last Working Day
- Department-wise clearance status with approver signatures
- Final clearance confirmation from HR

### 5.2 NOC Generation Rules
- NOC can only be generated after **all departments** have marked clearance as complete.
- System blocks partial NOC generation.
- NOC available as downloadable PDF with company branding.

---

## 6. Reporting & Audit Trail
- All offboarding actions logged with timestamp and user ID.
- Exit summary reports available for HR and Super Admin.
- Asset recovery tracking with return vs. outstanding counts.
- Average exit processing time metrics.
