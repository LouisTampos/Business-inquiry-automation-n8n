# Test Plan — Lead Intake & Management Automation

## 1. Purpose

This document defines how the ClearNest Home Services automation is tested.

The goal is to verify that customer inquiries are captured, validated, stored, and processed correctly.

## 2. Testing Environment

- Automation platform: n8n
- Hosting: Docker (local environment)
- Lead storage: Google Sheets
- Notifications: Email
- Test information: Synthetic customer data
- Published version: v1.0.0 - Initial Production Release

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

| Test ID | Actual Result | Status | Evidence |
|---|---|---|---|
| TC-01 | Complete valid inquiry successfully processed and stored. | Passed | Production execution evidence to be archived |
| TC-02 | Missing-name scenario has not yet been verified against this test plan. | Not tested | Pending |
| TC-03 | Invalid-email scenario has not yet been verified against this test plan. | Not tested | Pending |
| TC-04 | Inquiry without an optional phone number was accepted. | Passed | Existing Stage 11 test evidence |
| TC-05 | Two identical submissions from Ethan Carter were accepted. Both production executions succeeded and both records appeared in Google Sheets. Duplicate prevention is not implemented. | Tested — limitation identified | Executions #168 and #169 |
| TC-06 | Valid inquiry acknowledgement email was successfully tested. | Passed | Existing Stage 8 email test evidence |
| TC-07 | No-consent scenario has not yet been verified against this test plan. | Not tested | Pending |
| TC-08 | Disabled acknowledgement scenario has not yet been verified against this test plan. | Not tested | Pending |
| TC-09 | Business owner received the review notification for an inquiry requiring manual review. | Passed | Existing Stage 9/11 test evidence |
| TC-10 | Google Sheets failure scenario has not yet been tested. | Not tested | Pending |
| TC-11 | Multiple different inquiries have not yet been formally verified against this test case. | Not tested | Pending |

## 5. Testing Rules

- Use fictional customer information.
- Never use real customer personal information.
- Record actual results rather than assuming a test passed.
- Capture screenshots of important test outcomes.
- Investigate failed tests before marking a test as passed.
- Retest after making changes to the workflow.

## 6. Completion Criteria

Testing is complete when all planned test cases have been executed, failures have been investigated, required corrections have been made, and supporting evidence has been recorded.

Known limitations must be documented even when the workflow successfully completes a test.

## 7. Current Testing Status

**Status:** In progress.

The initial production release, v1.0.0, has been published.

Several test cases have been successfully verified. TC-05 identified a duplicate-handling limitation: identical inquiries are accepted and recorded as separate entries.

TC-10, the storage or integration failure test, is the next scheduled test.

Other test cases remain pending verification against the original test plan.

Testing will be considered complete only after all planned cases have been executed and their results documented.
