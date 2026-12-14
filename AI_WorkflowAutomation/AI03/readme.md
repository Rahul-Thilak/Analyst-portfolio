# 📄 Intelligent Document Data Extraction Pipeline

## Overview

Manually entering data from PDFs and images is time-consuming, especially when dealing with scanned documents or PDFs that do not allow text copying.

This workflow automates document processing by extracting information from PDFs and images using OCR, transforming the extracted data into a structured format, and loading it into Google Sheets for reporting and analysis.

---

## Problem Statement

Organizations often receive business documents in formats such as:

- Scanned PDFs
- Image files
- Non-searchable PDFs
- Locked documents

Extracting data manually can lead to:

- High processing time
- Data-entry errors
- Operational bottlenecks
- Delayed reporting

---

## Solution

Built an automated document processing workflow that:

1. Monitors a folder for incoming files.
2. Identifies PDF and image documents.
3. Extracts text using an OCR API.
4. Cleans and structures the extracted information.
5. Validates incoming records.
6. Loads the processed data into Google Sheets.

The workflow creates a streamlined ETL pipeline for unstructured document data.

---

## Workflow Architecture

```text
Documents (PDF / Images)
           │
           ▼
      Validation
           │
           ▼
      OCR Extraction
           │
           ▼
 Data Transformation
           │
           ▼
 Data Validation
           │
           ▼
    Google Sheets
```
<img width="1702" height="415" alt="image" src="https://github.com/user-attachments/assets/8f952181-67fc-4444-bde5-19343b0fd4f1" />


---

## Tech Stack

- n8n
- OCR API
- Google Drive
- Google Sheets
- OpenRouter
- Document Processing Automation

---

## Key Features

✅ Automated document ingestion

✅ OCR extraction from scanned PDFs and images

✅ Handles non-copyable PDF documents

✅ Data transformation and cleansing

✅ Automated validation checks

✅ Structured data storage in Google Sheets

✅ Reduced manual data-entry effort

---

## Business Impact

- Eliminated repetitive manual data entry
- Improved processing speed
- Reduced transcription errors
- Created a scalable document processing workflow
- Converted unstructured documents into analysis-ready data

---

## Skills Demonstrated

- Workflow Automation
- OCR Integration
- ETL Development
- Data Transformation
- API Integration
- Process Automation
- Data Validation
- Google Workspace Automation

---

## Key Takeaway

Developed an automated document processing pipeline that extracts data from scanned PDFs and images using OCR technology, transforms the information into structured records, and loads it into Google Sheets, significantly reducing manual effort and improving data accuracy.
