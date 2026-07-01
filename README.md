# Holistart: Enterprise HR Onboarding & Offboarding System

*   **Live Application:** [https://holistart.holisollogistics.com](https://holistart.holisollogistics.com)

Holistart is a purpose-built Enterprise HR Onboarding and Offboarding (Deboarding) System designed for a leading third-party logistics (3PL) and supply chain solutions provider managing 5,000+ employees across multiple locations, business lines, and cost centers. Over a multi-phase product lifecycle, the platform evolved from a basic employee onboarding tracker into a comprehensive human capital lifecycle engine — automating manpower requisition, multi-level approval chains, offer letter generation with dynamic salary annexures, IT and admin asset provisioning, HAT (Hiring Assessment Tool) score tracking, and multi-department exit clearance workflows.

---

## The Problem

For a large-scale logistics enterprise with thousands of employees distributed across warehouses, fulfillment centers, corporate offices, and field operations, the onboarding and offboarding processes were historically managed through fragmented spreadsheets, email chains, and manual handoffs. This created critical operational pain points:

*   **Slow Onboarding Cycles:** Manual approval chains between Managers, LOB Heads, and HR delayed new hire readiness by weeks.
*   **Error-Prone Offer Letters:** Salary annexures were manually prepared in Excel, leading to frequent calculation errors and inconsistent formatting across departments.
*   **Asset Tracking Gaps:** IT hardware (laptops, desktops, SIM cards) and system access (email, DOPEX, INSITE, Holibook) were provisioned ad-hoc with no centralized tracking, resulting in lost assets and security risks upon employee exit.
*   **Compliance Risks:** Missing documentation (Aadhaar, PAN, UAN, ESIC) and incomplete verification workflows exposed the organization to regulatory compliance risks.
*   **No Exit Accountability:** The offboarding process lacked systematic clearance tracking across departments (IT, Finance, HR, Office Admin), leading to unreturned assets and incomplete settlements.

---

## Core Value Propositions

### 1. Digital Manpower Requisition & Multi-Level Approval
Replaces email-based hiring requests with a structured MRF (Manpower Request Form) workflow:
*   Managers create MRFs with role details, department, cost center, and coworker type (White Collar / Blue Collar).
*   Automated routing to LOB Head and Management for approval.
*   Auto-escalation via DOPEX ticketing if approval pending beyond 1 business day.

### 2. Automated Offer Letter & Salary Annexure Engine
Eliminates manual offer letter preparation:
*   **System-Set Annexure:** HR configures salary components directly in the system with auto-calculation of CTC breakdown.
*   **Excel Upload:** HR can upload a pre-formatted annexure spreadsheet for complex compensation structures.
*   **Zero-Value Filtering:** Components with ₹0 value are automatically excluded from the final offer letter.
*   **PDF Generation:** Branded offer letters with company logo and digital HR signature, auto-emailed to candidates.

### 3. Comprehensive IT & Admin Asset Lifecycle Management
Tracks every physical and digital asset from provisioning to recovery:
*   **Physical Assets:** Laptop/Desktop (with detailed config: CPU, RAM, SSD, warranty dates), SIM Cards, Data Cards, ID Cards.
*   **System Access:** Email ID, INSITE, DOPEX, D-talk, Holibook, Holistart.
*   **Employee Self-Service:** Employees can request additional assets, routed through Manager approval to respective IT/Office Admin teams.
*   **Exit Recovery:** Systematic asset return verification during offboarding.

### 4. HAT (Hiring Assessment Tool) Score Integration
Embeds pre-hiring assessment scores directly into the onboarding workflow:
*   HAT Score field captured during onboarding.
*   Score file upload capability for documentation.
*   Enables data-driven hiring quality tracking across departments.

### 5. Multi-Department Exit Clearance Engine
Digitizes the entire offboarding process with department-wise clearance:
*   Parallel clearance requests to IT, HR, Finance, CRM, and Office Admin.
*   NOC (No Objection Certificate) generation.
*   Asset return verification with audit trail.

---

## Product Metrics & Business Impact

> [!NOTE]
> *Instructions for PM:* Update the placeholder numbers highlighted in **bold** below once the actual data is ready.

*   **Onboarding Cycle Time:** Reduced by **==[PM Update: X]%==** (e.g., from 15 days to 3 days) by digitizing MRF approvals, HR verification, and automated offer letter generation.
*   **Offer Letter Accuracy:** Reached **==[PM Update: X]%==** accuracy via system-calculated salary annexures, eliminating manual Excel errors.
*   **Asset Recovery Rate:** Improved to **==[PM Update: X]%==** through systematic exit clearance tracking, reducing lost hardware and unauthorized system access.
*   **Compliance Documentation:** Achieved **==[PM Update: X]%==** document completion rate (Aadhaar, PAN, UAN, ESIC) via mandatory HR verification workflow.
*   **Total Employees Onboarded:** Successfully processed **==[PM Update: X]==** employee onboardings through the platform.

---

## System Architecture & Data Flow

```mermaid
graph TD
    A["MRF Creation (Manager)"] -->|1. Submit Request| B["LOB Head / Management Approval"]
    B -->|2. Approved| C["Onboarding Link Sent to Candidate"]
    C -->|3. User Form Submitted| D["Manager Adds Details (Salary, DOJ, Assets)"]
    D -->|4. Submit to LOB Head| E["LOB Head Approval"]
    E -->|5. Approved → Send to HR| F["HR Verification & Document Check"]
    F -->|6a. Verified → Generate Annexure| G["Offer Letter Generation & Email"]
    F -->|6b. Rejected → Dispute| D
    G -->|7. Candidate Accepts| H["Manager Confirms Joining (Actual DOJ)"]
    H -->|8. Joined → Mail to HR| I["HR Assigns EMP Code"]
    I -->|9. EMP Code Set → Auto Request| J["IT & Office Admin Asset Allocation"]
    J -->|10. Assets Provisioned| K["Employee Onboarded ✓"]
    
    K -.->|Exit Initiated| L["Offboarding / Deboarding"]
    L -->|11. Multi-Dept Clearance| M["NOC & Asset Recovery"]
    M -->|12. Clearance Complete| N["Final Settlement ✓"]

    style A fill:#4CAF50,color:#fff
    style K fill:#2196F3,color:#fff
    style N fill:#FF9800,color:#fff
```

---

## Portfolio Artifacts Directory

This repository contains the formalized portfolio of documents created for this project:

1.  **[Onboarding PRD](./PRD_Holistart_Onboarding.md):** Deep-dive requirements for the onboarding lifecycle — MRF, approval chains, HR verification, offer letter generation, asset provisioning, and HAT score integration.
2.  **[Offboarding PRD](./PRD_Holistart_Offboarding.md):** Functional specification for the deboarding module — exit initiation, multi-department clearance, NOC generation, and asset recovery.
3.  **[User Stories & Acceptance Criteria](./User_Stories_and_Acceptance_Criteria.md):** Detailed Gherkin-syntax stories for developers and QA engineers covering all key workflows.
4.  **[Product Roadmap & Release Plan](./Product_Roadmap_and_Release_Plan.md):** Chronological roadmap from Phase 1 through Phase 2, MoSCoW prioritization, and feature backlog.
5.  **[Competitive Analysis & Product Strategy](./Competitive_Analysis_and_Product_Strategy.md):** Build vs. Buy analysis benchmarking against BambooHR, Darwinbox, Keka HR, and Zoho People.
6.  **[High-Fidelity UI Mockups](./mockups/):** HTML/CSS/JS design prototypes for the Manager Onboarding Form, HR Dashboard, Asset Allocation Workflow, and Offboarding Clearance screens.

---

## Technology Stack & Deployment

*   **Backend:** Laravel 6.20.44 (PHP 7.2)
*   **Database ORM:** Doctrine/DBAL 2.13
*   **Excel Processing:** Maatwebsite/Excel 3.1 (for bulk onboarding and salary annexure uploads)
*   **Frontend:** HTML5, CSS3 (Bootstrap framework), jQuery
*   **Code Versioning:** GitLab (branching, code review, merge requests)
*   **Integrations:** DOPEX (SLA ticketing), Email triggers (automated notifications), INSITE, D-talk, Holibook
*   **Environments:** Local (development) → Test (internal staging/QA) → Live (AWS hosting)
