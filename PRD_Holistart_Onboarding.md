# Product Requirement Document (PRD): Holistart — Onboarding Module

## 1. Product Overview & Vision

Holistart is the enterprise HR Onboarding engine built to streamline the complete employee hiring and onboarding lifecycle for a third-party logistics (3PL) enterprise. The product digitizes the journey from manpower requisition through multi-level management approval, candidate data collection, HR verification, offer letter generation, and IT/Admin asset provisioning — culminating in a fully onboarded employee with all system access and physical assets allocated.

**Live Application:** [https://holistart.holisollogistics.com](https://holistart.holisollogistics.com)

---

## 2. User Roles & Access Control (RBAC)

The system enforces strict role-based access control with 11 distinct roles, each with specific module access and data visibility constraints.

| Role | Access Level | Key Capabilities |
| :--- | :--- | :--- |
| **Super Admin** | Full Access | Access to all modules; view/edit all data except Salary details. User management, role assignment, and master configuration. |
| **Director** | Executive Access | View all onboarding requests; approve/reject MRF and onboarding at organizational level. |
| **LOB Head** | Business Unit Access | Approve/reject MRF requests and onboarding within their Line of Business. View team data. |
| **Manager** | Team Access | Create MRF requests; initiate onboarding; add salary, DOJ, and asset details; confirm employee joining; manage asset approval for team. |
| **HR** | Functional Access | Verify user data and documents; generate salary annexure and offer letter; assign EMP code; manage employee type classification. |
| **IT Support** | Asset Access | Access IT asset module only. Allocate laptops, desktops, email IDs, and system access (INSITE, DOPEX, D-talk, Holibook, Holistart). |
| **Office Admin** | Asset Access | Access admin asset module only. Allocate SIM cards, data cards, ID cards, and physical office assets. |
| **Finance** | Deboarding Access | Access deboarding module for final settlement and financial clearance. |
| **CRM** | Deboarding Access | Access deboarding module for CRM-specific exit clearance. |
| **Employee** | Self-Service | View own details and documents; view assigned assets; request additional assets from IT/Office Admin. |
| **User** | Pre-Onboarding | Created immediately when Manager inputs details. Fills onboarding form via shared link. Becomes Employee after official email assignment. |

### 2.1 Role Hierarchy & Window Switching
- Users can hold multiple roles simultaneously (e.g., Manager + LOB Head).
- Default login maps to the **highest role** in hierarchy: Director > LOB Head > Manager > Employee.
- A **Change Role** menu on the side panel allows switching between assigned roles.
- Each role switch loads that role's specific window, access permissions, and data scope.

---

## 3. Onboarding Lifecycle & State Transitions

The onboarding process follows a structured state machine with clear entry/exit criteria at each stage.

```
[1. MRF Creation (Manager)]
        │
        ▼ (Submit)
[2. MRF Approval (LOB Head / Management)]
        │
        ├── Rejected → Request Closed
        │
        ▼ (Approved)
[3. Onboarding Created → Link Sent to Candidate]
        │
        ▼ (User Form Filled & Submitted)
[4. Manager Adds Details (Salary, DOJ, Assets, Reporting Manager)]
        │
        ▼ (Submit to LOB Head)
[5. LOB Head Approval]
        │
        ├── Rejected → Back to Manager for Correction
        │
        ▼ (Approved → "Approved/Sent to HR")
[6. HR Verification & Document Check]
        │
        ├── Rejected → Dispute Raised → Back to Manager
        │
        ▼ (Verified)
[7. Salary Annexure Configuration (System-Set or Excel Upload)]
        │
        ▼
[8. Offer Letter Generation → Email to Candidate]
        │
        ▼ (Candidate Accepts Offer)
[9. Pre-Joining: 2-Day Reminder to Manager + Asset Prep Mail to IT/Admin]
        │
        ▼
[10. Manager Confirms Joining (Actual DOJ)]
        │
        ├── Not Joined → Reason (text) → Request Closed → Mail to HR
        │
        ▼ (Joined → Status: "Onboarded")
[11. Auto-Mail to HR → EMP Code Assignment]
        │
        ▼ (HR Inputs EMP ID → Submit)
[12. Auto-Request to IT & Office Admin (2-Day SLA) → Asset Allocation]
        │
        ▼ (Assets Provisioned → Request Closed)
[13. Employee Fully Onboarded ✓]
```

### 3.1 Dormant Rules (Phase 2)
- **Dormant MRF:** Inactive for 90+ days from creation date → auto-moved to "Dormant MRF" module.
- **Dormant Onboarding:** No action for 90+ days from last MRF status → auto-moved to "Dormant Onboarding" module.
- Logs visible in Manager, HR, and Super Admin windows with timestamps.

---

## 4. Functional Specifications: MRF (Manpower Request Form)

### 4.1 MRF Creation (Manager)
The Manager creates a Manpower Request Form specifying:
- Position title and department
- Cost Center and LOB
- Number of positions required
- **Coworker Type** (Dropdown): White Collar / Blue Collar

### 4.2 MRF Approval Chain
1. MRF routes to **LOB Head** for approval.
2. If not approved within **1 business day**, an automated **DOPEX ticket** is raised to the LOB Head.
3. DOPEX ticket auto-closes upon approval.

### 4.3 Mobile Approval (M-App)
- MRF approval also available via the **Holistart Mobile Approval App**.
- **Auto-Escalation:** Positions with salary > ₹35,000 automatically escalate to Director.
- Mobile-first responsive design optimized for 320px–428px viewports.

---

## 5. Functional Specifications: Onboarding User Details

### 5.1 User Data Collection Form
Once MRF is approved, the Manager initiates onboarding. A link is sent to the candidate to fill:
- Personal details (Name, Phone, Personal Email, Address)
- Document details (Aadhaar, PAN, Bank Account)
- **HAT Score** (text field) and HAT score file upload
- **CV/Resume** upload
- **Last Organization** name
  - If provided → UAN & ESIC fields become **mandatory**
  - If not provided → UAN & ESIC fields disabled (with tooltip: "To enable, add Last Organization Name")

### 5.2 Bulk Onboarding
All form changes (HAT Score, CV upload, Last Organization logic) apply identically to the **Bulk Onboarding** Excel upload workflow.

---

## 6. Functional Specifications: Manager Window

### 6.1 Onboarding Management
- Approved requests show status: **"Approved/Sent to HR"** on front table.
- **"Date of Joining"** renamed to **"Tentative Date of Joining"**.
- On Details View Page: Manager must update **Actual Date of Joining** when employee joins.

### 6.2 Joining Confirmation
**If Joined:**
1. Manager inputs Actual Joining Date (calendar field) & submits.
2. Status changes to **"Onboarded"**.
3. Auto-mail to HR with all details to create EMP ID.
4. Once HR inputs EMP ID & submits → auto-mail & DOPEX ticket to IT/Office Admin (2-day SLA) for asset allocation.
5. Request closed.

**If Not Joined:**
1. Manager enters Reason (text field).
2. Request closed.
3. Auto-mail to HR: "User Not Onboarded."

### 6.3 Asset Approval Menu
- New menu: **Asset Approval** for employees mapped under the Manager.
- Employees create additional asset requests → Manager approves → routes to respective IT/Office Admin.

---

## 7. Functional Specifications: HR Window

### 7.1 HR Verification Workflow
1. Approved onboardings appear under **Current Requests > Approved Onboardings**.
2. HR clicks **Verify** button → Verification Window opens.
3. HR checks each field individually with checkboxes against uploaded documents.
4. Edit buttons available for each entry to correct data.
5. **Validation Rules:**
   - All checks must be completed before verification.
   - Documents must be verified against user details.
   - If conflict found → HR can **Reject** with reason → routes back to Manager.
6. **UAN & ESIC Validation:** HR can validate/generate UAN and ESIC via portal links.
7. Once verified → HR can generate offer letter.

### 7.2 Offer Letter & Salary Annexure

#### Annexure Generation (Two Options):
1. **System-Set:** HR configures salary components directly in the system (current process).
2. **Excel Upload:** HR uploads pre-formatted annexure spreadsheet.

#### Annexure Rules:
- Components with value = **₹0** are automatically **excluded** from the offer letter.
- Number formats: **Two decimal places, comma-separated** (e.g., ₹12,50,000.00).

#### Offer Letter Generation:
1. HR clicks **Generate Offer Letter** → system prompts to edit salary details first.
2. HR updates Asset information, Joining Date (if needed), and clicks **Update**.
3. Navigate to Annexure window → update salary component details → click **Update**.
4. Click **Generate Offer Letter** → Offer letter window with annexure displays.
5. Two buttons:
   - **View Offer Letter:** Displays PDF with Holisol Logo + HR Digital Signature.
   - **Send Mail to Candidate:** Emails offer letter with annexure.
6. Status changes to **"Offer Letter Acceptance Pending"**.

#### Additional Notes:
- Multiple text fields for **additional Notes & Comments** below the annexure.
- Once candidate accepts → **Auto-mail trigger to HR & Manager**.

### 7.3 EMP Code Assignment
1. After Manager confirms joining → HR receives mail.
2. HR assigns **EMP Code** and marks **Employee Type**:
   - Core
   - Non-Core
3. Official email ID field removed (IT allocates this later).
4. After EMP ID set → automated asset allocation requests sent to IT/Office Admin.

### 7.4 Post-Onboarding Document Upload
After appointment letter submission, HR adds:
- Qualification Documents (multiple upload fields)
- Pay Slips (last 3 months)
- Joining Kit Form

---

## 8. Functional Specifications: Asset Management

### 8.1 Asset/System Mapping

| Asset/System | Type | Responsible Dept |
| :--- | :--- | :--- |
| ID Card | Asset | HR |
| SIM Card | Asset | Office Admin |
| Data Card | Asset | Office Admin |
| Laptop | Asset | IT |
| Desktop | Asset | IT |
| Email ID | System | IT |
| INSITE | System | IT |
| DOPEX | System | IT |
| D-talk | System | IT |
| Holibook | System | IT |
| Holistart | System | IT |

### 8.2 IT & Office Admin Asset Window (Asset Role)

**Table View Columns:**
Sr. No., Company Name (HLPL/HTSPL), Location, Name, Requested By, Manager Name, EMP Code, Department, Cost Center, LOB, Status, Created At, Date of Joining, Action.

**Status Values:**
- HR Verified / Pending for Asset
- Assets Allocated

**Actions:**
- **View:** See user details (except CTC and Documents).
- **Edit:** Asset allocation window.

### 8.3 Asset Allocation Details

**Laptop/Desktop Configuration:**
When checked, a modal appears to capture:
Computer Name, Serial No., Asset Type (Laptop/Desktop), Brand, Model, CPU, RAM, Hard Disk/SSD, Monitor (Desktop only), Adapter (Y/N), Keyboard (Y/N), Mouse (Y/N), External Drive (Y/N + details), Pen Drive (Y/N + details), Bag (Y/N), Antivirus (Y/N), OS (Y/N + details), Office (Y/N + details), Configured By, Warranty Start, Warranty End, Upgrade Hardware, License Software, Remarks.

**Email ID Allocation:**
- On check → mandatory field for Official Email ID.
- Personal email deactivated; official email appears everywhere in the system.

**SIM Card/Data Card Details:**
Service Provider, Phone Number, Type (Data/Voice), IMEI, SIM Number, Previous Possession, Remarks.

**Document Upload:**
- Document Type (text field) + Upload Field.

**Post-Submit:**
- All data updated with official email ID.
- Excel download of asset details available.
- Team can edit data at any time.

---

## 9. Functional Specifications: Employee Self-Service

### 9.1 Employee Window Sections
1. **Details:** All documents and user details.
2. **Asset Provided:** Currently allocated assets with details.
3. **Asset Request:** Create additional asset requests.

### 9.2 Additional Asset Request Flow
Employee selects:

| Asset | Department |
| :--- | :--- |
| Mouse | IT Support |
| Bag | IT Support |
| Pen Drive | IT Support |
| Hard Disk/SSD | IT Support |
| SIM Card | Office Admin |
| Data Card | Office Admin |
| Other (+ text field) | Both |

**Routing:**
1. Request goes to respective Manager's **Asset Approval** window.
2. Post Manager approval → routes to respective IT/Office Admin request window.

---

## 10. Onboarding Details Page

### 10.1 Information Display
- Show document numbers for Aadhaar, PAN, and Bank Account in the **Other Details** tab.
- If no assets selected, display: **"No assets provided"**.

---

## 11. Super Admin Capabilities

### 11.1 User Management
- **User Management Page** displays ALL USERS table with columns: Action, ID, Name, EMP ID, Role, Email, Phone, Department, Cost Center, LOB, Active Status, Created At, Date of Joining.
- **Edit button** shows user data with option to Change/Assign roles.
- **Auto-Cleanup:** All user data purged if dormant/not updated for 15 days.

### 11.2 Edit Request Capabilities
- Super Admin can edit **all fields** across any onboarding request.
- Reporting Manager field: dropdown of existing onboarded employees (Emp Code - Emp Name).
