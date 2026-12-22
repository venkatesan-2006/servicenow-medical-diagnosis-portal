# Phase 4: Data Migration & Security

**Project:** Medical Diagnosis Center by Service Portal (ServiceNow)  
**Application Scope:** `x_2356251_medica_0` (Medical Diagnosis Center)  
**Owner:** Venkatesan M  
**Stories Covered:** Data Handling, Access Control

---

## 1. Overview

Phase 4 covers automated lifecycle notifications for appointment approvals and lab report creation (**Data Handling**) and verification of role-based table security using ServiceNow's auto-generated Access Control Lists (**Access Control**).

> **Scope note:** All records were created and verified in the instance's scoped application (`x_2356251_medica_0`), keeping configuration separate from the example scope prefix shown in the project guide (`x_1883080_medica_0`).

---

## 2. Data Handling — Email Notifications

Two email notifications (`sysevent_email_action`) were configured in addition to the Phase 3 `Appointment Confirmation Email`:

| Notification Name | Table | Trigger Condition | Active |
| :--- | :--- | :--- | :--- |
| `Approval Notifications` | `x_2356251_medica_0_appointment` | Record inserted or updated → `Approval Status` **changes to** `Approved` | `true` |
| `reportsNotifications` | `x_2356251_medica_0_report_table` | Record **inserted** → `Report number` **is not empty** | `true` |

### 2.1 Approval Notifications
- **Application:** Medical Diagnosis Center
- **Table:** `Appointment [x_2356251_medica_0_appointment]`
- **When to send:** `Record inserted or updated` (**Inserted** and **Updated** checked) with condition `Approval Status` **changes to** `Approved`
- **Who will receive:** `Patient.Email` under **Users/Groups in fields**, plus **Send to event creator** enabled
- **Subject:**

```text
Appointment Approved - ${number}
```

- **Message Body (plain text to prevent raw HTML tag output in Preview):**

```text
Hello,

Good news! Your diagnostic test appointment has been approved.

Appointment Number: ${number}
Test Name: ${test.test_name}
Scheduled Date: ${scheduled_date}
Time Slot: ${slot_time}
Approval Status: ${approval_status}

You can view your details anytime under My Appointments.
```

- **Preview Issue Diagnosed & Resolved:** Initial paste of raw HTML tags into the rich-text **Message HTML** field caused literal tags (`p`, `strong`, `br`) to appear in **Notification Preview**. Replaced the body with clean plain text so variables render properly without visible markup. *(In Preview against an existing `Pending` record, `${approval_status}` naturally shows `Pending` because Preview bypasses trigger conditions.)*

### 2.2 reportsNotifications
- **Application:** Medical Diagnosis Center
- **Table:** `Report Table [x_2356251_medica_0_report_table]`
- **When to send:** `Record inserted or updated` (**Inserted** checked, **Updated** unchecked) with condition `Report number` **is not empty**
- **Who will receive:** Patient email field under **Users/Groups in fields**, plus **Send to event creator** enabled
- **Subject:**

```text
Your Lab Report is Ready - ${report_number}
```

- **Message Body (plain text):**

```text
Hello,

Your diagnostic lab report has been generated and is now available.

Report Number: ${report_number}
Appointment: ${appointment}

Log in to the Medical Diagnosis Center portal and open Lab Reports to view it.
```

---

## 3. Access Control — Role-Based ACL Verification

ServiceNow automatically creates **4 default `record` ACLs** (`create`, `read`, `write`, `delete`) for every custom table. Per the **Access Control** story requirement, default ACLs were retained without creating unnecessary custom overrides—preventing unauthorized direct backend table access while users interact through the `/mdc` Service Portal.

### 3.1 Verified Table ACL Inventory (`sys_security_acl.list`)

Filtered by `Name starts with x_2356251_medica_0` (**16 of 16 records verified**):

| Table Name | Operations Verified | Decision Type | Type | Active |
| :--- | :--- | :--- | :--- | :--- |
| `x_2356251_medica_0_appointment` | `create`, `read`, `write`, `delete` | `Allow If` | `record` | `true` |
| `x_2356251_medica_0_diagnostic_test` | `create`, `read`, `write`, `delete` | `Allow If` | `record` | `true` |
| `x_2356251_medica_0_patient` | `create`, `read`, `write`, `delete` | `Allow If` | `record` | `true` |
| `x_2356251_medica_0_report_table` | `create`, `read`, `write`, `delete` | `Allow If` | `record` | `true` |

### 3.2 Spot-Check Details — `x_2356251_medica_0_appointment` (`read`)

| Field | Verified Value |
| :--- | :--- |
| **Name** | `x_2356251_medica_0_appointment` |
| **Application** | Medical Diagnosis Center |
| **Type / Operation** | `record` / `read` |
| **Decision Type** | `Allow If` |
| **Admin overrides** | `true` |
| **Active** | `true` |
| **Advanced** | `false` |
| **Protection policy** | `-- None --` |
| **Requires role** | `x_2356251_medica_0.appointment_user` |
| **Conditions** | Empty (Data Condition matches all **5** appointment records) |
| **Description** | Allow read for records in `x_2356251_medica_0_appointment`, for users with role `x_2356251_medica_0.appointment_user`. |

---

## 4. Verification Summary

- [x] `Approval Notifications` created in `Medical Diagnosis Center` scope and verified in Preview with clean plain-text formatting
- [x] `reportsNotifications` created in `Medical Diagnosis Center` scope on `x_2356251_medica_0_report_table`
- [x] All 16 default table ACLs (`4 tables × 4 operations`) confirmed active (`Allow If`, `record`, `Active = true`)
- [x] Read ACL role restriction spot-checked (`x_2356251_medica_0.appointment_user` + `Admin overrides`)

---

## 5. Next Steps (Before Phase 5 Export)

- [ ] Run final debug & UI polish pass (duplicate `$`, `.approval-pending` amber pill CSS, `Booked:` date fallback, `APT0001003` blank date/slot, raw HTML check on `Appointment Confirmation Email`, 2 sample `Report Tables` rows, and `Public = true` on all 4 portal pages)
- [ ] Verify application scope and publish one clean Update Set XML in **Phase 5: Deployment, Documentation & Final Presentation**
