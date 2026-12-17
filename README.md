# Business Inquiry Automation — ClearNest Home Services

A no-code n8n automation for capturing, validating, tracking, and responding to business inquiries.

## Project Overview

This project automates the initial business inquiry management process for ClearNest Home Services. It receives customer inquiries through a webhook, normalizes incoming data, validates required fields, categorizes requests, and routes submissions based on their validity.

Valid inquiries are recorded in Google Sheets, followed by customer acknowledgement emails and business-owner notifications. Incomplete inquiries are routed for manual review, while email failures are recorded for troubleshooting.

## Problem

Manually handling business inquiries can lead to inconsistent data, delayed responses, missed leads, and difficulty tracking incomplete submissions.

## Solution

An n8n workflow that automates inquiry intake, data validation, categorization, lead tracking, email communication, and manual-review routing.
