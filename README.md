# Business Inquiry Automation — ClearNest Home Services

A no-code n8n automation for capturing, validating, tracking, and responding to business inquiries.

## Project Overview

This project automates the initial business inquiry management process for ClearNest Home Services. It receives customer inquiries through a webhook, normalizes incoming data, validates required fields, categorizes requests, and routes submissions based on their validity.

Valid inquiries are recorded in Google Sheets, followed by customer acknowledgement emails and business-owner notifications. Incomplete inquiries are routed for manual review, while email failures are recorded for troubleshooting.

## Problem

Manually handling business inquiries can lead to inconsistent data, delayed responses, missed leads, and difficulty tracking incomplete submissions.

## Solution

## Tools and Technologies

| Tool | Purpose | Why It Was Selected |
|---|---|---|
| n8n | Workflow automation | Provides visual workflow orchestration and integration between services. |
| Docker | Local hosting | Provides a consistent, containerized development environment. |
| Webhooks | Inquiry intake | Allows external forms or applications to submit inquiry data to the workflow. |
| Google Sheets | Lead management | Provides accessible, structured lead tracking for a small business demonstration. |
| Gmail | Email notifications | Handles customer acknowledgements and business-owner notifications. |
| GitHub | Version control and documentation | Stores workflow exports, project documentation, and portfolio evidence. |

## Workflow Architecture

The automation follows two primary processing paths:

**Valid Lead Path**

Customer Inquiry → Webhook → Data Normalization → Required-Field Validation → Categorization → Google Sheets → Customer Acknowledgement → Owner Notification

**Manual Review Path**

Customer Inquiry → Webhook → Data Normalization → Required-Field Validation → Manual Review → Review Log → Owner Notification

Email failures are recorded separately for troubleshooting. Google Sheets failures can stop workflow execution.

### Workflow Screenshot

![ClearNest Home Services n8n Workflow](https://github.com/LouisTampos/Business-inquiry-automation-n8n/blob/main/screenshots/project-01-full-workflow.png)

### Workflow Components

1. **Inquiry Intake:** Receives customer submissions through the n8n Webhook.
2. **Data Normalization:** Trims and standardizes incoming customer information.
3. **Required-Field Validation:** Checks customer name, email, requested service, and message.
4. **Categorization and Routing:** Assigns a service category and routes inquiries into valid or manual-review paths.
5. **Lead Storage:** Records inquiries in Google Sheets and maintains lead-management fields.
6. **Customer Communication:** Sends acknowledgement emails through the valid-lead path.
7. **Owner Notifications:** Notifies the business owner about new leads and inquiries requiring review.
8. **Error Handling:** Records email failures and makes integration problems visible for troubleshooting.

## Setup Prerequisites

To run this project locally, the following are required:

- Docker Desktop
- n8n running in Docker
- Web browser
- Google account with Google Sheets access
- Gmail account with appropriate n8n credentials
- Exported workflow JSON from `workflow-exports/`

## Running the Demo Locally

1. Install and start Docker Desktop.
2. Start the n8n container.
3. Open `http://localhost:5678` in your browser.
4. Import `workflow-exports/project-01-lead-intake-v1.json` into n8n.
5. Configure your own Google Sheets and Gmail credentials.
6. Create or configure the required Google Sheets tabs:
   - `Business Inquiry Lead Tracker`
   - `Review Log`
   - `Email Errors`
7. Verify the spreadsheet document references and column mappings.
8. Review the Webhook configuration.
9. Test the workflow using synthetic customer information.
10. Publish the workflow when ready to test the production webhook.

**Important:** Importing the workflow does not automatically configure external credentials or provide access to the original Google Sheets document. Use your own test accounts and configuration.

## Demonstration

The demonstration uses synthetic customer information to show:

- Successful inquiry submission.
- Required-field validation.
- Valid lead processing.
- Manual-review routing.
- Google Sheets lead tracking.
- Customer acknowledgement emails.
- Business-owner notifications.
- Email failure logging.

The screenshots in the `screenshots/` directory provide visual evidence of the workflow and its test results.


## Testing Strategy and Results

The workflow was tested using synthetic customer information and controlled integration failures.

The end-to-end test plan covers the following scenarios:

| Test ID | Scenario | Result |
|---|---|---|
| T01 | Valid lead submission | Passed |
| T02 | Missing email | Passed |
| T03 | Missing service | Passed |
| T04 | Optional phone left blank | Passed |
| T05 | Long customer message | Passed |
| T06 | Special characters in submitted data | Passed |
| T07 | Duplicate submission | Limitation identified |
| T08 | Customer email failure | Passed |
| T09 | Google Sheets integration failure | Failure reproduced and configuration restored |
| T10 | Manual-review owner notification | Passed |

Detailed test procedures and observations are documented in `docs/test-plan.md`.

## Failure Handling and Human Review

The workflow includes separate handling for incomplete inquiries and email failures.

### Manual Review

Submissions missing required information are routed to the manual-review path instead of being processed as valid leads.

These inquiries are recorded in the `Review Log` Google Sheets tab, with a review status and reason. The business owner receives a notification so the inquiry can be investigated.

### Email Failure Handling

Customer acknowledgement email failures are handled through the configured error output and recorded in the `Email Errors` tab.

This allows email delivery problems to be identified without silently losing the error information.

### Google Sheets Integration Failure

Google Sheets integration failures can stop workflow execution. A controlled failure test confirmed that the affected execution fails and downstream email notifications do not execute.

The integration must be investigated and restored before normal processing can resume.

## Human Oversight

The business owner remains responsible for reviewing incomplete inquiries, contacting customers when necessary, updating lead statuses, and managing follow-up information.

The automation assists with repetitive processing but does not replace human judgment.

## Privacy and Security

### Data Collected

The workflow processes the following customer inquiry information:

- Customer name
- Email address
- Phone number (optional)
- Company (optional)
- Requested service
- Inquiry message
- Submission timestamp
- Email consent

The workflow also maintains operational information such as lead status, priority, review status, review reason, assigned owner, and follow-up notes.

### Data Storage

- Google Sheets stores inquiry records and lead-management information.
- The `Review Log` tab stores inquiries requiring manual review.
- The `Email Errors` tab records customer acknowledgement email failures.
- n8n processes the submitted information during workflow execution.

### Security Practices

- Use n8n credential management for external integrations.
- Never hardcode API keys, passwords, or access tokens into workflow nodes.
- Use synthetic customer information for demonstrations and testing.
- Do not publish real customer records, credentials, or private information.
- Review workflow exports and screenshots before uploading them to GitHub.
- Restrict access to Google Sheets and connected accounts to authorized users.
- Treat production webhook URLs as sensitive access points.

### Privacy Considerations

This project is a demonstration using synthetic customer information. Anyone adapting it for real customer inquiries must establish appropriate data retention, access control, consent, and privacy procedures before deployment.

## Limitations

The current Version 1.0.0 implementation has the following limitations:

1. **Local Hosting:** n8n runs through Docker on a local computer. It is not an always-on production deployment.
2. **Data Storage:** Google Sheets is suitable for a demonstration and small-scale prototype. Larger workloads may require a database and stronger access controls.
3. **Rule-Based Categorization:** Service categorization uses predefined rules and may not correctly interpret every customer inquiry. Human judgment may still be required.
4. **Duplicate Submissions:** Duplicate inquiries can be accepted and stored as separate records. Automated duplicate prevention is not implemented.
5. **Email Dependencies:** Automated email delivery depends on valid connected credentials and the availability of the email provider.
6. **Integration Failures:** Google Sheets failures can stop workflow execution. Automatic recovery and alternative storage are not implemented.
7. **Production Readiness:** Testing uses synthetic customer data and does not establish that the workflow is ready for production business use.

## Future Improvements

Potential improvements for future versions include:

- Implement duplicate detection using a defined unique identifier.
- Move lead storage from Google Sheets to PostgreSQL or another suitable database.
- Introduce stronger access controls and data-retention policies.
- Improve email and integration failure recovery.
- Add automated follow-up reminders.
- Introduce more flexible inquiry categorization.
- Deploy n8n to a reliable hosted environment with appropriate monitoring and security.
- Add workflow monitoring and operational reporting.

These improvements would help evolve the project from a local automation prototype into a more scalable business automation solution.

## Project Status

**Version:** 1.0.0 — Initial Production Release

**Implementation:** Completed

**End-to-end testing:** Completed

**Documentation and portfolio evidence:** Completed

This project demonstrates practical workflow automation, API/webhook-based data intake, validation, conditional routing, third-party integrations, error handling, and technical documentation.
