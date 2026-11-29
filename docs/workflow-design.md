# Workflow Design — Lead Intake & Management Automation

## 1. Overview

This workflow automates customer inquiry processing for ClearNest Home Services.

It uses n8n to receive inquiries, validate information, store leads, notify the business owner, and conditionally acknowledge customers.

## 2. Workflow Stages

### Stage 1 — Customer Inquiry Submission

A customer submits an inquiry through the online form.

Information collected:
- Customer name
- Email address
- Phone number (optional)
- Service requested
- Message
- Email consent

**Purpose:** Collect customer information in a consistent format.

### Stage 2 — Receive Submission

n8n receives the submitted form data and starts the workflow.

**Purpose:** Eliminate manual copying of customer information.

### Stage 3 — Validate Information

The workflow checks:
- Required fields are present.
- Email address has a valid format.
- Submitted information follows expected rules.

**Purpose:** Prevent incomplete or invalid submissions from being treated as valid leads.

### Stage 4 — Classify Inquiry

The workflow determines whether the inquiry is valid or requires manual review.

**Purpose:** Ensure problematic submissions are flagged instead of silently discarded.

### Stage 5 — Duplicate Protection

The workflow checks whether an inquiry has already been processed using a defined unique identifier.

**Purpose:** Reduce accidental duplicate records.

### Stage 6 — Store Lead

The workflow records the inquiry in Google Sheets.

Valid leads and review-required submissions are handled according to their classification.

**Purpose:** Maintain a centralized and traceable record of customer inquiries.

### Stage 7 — Notify Business Owner

The owner receives an email containing:
- Customer name
- Email address
- Phone number, if provided
- Requested service
- Customer message
- Lead status
- Submission date and time
- Tracking sheet link

**Purpose:** Make new inquiries visible and actionable.

### Stage 8 — Customer Acknowledgement

An acknowledgement email is sent only when:
- Required customer information is valid.
- The customer has provided the required consent.
- Customer acknowledgement sending is enabled.

**Purpose:** Confirm receipt without sending unauthorized or inappropriate emails.

### Stage 9 — Error Handling

Unexpected workflow failures are logged or reported.

**Purpose:** Make failures visible and support troubleshooting.

## 3. High-Level Workflow

Customer Form
↓
n8n Receives Submission
↓
Validate Information
↓
Classify Inquiry
↓
Check for Duplicate
↓
Store Lead
↓
Notify Business Owner
↓
Check Customer Acknowledgement Conditions
↓
Send Acknowledgement When Eligible

Incomplete or problematic submissions follow a review path.

## 4. Important Design Principles

- Never silently discard an inquiry.
- Do not guess missing information.
- Prevent accidental duplicate processing.
- Separate valid inquiries from review-required submissions.
- Protect customer information.
- Make notifications actionable.
- Make workflow failures visible.
- Keep the business owner in control of lead follow-up.

## 5. Expected Result

The business receives organized, traceable customer inquiries without manually transferring every submission.

The owner can review inquiries, contact customers, and update lead statuses.

## 6. Implementation Status

This document describes the intended workflow design.

Actual n8n node configuration, branching, integrations, and execution behavior must be verified during implementation and testing.
