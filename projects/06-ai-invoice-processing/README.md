AI Invoice Processing Automation

Portfolio Project 06 | Day 27 of my AI Automation Journey

Overview

An AI-powered invoice processing workflow built with Make.com. It receives invoice emails, extracts information from PDF attachments, uses OpenAI to analyze the extracted data, structures the results with JSON, and stores invoice records in Google Sheets.

The workflow also prepares a Gmail review notification draft to support human review.

Tools & Technologies

- Make.com — Workflow automation
- Gmail — Invoice email trigger and review notification drafts
- PDF.co — PDF text and data extraction
- OpenAI — AI-powered invoice analysis
- JSON Parser — Structured data processing
- Google Sheets — Invoice record storage

Workflow

1. Gmail: Watches for incoming invoice emails with PDF attachments.
2. PDF.co: Extracts information from the invoice PDF.
3. OpenAI: Analyzes the extracted invoice information.
4. JSON Parser: Converts the AI output into structured fields.
5. Google Sheets: Stores the invoice information in a spreadsheet.
6. Gmail: Prepares a review notification email draft.

Information Extracted

- Invoice Number
- Vendor Name
- Invoice Date
- Due Date
- Total Amount
- Currency
- Payment Status
- Review Status

Business Use Case

Businesses often process invoices manually, which can take time and lead to data-entry errors.

This automation demonstrates how incoming invoice information can be extracted, organized, and prepared for review, helping reduce repetitive administrative work.

Human-in-the-Loop Review

The workflow prepares a Gmail draft rather than automatically sending a notification. This allows a person to review the information before taking further action.

Payment status is extracted or interpreted from the available invoice information; it is not independent verification that a payment has been made.

Key Learning Outcomes

- Integrating PDF.co with Make.com.
- Extracting information from PDF attachments.
- Using OpenAI for invoice data analysis.
- Parsing structured JSON responses.
- Mapping extracted data into Google Sheets.
- Designing a human-review step in an automated workflow.

Project Status

Built as a practical learning project. Testing status and evidence of successful end-to-end runs should be documented after verification.

Future Improvements

- Add duplicate invoice detection.
- Validate required invoice fields.
- Flag missing or inconsistent information.
- Add approval workflows.
- Connect payment records for payment verification.
- Generate overdue invoice alerts.

Learning Journey

Day 27 of my AI Automation learning journey.

Building practical automation workflows using Make.com, ChatGPT, and connected business tools.
