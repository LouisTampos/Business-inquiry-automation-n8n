# Project Scope — Lead Intake & Management Automation

## 1. Project Information

**Project:** Project 01 — Business Inquiry & Lead Management Automation

**Business:** ClearNest Home Services

**Industry:** Residential Cleaning Services

## 2. Project Objective

Build an automated lead management system using n8n to capture, validate, store, and process customer inquiries.

The system will notify the business owner about new leads and send customer acknowledgements when the required conditions are satisfied.

## 3. Technology Stack

- n8n — Workflow automation
- Docker — Local hosting environment
- Google Sheets — Lead tracking and storage
- Email — Notifications and customer acknowledgements
- GitHub — Documentation, version control, and workflow backups

## 4. Inquiry Form Fields

| Field | Requirement |
|---|---|
| Customer name | Required |
| Email address | Required |
| Phone number | Optional |
| Service requested | Required |
| Message | Required |
| Email consent | Required for customer acknowledgement |

## 5. Initial Lead Statuses

1. New
2. Needs Review
3. Contacted
4. Qualified
5. Not a Fit
6. Closed

## 6. Version 1 — Included Features

- Customer inquiry capture
- Input validation
- Duplicate protection
- Google Sheets integration
- Business-owner email notifications
- Conditional customer acknowledgement
- Incomplete inquiry review handling
- Error logging and reporting
- Testing documentation
- Workflow export and backup

## 7. Version 1 — Excluded Features

- AI chatbot
- AI sales agent
- Automatic quotations
- Payment processing
- Appointment booking
- CRM integrations
- SMS and WhatsApp
- Advanced analytics dashboards

## 8. Acceptance Criteria

1. Valid inquiries are captured successfully.
2. Each valid lead is stored without accidental duplication.
3. Customer acknowledgement is sent only when required information is valid, consent is provided, and sending is enabled.
4. The business owner receives notifications for new valid leads.
5. Incomplete or invalid inquiries are flagged for review rather than silently discarded.
6. Review-required inquiries trigger the defined owner notification.
7. Workflow errors are logged or reported.
8. The workflow can be exported and backed up.
9. All planned tests have documented results.
10. Portfolio evidence is prepared.

## 9. Privacy and Security

- Use fictional customer information during development.
- Never publish API keys, passwords, or credentials.
- Protect customer information.
- Review workflow exports before publishing.
- Avoid exposing personal information in screenshots.

## 10. Project Completion Definition

The project is complete when the automation meets its acceptance criteria, all planned tests have been executed, documentation is complete, and a verified workflow backup is available.

## 11. Next Stage

Stage 1 — Complete GitHub repository structure and connect GitHub Desktop.
