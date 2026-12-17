# Workflow Design — Lead Intake & Management Automation

## 1. Overview

This workflow automates customer inquiry processing for ClearNest Home Services.

It uses n8n to receive inquiries through a webhook, normalize submitted information, validate required fields, categorize requests, store leads, and send notifications.

Valid inquiries follow the lead-processing path, while incomplete inquiries are routed for manual review.

## 2. Workflow Stages

### Stage 1 — Customer Inquiry Submission

A customer submits an inquiry through the connected form or webhook source.

Information collected:
- Customer name
- Email address
- Phone number (optional)
- Company (optional)
- Service requested
- Message
- Email consent
- Submission timestamp

**Purpose:** Collect customer information in a consistent format.

### Stage 2 — Receive and Normalize Submission

n8n receives the submitted data through a webhook.

The workflow normalizes incoming fields, including trimming unnecessary whitespace and preparing the information for processing.

**Purpose:** Ensure incoming information follows a consistent structure.

### Stage 3 — Validate Required Information

The workflow checks whether these required fields are present:
- Customer name
- Email address
- Service requested
- Message

Phone number is optional.

Submissions missing one or more required fields are routed for manual review.

**Purpose:** Prevent incomplete submissions from being processed as valid leads.

### Stage 4 — Categorize and Route Inquiry

The workflow assigns a category based on the requested service.

It then routes the inquiry into one of two paths:

- **Valid Lead:** Required fields are present.
- **Needs Review:** One or more required fields are missing.

**Purpose:** Organize inquiries and identify submissions that need human attention.

### Stage 5 — Duplicate Submission Handling

Duplicate prevention is not implemented in Version 1.

During testing, two identical submissions were accepted and stored as separate records.

**Purpose:** Document the current limitation and identify duplicate prevention as a potential future improvement.

### Stage 6 — Store Lead

The workflow records inquiry information in Google Sheets.

The main tracking sheet is `Business Inquiry Lead Tracker`.

Submissions requiring manual review are also recorded in the `Review Log` tab.

Lead records include tracking fields such as:
- Status
- Priority
- Review status
- Review reason
- Assigned owner
- Follow-up date
- Follow-up notes

**Purpose:** Maintain a centralized and traceable record of customer inquiries.

### Stage 7 — Notify Business Owner

The workflow sends owner notifications based on the inquiry path.

- Valid leads trigger a new-lead notification.
- Inquiries requiring manual review trigger a review notification.

**Purpose:** Make incoming inquiries visible and actionable.

### Stage 8 — Customer Acknowledgement

An acknowledgement email is sent to the customer through the valid-lead path.

The email confirms that the business has received the inquiry.

**Purpose:** Provide customers with confirmation that their submission was received.

### Stage 9 — Error Handling

Email failures are handled using the configured error output and recorded in the `Email Errors` Google Sheets tab.

Google Sheets integration failures can stop workflow execution. These failures must be investigated and the affected configuration or integration restored.

**Purpose:** Make integration failures visible and support troubleshooting.

## 3. High-Level Workflow

Customer Inquiry
↓
Webhook Receives Submission
↓
Normalize Incoming Data
↓
Validate Required Fields
↓
Categorize and Route Inquiry
↓
Valid Lead or Needs Review

**Valid Lead Path:**
- Store lead in Google Sheets.
- Send customer acknowledgement.
- Notify business owner.

**Needs Review Path:**
- Record inquiry in the review log.
- Notify business owner for manual review.

**Error Handling:**
- Record customer email failures in the Email Errors tab.
- Investigate Google Sheets failures and restore the integration when necessary.

## 4. Important Design Principles

- Never silently discard an inquiry.
- Do not guess missing information.
- Separate valid inquiries from review-required submissions.
- Protect customer information.
- Make notifications actionable.
- Make workflow failures visible.
- Keep the business owner in control of lead follow-up.
- Document limitations honestly.

## 5. Expected Result

The business receives organized and traceable customer inquiries without manually transferring every submission.

The owner can review inquiries, contact customers, update lead statuses, and manage follow-up information through Google Sheets.

## 6. Known Limitations

- Duplicate submissions are currently accepted as separate records.
- Automated duplicate prevention is not implemented.
- Google Sheets failures can stop workflow execution.
- Automatic recovery or alternative lead storage is not implemented.
- Follow-up reminders are not automated in Version 1.

## 7. Implementation Status

Version 1.0.0 has been implemented and tested using synthetic customer information.

The workflow includes webhook intake, data normalization, required-field validation, categorization, lead tracking, customer acknowledgement, owner notifications, and email failure logging.

End-to-end testing is documented in `docs/test-plan.md`.
