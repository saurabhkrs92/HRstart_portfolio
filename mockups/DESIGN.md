# UI Mockup Designs: HRstart

This folder contains high-fidelity, interactive, glassmorphic enterprise UI mockups created using **Stitch** for **HRstart** (the Holistart HR Onboarding/Offboarding Process System).

The screens are styled with a clean, modern corporate light theme using **Inter** typography, subtle elevation shadows, and a primary brand color of **Teal (#0097A7)**, complemented by status-based semantic colors (Green, Amber, Red).

---

## Interactive Mockup Screens

### 1. Manager Onboarding Dashboard
*   **Filename:** [1_manager_onboarding_request.html](./1_manager_onboarding_request.html)
*   **Description:** The primary workspace for Managers to oversee their team's hiring and onboarding lifecycle.
*   **Key UI Features:**
    *   **Side Navigation Bar:** Access to Home, MRF Requests, Onboarding, and Asset Approvals.
    *   **KPI Tiles:** Four color-coded summary cards showing counts for Pending MRFs, Active Onboardings, Offer Letter Pending, and Joining This Week.
    *   **Data Table:** Comprehensive list of current onboarding requests with status badges (e.g. *Approved/Sent to HR*, *Pending LOB Approval*, *Onboarded*) and contextual action buttons (View, Edit).
    *   **Global Controls:** Teal primary button to "+ Create New MRF" and a search bar.

---

### 2. HR Employee Management Dashboard
*   **Filename:** [2_hr_employee_management.html](./2_hr_employee_management.html)
*   **Description:** The dashboard where HR Executives verify candidate credentials, configure salary structures, and trigger offer letters.
*   **Key UI Features:**
    *   **Verification Table:** Detailed pipeline showing candidate names, cost centers, verification states (Verified, Not Verified, Dispute), and offer statuses.
    *   **Verification Panel:** A dedicated side drawer for document audits (Aadhaar, PAN, Bank Details, UAN/ESIC verification checklists) to verify or flag disputes.
    *   **HR Action Bar:** Options to trigger verification workflows and compile salary details.

---

### 3. IT Asset Allocation Workflow
*   **Filename:** [3_asset_allocation_workflow.html](./3_asset_allocation_workflow.html)
*   **Description:** The provisioning queue used by IT Support to configure hardware and activate system credentials.
*   **Key UI Features:**
    *   **Asset Request Table:** Active queue matching requests to company entities (HLPL/HTSPL), locations, and Cost Centers.
    *   **Detailed Allocation Modal:** Pop-up workspace with:
        *   **24-Field Hardware Form:** Comprehensive inputs for computer configuration (CPU, RAM, Serial No., Adapter, Bag, Antivirus status).
        *   **Credential Setup:** Mandatory field to generate the Official Email ID.
        *   **Software Checklist:** Provisioning options for INSITE, DOPEX, D-talk, Holibook, and Holistart.

---

### 4. Offboarding Clearance Dashboard
*   **Filename:** [4_offboarding_clearance.html](./4_offboarding_clearance.html)
*   **Description:** The workflow dashboard for managing employee exits and tracking department-level clearance.
*   **Key UI Features:**
    *   **Exit Request Pipeline:** Lists departing employees, last working days, exit types (Resignation, Termination), and overall exit progress.
    *   **Exit Clearance Status Card:** Deep-dive clearance stepper tracking multi-department clearance states (IT Support, Office Admin, Finance, CRM, HR) with contextual remarks.
    *   **NOC Generator:** Status-aware "Generate NOC" button which remains disabled until 100% clearance progress is achieved across all departments.

---

## Design System Specifications

*   **Typeface:** Inter (Google Fonts)
*   **Colors:**
    *   **Primary Accent:** Teal (#0097A7)
    *   **Success state:** Green (#4CAF50)
    *   **Warning/Pending state:** Amber (#FF9800)
    *   **Danger/Alert state:** Red (#F44336)
    *   **Background:** Off-white/Light Gray (#F8FAFB)
    *   **Surfaces:** Pure White (#FFFFFF)
*   **Border Radius:** 8px (`rounded-md`) standard roundness.
*   **Elevation:** Level-1 diffuse shadows for cards (`0px 4px 6px rgba(0,0,0,0.02)`) and Level-3 backdrop blur overlays for modals.
