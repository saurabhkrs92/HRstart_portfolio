# User Stories & Acceptance Criteria: Holistart

## Overview
This document defines user stories with Gherkin-syntax acceptance criteria for the key workflows in Holistart — the HR Onboarding & Offboarding system.

---

## Epic 1: Manpower Requisition (MRF)

### US-1.1: Manager Creates MRF

**As a** Manager,
**I want to** create a Manpower Request Form specifying position details, department, cost center, and coworker type,
**So that** I can formally request headcount approval from my LOB Head.

```gherkin
Feature: MRF Creation

  Scenario: Manager creates a standard MRF
    Given I am logged in as a Manager
    When I navigate to the "Create MRF" page
    And I fill in Position Title, Department, Cost Center, LOB, and Number of Positions
    And I select Coworker Type as "White Collar" or "Blue Collar"
    And I click "Submit"
    Then the MRF is created with status "Pending Approval"
    And the LOB Head receives a notification for approval
    And the MRF appears in the Manager's "My Requests" list

  Scenario: Auto-escalation for non-approval
    Given an MRF has been pending for more than 1 business day
    When the system runs the escalation check
    Then a DOPEX ticket is automatically raised to the LOB Head
    And the ticket auto-closes when the MRF is approved or rejected
```

### US-1.2: LOB Head Approves/Rejects MRF

**As a** LOB Head,
**I want to** review and approve or reject MRF requests from my team,
**So that** approved positions can proceed to the onboarding process.

```gherkin
Feature: MRF Approval

  Scenario: LOB Head approves an MRF
    Given I am logged in as a LOB Head
    And there is a pending MRF from my business unit
    When I review the MRF details and click "Approve"
    Then the MRF status changes to "Approved"
    And the Manager is notified
    And the system enables onboarding creation for that MRF

  Scenario: LOB Head rejects an MRF
    Given I am logged in as a LOB Head
    When I click "Reject" on a pending MRF
    Then I must enter a rejection reason
    And the MRF status changes to "Rejected"
    And the Manager receives the rejection notification with reason
```

### US-1.3: Mobile MRF Approval with Auto-Escalation

**As a** Director,
**I want to** receive and approve auto-escalated high-salary MRF requests on my mobile device,
**So that** critical hiring decisions are not delayed.

```gherkin
Feature: Mobile MRF Auto-Escalation

  Scenario: MRF auto-escalated to Director for high salary
    Given an MRF has a maximum salary greater than ₹35,000
    When the MRF is submitted for approval
    Then the system automatically escalates it to the Director
    And the MRF shows an "Escalated" badge on the Director's mobile dashboard
    And the Director can view complete salary details
    And the Director can approve or reject with reason

  Scenario: Director approves escalated MRF on mobile
    Given I am logged in to the Holistart Mobile App as a Director
    When I tap on an escalated MRF and review full details
    And I tap "Approve"
    Then the MRF status changes to "Approved"
    And the Manager receives approval notification
```

---

## Epic 2: Onboarding Workflow

### US-2.1: Manager Initiates Onboarding

**As a** Manager,
**I want to** initiate the onboarding process for an approved position,
**So that** the candidate can fill their details via a shared link.

```gherkin
Feature: Onboarding Initiation

  Scenario: Manager creates onboarding after MRF approval
    Given an MRF has been approved by the LOB Head
    When I click "Create Onboarding" for that MRF
    Then a User record is created immediately
    And the User appears in the User list
    And a unique onboarding form link is generated
    And the link is sent to the candidate's personal email

  Scenario: Candidate fills the onboarding form
    Given I received an onboarding link from the Manager
    When I open the link and fill in personal details, documents, HAT Score, and CV
    And I submit the form
    Then the Manager receives notification that the form is submitted
    And my status changes to "User Form Submitted"
```

### US-2.2: Manager Adds Salary and Employment Details

**As a** Manager,
**I want to** add salary, date of joining, reporting manager, and asset requirements after the candidate fills the form,
**So that** the onboarding can proceed to LOB Head approval.

```gherkin
Feature: Manager Detail Entry

  Scenario: Manager completes onboarding details
    Given a candidate has submitted their user form
    When I open the onboarding details as a Manager
    And I enter CTC details, Tentative Date of Joining, and Reporting Manager
    And I select required Assets (Email ID, INSITE, DOPEX, D-talk, Holibook, Holistart)
    And I submit to LOB Head
    Then the onboarding request routes to the LOB Head for approval
    And the status changes to "Pending LOB Approval"
```

### US-2.3: HR Verifies and Generates Offer Letter

**As an** HR Executive,
**I want to** verify candidate details, configure the salary annexure, and generate a branded offer letter,
**So that** the candidate receives an accurate, professional offer.

```gherkin
Feature: HR Verification and Offer Letter

  Scenario: HR verifies candidate data
    Given an onboarding request has been approved by the LOB Head
    And the request appears under "Approved Onboardings > Current Requests"
    When I click the "Verify" button next to the candidate
    Then the Verification Window opens with all user details
    And I can check each field individually with a checkbox
    And I can edit any field using the edit button
    And I must verify documents against provided uploads

  Scenario: HR rejects verification
    Given I am verifying a candidate's details
    When I find conflicting information in the documents
    And I click "Reject" and enter the rejection reason
    Then the request routes back to the Manager for correction
    And the status changes to "Dispute Raised"

  Scenario: HR generates offer letter with system-set annexure
    Given the candidate data has been verified
    When I click "Generate Offer Letter"
    Then the system prompts me to edit salary details
    And I update asset information and joining date
    And I navigate to the Annexure window
    And components with ₹0 value are automatically excluded
    And all numbers display in two-decimal, comma-separated format
    And I click "Generate Offer Letter"
    Then a PDF offer letter is generated with Holisol Logo and HR Digital Signature
    And I can click "Send Mail to Candidate" to email the offer
    And the status changes to "Offer Letter Acceptance Pending"

  Scenario: Candidate accepts the offer
    Given the candidate has received the offer letter email
    When the candidate accepts the offer through the system
    Then an automated mail is triggered to HR and Manager
    And the status changes to "Offer Accepted"
```

---

## Epic 3: Joining & Asset Allocation

### US-3.1: Manager Confirms Employee Joining

**As a** Manager,
**I want to** confirm whether the candidate has joined on the expected date,
**So that** the system can trigger HR and asset allocation workflows.

```gherkin
Feature: Joining Confirmation

  Scenario: Candidate joins on the expected date
    Given the onboarding is in "Offer Accepted" status
    When I open the Details View page
    And I enter the Actual Date of Joining in the calendar field
    And I click "Submit"
    Then the status changes to "Onboarded"
    And an auto-mail is sent to HR with all details to create the EMP Code
    And a reminder was triggered 2 days before the Tentative DOJ

  Scenario: Candidate does not join
    Given the onboarding is in "Offer Accepted" status
    When I select "Not Joined"
    And I enter the reason in the text field
    Then the request is closed
    And an auto-mail is sent to HR stating "User Not Onboarded"
```

### US-3.2: IT Allocates System Assets

**As an** IT Support Executive,
**I want to** allocate laptops, email IDs, and system access to newly onboarded employees,
**So that** they have all tools ready on their first day.

```gherkin
Feature: IT Asset Allocation

  Scenario: IT allocates a laptop with full configuration
    Given an asset request has been generated for a new employee
    When I navigate to the Asset Window
    And I check the "Laptop" checkbox
    Then a configuration modal appears
    And I fill in: Computer Name, Serial No., Brand, Model, CPU, RAM, SSD,
        Monitor, Adapter, Keyboard, Mouse, External Drive, Pen Drive,
        Bag, Antivirus, OS, Office, Configured By, Warranty Start/End,
        Upgrade Hardware, License Software, and Remarks
    And I click "Submit"
    Then the laptop is marked as allocated

  Scenario: IT assigns official email ID
    Given I am allocating assets for a new employee
    When I check the "Email ID" checkbox
    Then a mandatory field appears for Official Email ID
    And I enter the official email
    And upon submission, the personal email is deactivated
    And the official email replaces it everywhere in the system
    And the User's role upgrades from "User" to "Employee"

  Scenario: IT completes all allocations
    Given all requested assets and system access have been allocated
    When I click "Submit" on the asset allocation form
    Then the employee's status changes to "Assets Allocated"
    And a confirmation is sent to the Manager and HR
    And the request is marked as closed
```

---

## Epic 4: Employee Self-Service

### US-4.1: Employee Requests Additional Assets

**As an** Employee,
**I want to** request additional IT or office assets through the system,
**So that** my requests follow proper approval channels.

```gherkin
Feature: Employee Asset Request

  Scenario: Employee requests a new mouse from IT
    Given I am logged in as an Employee
    When I navigate to "Asset Request"
    And I select Department: "IT Support"
    And I select Asset: "Mouse"
    And I click "Create Request"
    Then the request is routed to my Manager's "Asset Approval" window

  Scenario: Manager approves and IT fulfills
    Given an employee asset request is pending in my Asset Approval queue
    When I review and click "Approve"
    Then the request routes to the IT Support request window
    And IT can allocate the asset and close the request
```

---

## Epic 5: Offboarding / Deboarding

### US-5.1: Multi-Department Exit Clearance

**As an** HR Executive,
**I want to** initiate the offboarding process and track clearance from all departments,
**So that** the employee exit is compliant and all assets are recovered.

```gherkin
Feature: Offboarding Clearance

  Scenario: HR initiates offboarding
    Given an employee exit has been confirmed
    When I initiate the deboarding process
    Then parallel clearance requests are sent to IT, Office Admin, Finance, CRM, and HR
    And each department sees the request in their respective window

  Scenario: IT clears system access and recovers hardware
    Given I received an offboarding clearance request
    When I revoke all system access (Email, DOPEX, INSITE, D-talk, Holibook, Holistart)
    And I verify all hardware returns against the original allocation record
    And I mark each item as "Returned" or "Not Returned"
    And I submit my clearance
    Then my department clearance status changes to "Cleared"

  Scenario: All departments clear and NOC generated
    Given all departments have marked their clearance as "Cleared"
    When HR reviews the complete clearance status
    Then HR can generate the NOC (No Objection Certificate) as a PDF
    And the employee status is set to "Inactive"
    And all employee data is deactivated in the system
```

---

## Epic 6: Role Switching

### US-6.1: User Switches Between Roles

**As a** user with multiple roles (e.g., Manager + LOB Head),
**I want to** switch between my assigned roles,
**So that** I can access the specific window and data for each role.

```gherkin
Feature: Role Switching

  Scenario: User with dual roles switches from Manager to LOB Head
    Given I am logged in and have roles "Manager" and "LOB Head"
    And I am currently in the Manager window (default by hierarchy)
    When I click "Change Role" on the side menu panel
    And I select "LOB Head"
    Then the LOB Head window loads with LOB Head access and data
    And I can only see data pertaining to my LOB Head responsibilities
```
