# Phase 2: Backend Development & Configurations

## Overview
This document summarizes the backend data architecture, server-side automation logic, and initial catalog seeding completed for the **Medical Diagnosis Center** ServiceNow scoped application (`x_2356251_medica_0`).

---

## 1. Data Architecture (Custom Tables)

All tables were created and configured within the **`Medical Diagnosis Center`** application scope (`x_2356251_medica_0`):

| Table Label | System Name | Key Fields |
| :--- | :--- | :--- |
| **Patient** | `x_2356251_medica_0_patient` | `Patient ID`, `First Name`, `Last Name`, `Phone Number`, `Email`, `Gender`, `DateOf Birth`, `Address`, `User` |
| **Diagnostic Test** | `x_2356251_medica_0_diagnostic_test` | `Test Name`, `Test Code`, `Category`, `Test Duration`, `Price`, `Active`, `Description` |
| **Appointment** | `x_2356251_medica_0_appointment` | `Appointment Number`, `Patient`, `Test`, `Appointment Date`, `Time Slot`, `Status`, `Approval Status`, `Approved By`, `Approval Date`, `Rejection Reason`, `Total Amount`, `Refund Amount`, `Notes` |
| **Report Table** | `x_2356251_medica_0_report_table` | `Number`, `Report Number`, `Patient`, `Appointment`, `Report Date`, `Verified By`, `Report File`, `Findings` (HTML) |

### Form Layouts & Choices
- Configured clean form layouts for `Appointment` and `Report Table` using Form Design / Form Layout.
- Standardized choice lists for `Appointment.status` (`Scheduled`, `Confirmed`, `Completed`, `Cancelled`), `Appointment.approval_status` (`Pending`, `Approved`, `Rejected`), and `Diagnostic Test.category`.

---

## 2. Automation Logics (Business Rules)

Three server-side Business Rules were implemented on the **Appointment** (`x_2356251_medica_0_appointment`) table:

### 1. `Auto Populate Refund on Cancellation`
- **When to run:** `Before` Insert & Update | **Order:** `200`
- **Logic:** Triggers when `status === 'cancelled'`. Safely parses the ServiceNow Currency value from `total_amount`, applies a **10% cancellation deduction**, and populates `refund_amount` with **90%** of the total amount.
- **Sequencing Note:** Placed at Order `200` so it executes after `rejectionDetailsUpdation` (Order `100`) when an admin rejection automatically flips `status` to `cancelled`.

### 2. `Auto Create Report on Appt Complete`
- **When to run:** `After` Update | **Order:** `100`
- **Logic:** Triggers when `status` transitions to `completed`. Checks `x_2356251_medica_0_report_table` to prevent duplicate reports, generates a formatted `Report Number` (`RPT-YYYY-...`), and inserts a new report record linked to the `Patient` and `Appointment` with structured HTML `Findings` tailored to the test type (Blood/CBC, Urinalysis, or Imaging/General Diagnostic).

### 3. `rejectionDetailsUpdation`
- **When to run:** `Before` Update | **Order:** `100`
- **Logic:** Triggers whenever `approval_status` changes:
  - **Approved:** Populates `approved_by` and `approval_date`, sets `status` to `confirmed`, clears `rejection_reason`, and appends a timestamped approval entry to `notes`.
  - **Rejected:** Populates `approved_by` and `approval_date`, sets `status` to `cancelled`, populates a default `rejection_reason` if left blank, and appends a timestamped rejection entry to `notes`.

---

## 3. Sample Data Seeding (Background Script)

Executed a scoped Background Script in **`x_2356251_medica_0`** with duplicate-prevention checks (`test_code`) to seed **12 Diagnostic Tests** into `x_2356251_medica_0_diagnostic_test`:

| Code | Test Name | Price | Duration |
| :--- | :--- | :--- | :--- |
| `CBC-001` | Complete Blood Count (CBC) | $45.00 | 30 minutes |
| `LIP-002` | Lipid Profile | $60.00 | 30 minutes |
| `HBA-003` | HbA1c (Diabetes) | $70.00 | 30 minutes |
| `THY-004` | Thyroid Function Test (TFT) | $95.00 | 30 minutes |
| `LFT-005` | Liver Function Test (LFT) | $75.00 | 30 minutes |
| `KFT-006` | Kidney Function Test (KFT) | $65.00 | 30 minutes |
| `UR-007` | Urine Routine & Microscopy | $25.00 | 20 minutes |
| `XRY-008` | Chest X-Ray | $80.00 | 15 minutes |
| `ECG-009` | ECG (Electrocardiogram) | $55.00 | 20 minutes |
| `COV-010` | COVID-19 PCR Test | $120.00 | 45 minutes |
| `VIT-011` | Vitamin D Test | $55.00 | 30 minutes |
| `IRN-012` | Iron Studies | $50.00 | 30 minutes |

**Execution Result:** `Created: 12 | Skipped: 0 | Errors: 0`

---

## 4. Verification Summary
- Verified **Approved** and **Rejected** flows on a test Appointment (`Total Amount = $100.00`): confirmed `approved_by`, `approval_date`, `notes`, `rejection_reason`, `status` transitions, and automatic `refund_amount` calculation (`$90.00`).
- Verified **Completed** flow: confirmed automatic creation of a linked `Report Table` record with rendered HTML `Findings`.
- Cleaned up test Appointment and test Report records after verification.
- Verified all 12 seeded `Diagnostic Test` records in the application list view.
