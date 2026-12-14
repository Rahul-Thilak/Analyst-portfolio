# Live Exchange Rate Automation

## Overview

Manual month-end reconciliation often resulted in reporting differences due to daily fluctuations in the USD/CAD exchange rate. Using a single exchange rate for the entire month reduced accuracy and increased reconciliation effort.

To solve this, I built an automated workflow in **Make.com** that captures the latest exchange rate daily and stores a historical record in Google Sheets.

---

## Business Problem

- Transaction values recorded in USD
- Reporting performed in CAD
- Daily forex fluctuations caused reconciliation variances
- Manual exchange rate tracking was inefficient

---

## Solution

The workflow:

- Retrieves the latest USD/CAD exchange rate from an API
- Checks for existing records
- Stores new rates in Google Sheets
- Prevents duplicates
- Sends email notifications for exceptions

---

## Workflow

- API Integration
- Data Validation
- Google Sheets Storage
- Email Alerts
- Automated Historical Tracking

---

## Tech Stack

- Make.com
- REST API
- Google Sheets
- Gmail

---

## Business Impact

✅ Eliminated manual exchange rate tracking
✅ Improved month-end reconciliation accuracy
✅ Enabled date-based currency conversion
✅ Reduced reporting discrepancies caused by forex fluctuations

---

## Skills Demonstrated

- Workflow Automation
- API Integration
- Process Improvement
- Financial Reporting
- Exception Handling
- Business Operations Automation

---

## Key Takeaway

Built an automated exchange rate tracking solution that maintains historical USD/CAD conversion rates, enabling accurate date-based currency conversions and simplifying month-end financial reconciliation.
