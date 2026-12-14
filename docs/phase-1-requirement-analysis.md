# Phase 1: Requirement Analysis & Planning — Medical Diagnosis Center (ServiceNow)

## 1. Business Objectives
- Digitize and streamline medical diagnosis center operations through the ServiceNow Platform and Service Portal.
- Provide online registration, real-time diagnostic test and slot visibility, automated appointment confirmations, and digital report access.
- Improve operational efficiency with slot validation, duplicate-booking prevention, workflow approvals/status tracking, optional payments, reporting, and lab resource optimization.

## 2. Functional Scope
- **Patient / Service Portal Features:** Book diagnostic tests, upload prescriptions, make online payments, download test reports, receive notifications, and cancel or reschedule appointments.
- **Management & Oversight Features:** Approve special or high-value tests, monitor operational performance, view dashboards/analytics, manage staff access/permissions, and handle escalations/cancellations.
- **Platform & Admin Features:** Configure tables/forms/fields, Flow Designer workflows, Service Portal widgets/pages, ACLs, integrations, and notifications.

## 3. Stakeholder Mapping
- **Primary Stakeholders:** Patients/requesters booking tests, uploading prescriptions, paying online, downloading reports, receiving notifications, and cancelling/rescheduling appointments.
- **Secondary Stakeholders:** Reviewers/managers approving special/high-value tests, monitoring performance and dashboards/analytics, managing staff access/permissions, and handling escalations/cancellations.
- **Technical Stakeholders:** ServiceNow admins/developers configuring tables, forms, fields, Flow Designer workflows, Service Portal widgets/pages, ACLs, integrations, and notifications.

## 4. Execution Roadmap (Target: Complete Before December 31, 2026)
1. **Requirement Gathering & Analysis:** Stakeholder alignment (Patients, Lab Staff, Admin), functional/non-functional requirements, booking lifecycle & report management process, business rules (slot limits, cancellation policy, payment rules), and scope/phases -> Requirement Specification Document (RSD).
2. **Service Portal UI Design:** Responsive Service Portal UI with custom widgets for Test Booking, My Appointments, Report Download, and Payment Page, plus form validations and input controls -> Configured Service Portal with working UI components.
3. **Availability & Booking Logic Implementation:** Custom tables (Patients, Test Booking, Reports, Payments), real-time slot validation, overlap prevention, business rules (slot capacity, advance booking limits, cancellation restrictions), and server-side validation scripts -> Functional and validated booking system.
4. **Approval Workflow Setup:** Flow Designer workflow across stages (Requested, Pending Approval, Confirmed, Sample Collected, Processing, Completed, Report Available), optional manager approval for special tests, and delay escalation logic -> Automated and tested workflow.
5. **Notification & Email Template Design:** Email templates for booking confirmation, approval/rejection, payment confirmation, report availability, and cancellation/refund notification, plus record-update triggers -> Automated notification system.
6. **User Acceptance Testing (UAT):** End-to-end testing of booking logic, workflow transitions, payment calculations, and role-based access control, defect fixes, and sign-off -> UAT Sign-off Document.
7. **Production Deployment:** Application migration via Update Sets, target instance validation, smoke testing, performance/feedback monitoring, and post-deployment support -> Live Medical Diagnosis Center Application.
