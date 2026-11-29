# Test Plan — Lead Intake & Management Automation

## 1. Purpose

This document defines how the ClearNest Home Services automation will be tested.

The goal is to verify that customer inquiries are captured, validated, stored, and processed correctly.

## 2. Testing Environment

- Automation platform: n8n
- Hosting: Docker (local environment)
- Lead storage: Google Sheets
- Notifications: Email
- Test information: Synthetic customer data

## 3. Planned Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| TC-01 | Submit a complete inquiry with valid information | Inquiry is captured and stored |
| TC-02 | Submit an inquiry with a missing name | Inquiry is flagged for review |
| TC-03 | Submit an inquiry with an invalid email | Inquiry is flagged for review |
| TC-04 | Submit an inquiry without a phone number | Inquiry is accepted if other required fields are valid |
| TC-05 | Submit the same inquiry twice | Duplicate is detected or prevented |
| TC-06 | Submit a valid inquiry with consent | Customer acknowledgement is eligible to be sent |
| TC-07 | Submit a valid inquiry without consent | Customer acknowledgement is not sent |
| TC-08 | Disable customer acknowledgement sending | No customer acknowledgement is sent |
| TC-09 | Submit an inquiry requiring review | Business owner receives the defined review notification |
| TC-10 | Simulate a storage or integration failure | Error is logged or reported |
| TC-11 | Submit multiple different inquiries | Each inquiry is handled independently |

## 4. Test Result Tracking

Actual results will be recorded during implementation.

| Test ID | Actual Result | Status | Evidence |
|---|---|---|---|
| TC-01 | Pending | Not tested | Pending |
| TC-02 | Pending | Not tested | Pending |
| TC-03 | Pending | Not tested | Pending |
| TC-04 | Pending | Not tested | Pending |
| TC-05 | Pending | Not tested | Pending |
| TC-06 | Pending | Not tested | Pending |
| TC-07 | Pending | Not tested | Pending |
| TC-08 | Pending | Not tested | Pending |
| TC-09 | Pending | Not tested | Pending |
| TC-10 | Pending | Not tested | Pending |
| TC-11 | Pending | Not tested | Pending |

## 5. Testing Rules

- Use fictional customer information.
- Never use real customer personal information.
- Record actual results rather than assuming a test passed.
- Capture screenshots of important test outcomes.
- Investigate failed tests before marking a test as passed.
- Retest after making changes to the workflow.

## 6. Completion Criteria

Testing is complete when all planned test cases have been executed, failures have been investigated, required corrections have been made, and supporting evidence has been recorded.

## 7. Current Testing Status

**Status:** Not started.

Testing will begin after the workflow has been implemented.

This document is a planned test specification, not evidence that the automation has already passed these tests.
