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
