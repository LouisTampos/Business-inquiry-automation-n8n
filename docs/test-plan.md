# Test Plan — Business Inquiry Automation

## 1. Purpose

This document records the end-to-end testing of the ClearNest Home Services Business Inquiry Automation workflow.

The goal is to verify that customer inquiries are received, normalized, validated, categorized, stored, and processed correctly, including notification and failure-handling behavior.

## 2. Testing Environment

- Automation platform: n8n
- Hosting: Docker (local environment)
- Lead storage: Google Sheets
- Notifications: Gmail
- Webhook: Published production webhook and test webhook
- Test information: Synthetic customer data
- Published version: v1.0.0 - Initial Production Release

## 3. Test Cases

| Test ID | Scenario | Expected Result |
|---|---|---|
| T01 | Submit a valid lead with all required fields | Lead is stored, customer acknowledgement is sent, and business owner is notified. |
| T02 | Submit an inquiry with a missing email | Inquiry is routed for manual review and the issue is recorded. |
| T03 | Submit an inquiry with a missing service | Inquiry is routed for manual review and the missing information is recorded. |
| T04 | Submit an inquiry without an optional phone number | Inquiry is accepted and processed through the valid path. |
| T05 | Submit an inquiry with a long message | Message is preserved in the lead record without mapping errors. |
| T06 | Submit an inquiry containing special characters | Special characters are preserved correctly. |
| T07 | Submit the same inquiry twice | Duplicate behavior is observed and documented. |
| T08 | Simulate a customer email action failure | Email failure is handled and recorded in the email error log. |
| T09 | Simulate a Google Sheets storage failure | Failure is detected, execution behavior is documented, and original settings are restored. |
| T10 | Submit an inquiry requiring manual review | Business owner receives the review notification. |

## 4. Test Result Tracking

| Test ID | Actual Result | Status |
|---|---|---|
| T01 | Valid inquiry successfully processed through the valid path. Lead was stored, customer acknowledgement was tested, and business-owner notification was verified. | Passed |
| T02 | Inquiry with missing email was routed to the review path. The missing information was handled through the review workflow. | Passed |
| T03 | Inquiry with missing service was routed to the review path and the missing-information reason was recorded. | Passed |
| T04 | Inquiry without a phone number was accepted because phone is optional. | Passed |
| T05 | Long-message test completed. | Passed |
| T06 | Special-character test completed. | Passed |
| T07 | Two identical production submissions from Ethan Carter were accepted. Both executions succeeded and both records appeared in Google Sheets. Duplicate prevention is not implemented. | Tested — limitation identified |
| T08 | Customer acknowledgement failure was tested. Email failure handling and the Email Errors logging process were verified. | Passed |
| T09 | An invalid Google Sheets ID produced a 404 NOT_FOUND error. The Google Sheets node failed, the execution stopped, and both downstream Gmail nodes were skipped. Original document settings and Sheet ID were restored, and the failure and restoration were documented. | Passed — failure handling verified |
| T10 | Business owner received the review notification for an inquiry requiring manual review. | Passed |

## 5. Testing Rules

- Use synthetic customer information.
- Never expose real customer personal information in portfolio evidence.
- Record actual results rather than assuming a test passed.
- Capture screenshots of important test outcomes.
- Investigate failures before marking tests as passed.
- Restore original settings after controlled failure tests.
- Retest after making workflow changes.

## 6. Known Limitations

### Duplicate Submission Handling

The workflow currently does not detect or prevent duplicate inquiries.

Testing confirmed that submitting the same inquiry twice creates two separate records in Google Sheets.

Duplicate prevention is a potential future improvement.

### Google Sheets Failure Behavior

When Google Sheets storage fails, the workflow execution stops. Downstream Gmail nodes do not execute.

The failure is visible in the n8n execution history. Automatic recovery or an alternative storage mechanism is not implemented.

## 7. Completion Criteria

Testing is considered complete when all planned Stage 11 test cases have been executed, actual outcomes have been documented, failures and limitations have been investigated, and supporting evidence has been captured.

## 8. Final Testing Status

**Status: Complete**

**Published version:** v1.0.0 - Initial Production Release

All 10 Stage 11 end-to-end test scenarios have been executed and documented.

The valid lead path, manual review path, customer acknowledgement, business-owner notifications, email failure handling, and Google Sheets failure behavior were tested.

The duplicate submission test identified a known limitation: identical inquiries are accepted and stored as separate records.

The Google Sheets failure test was completed using a controlled invalid Sheet ID. The original settings were restored afterward.

**Stage 11 — End-to-end testing: COMPLETE.**

**Next:** Stage 12 — Workflow export, GitHub, and portfolio evidence.
