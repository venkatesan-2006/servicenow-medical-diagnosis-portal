# Phase 3: UI/UX Development & Customization

**Project:** Medical Diagnosis Center by Service Portal (ServiceNow)  
**Application Scope:** `x_2356251_medica_0` (Medical Diagnosis Center)  
**Service Portal URL:** `https://<your-instance>.service-now.com/mdc`  
**Owner:** Venkatesan M  
**Stories Covered:** Interface Design, Navigation Flow

---

## 1. Overview

Phase 3 covers the patient-facing Service Portal (`/mdc`), custom widget logic for browsing tests and tracking appointments, end-to-end navigation flow testing, and automated confirmation email setup. It also documents the data/choice mismatches discovered during live testing and the small polish items queued for the final debug pass before Update Set export.

---

## 2. Service Portal Pages & Widgets

| Page ID | Page Purpose | Primary Widget |
| :--- | :--- | :--- |
| `test_catalog` | Browse diagnostic tests and start booking | Test Catalog |
| `appointment_booking` | Enter patient details, pick date/slot, submit booking | Appointment Booking |
| `my_appointments` | Track booked tests, filter by status, cancel or view reports | My Appointments (`my_appointments`) |
| `lab_reports` | View diagnostic lab reports for completed tests | Lab Reports |

---

## 3. Widget Implementation Highlights

### Appointment Booking
- Saves selected **`scheduled_date`** and **`slot_time`** values directly to `x_2356251_medica_0_appointment`.
- Initializes booking state fields using valid lowercase choice values:
  - `status`: `'scheduled'`
  - `approval_status`: `'pending'`
  - `payment_status`: `'pending'`

### My Appointments (`my_appointments`)
- **Server Script:**
  - Resolves matching patient records in `x_2356251_medica_0_patient` by `user` (`gs.getUserID()`) and `email`.
  - Collects appointments in `x_2356251_medica_0_appointment` created by the logged-in user (`sys_created_by`) or linked to their matched patient record(s).
  - Supports `cancel_appointment` with server-side ownership validation (`isOwner`), updating `status` to `'cancelled'`.
  - Enriches each card with diagnostic test metadata (`x_2356251_medica_0_diagnostic_test`), report availability check (`x_2356251_medica_0_report_table`), approver display name (`sys_user`), and parsed numeric `total_amount`.
- **Client Controller:**
  - Displays summary stat cards (**Total**, **Confirmed**, **Pending**, **Completed**) and filter tabs (**All**, **Pending**, **Confirmed**, **Completed**, **Cancelled**).
  - Supports keyword search (test name, appointment number, category) and sorting (**Newest First**, **Oldest First**, **By Status**).
  - Enables **Cancel** for `pending`, `scheduled`, and `confirmed` records; **View Report** when `has_report` is true; **View Details** modal; and **Book New Test** navigation back to `test_catalog`.
  - Maps status colors/icons, approval/payment labels, and category icons (`blood`, `urine`, `imaging`, `cardiology`, `neurology`, `genetics`, `pathology`).
- **HTML & CSS:**
  - Responsive layout (`@media (max-width: 768px)`) with color-coded left accent bars, status/approval pills, payment badges, notes callout, rejection reason banner, and modal detail grid.

---

## 4. Appointment Approval Status Choices

Verified active `approval_status` choice values on `x_2356251_medica_0_appointment` (no `requested` choice exists):

| Script Value | UI Label |
| :--- | :--- |
| `pending` | Pending |
| `approved` | Approved |
| `rejected` | Rejected |
| `cancelled` | Cancelled |
| `completed` | Completed |

---

## 5. Navigation Flow (Patient Journey)

1. Open the Service Portal at `https://<your-instance>.service-now.com/mdc`.
2. Browse the **Medical Test Catalog** (`test_catalog`) and click **Book Test** on a diagnostic test.
3. Fill in patient/user details, preferred date, and time slot on the **Appointment Booking** page (`appointment_booking`).
4. Complete the payment step and click **Submit**.
5. Verify the newly booked appointment appears on **My Appointments** (`my_appointments`) with matched stat/tab counts.
6. Verify the confirmation email is generated in **Email Logs** (`sys_email.list`). *(On a ServiceNow PDI, outbound messages typically remain in `send-ready` status inside the instance log rather than delivering to an external inbox.)*

---

## 6. Confirmation Email Notification

Created an email notification (`sysevent_email_action`) so every new appointment triggers a confirmation message:

- **Name:** `Appointment Confirmation Email`
- **Table:** `x_2356251_medica_0_appointment` (Appointment)
- **Application:** Medical Diagnosis Center
- **Active:** `true`
- **When to send:** Record inserted or updated → **Inserted** checked (no extra conditions)
- **Who will receive:** `Patient.Email` under **Users/Groups in fields** + **Send to event creator** enabled
- **Subject:**

```text
Appointment Confirmation - ${number}
```

- **Message HTML:**

```html
<p>Hello,</p>
<p>Your diagnostic test appointment has been booked.</p>
<p>
  <strong>Appointment Number:</strong> ${number}<br/>
  <strong>Test Name:</strong> ${test.test_name}<br/>
  <strong>Scheduled Date:</strong> ${scheduled_date}<br/>
  <strong>Time Slot:</strong> ${slot_time}<br/>
  <strong>Total Amount:</strong> ${total_amount}<br/>
  <strong>Status:</strong> ${status}
</p>
<p>You can track your booking anytime under My Appointments.</p>
```

---

## 7. Issues Diagnosed & Fixed

| Issue | Root Cause | Resolution |
| :--- | :--- | :--- |
| Blank date/time on new bookings | Field mapping issue in booking submission | Updated `Appointment Booking` Server script to save `scheduled_date` and `slot_time` properly |
| Invalid blue choice text (`pending` / `requested`) on `APT0001004` | Widget wrote `'pending'` / `'requested'` instead of valid table choices | Reverted `Appointment Booking` Server script to `status = 'scheduled'`, `approval_status = 'pending'`, `payment_status = 'pending'`, and updated `APT0001004` |
| **Pending** stat card vs. tab count mismatch (`2` vs. `0`) | Client script `c.stats[2]` counted `'pending' \|\| 'scheduled'`, while `c.tabs` and `c.filterAppointments` only checked `'pending'` | Updated `c.buildStats` and `c.filterAppointments` in `My Appointments` Client script to match `'pending' \|\| 'scheduled'` |
| No confirmation email generated on submit | Zero `sysevent_email_action` records existed for `x_2356251_medica_0_appointment` | Created `Appointment Confirmation Email`, removed extra `Patient` / `Patient.First Name` recipient entries (keeping only `Patient.Email`), and removed a trailing typo from the Subject line |

---

## 8. End-to-End Verification Results

Live portal verification on `/mdc?id=my_appointments` confirmed synchronized counts (**`5 Total` / `All 5`**, **`4 Pending` / `Pending 4`**, **`1 Completed` / `Completed 1`**, **`0 Confirmed`**):

| Appointment | Test / State | Verification Result |
| :--- | :--- | :--- |
| `APT0001002` | `Completed` / `Pending Approval` | **View Report** button displayed |
| `APT0001003` | COVID-19 PCR Test (`Scheduled` / `Pending Approval`) | Legacy record; blank date / `N/A` slot noted for cleanup |
| `APT0001004` | Urine Routine & Microscopy (`2026-12-20`, `11:00 AM - 11:30 AM`) | Fixed invalid choices; displays `Scheduled` / `Pending Approval` |
| `APT0001005` | HbA1c (Diabetes) (`2026-12-22`, `02:00 PM - 02:30 PM`) | Saved end-to-end; counts stayed synchronized |
| `APT0001006` | Kidney Function Test (KFT) (`2026-12-28`, `09:00 AM - 09:30 AM`) | Triggered email log record #62 (`Appointment Confirmation - APT0001006`, SMTP, `send-ready`) |

---

## 9. Known Items Parked for Final Debug Pass

These items will be cleaned up before completing **Phase 5** and exporting the final Update Set:

- [ ] Remove duplicate literal `$` next to the `fa-dollar` icon in `My Appointments` HTML meta chips
- [ ] Add `.approval-pending` alongside `.approval-requested` in `My Appointments` CSS for amber pill styling
- [ ] Update `My Appointments` Server script fallback status (`'pending'` → `'scheduled'`) and add `getValue('sys_created_on')` fallback for empty `Booked:` labels
- [ ] Backfill or clean up blank date / `N/A` slot on legacy test record `APT0001003`
- [ ] Review the 2 sample rows in `x_2356251_medica_0_report_table`
- [ ] Verify **`Public = true`** on all 4 portal pages (`test_catalog`, `appointment_booking`, `my_appointments`, `lab_reports`)
- [ ] Preview `APT0001006` email body in `sys_email.list` to verify every `${...}` variable resolves cleanly
- [ ] Confirm all configuration records (including the notification) are in the `Medical Diagnosis Center` scope and publish a single clean Update Set XML in Phase 5
