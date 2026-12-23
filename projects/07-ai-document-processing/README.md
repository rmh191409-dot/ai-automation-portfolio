AI Document Processing & Data Extraction Automation

Portfolio Project 07 | Day 28 of my 30-Day AI Automation Learning Journey

Overview

A document-processing workflow built with Make.com. It monitors Google Drive for new PDF documents, extracts and analyses their contents, structures the information as JSON, stores the results in Google Sheets, and prepares a Gmail report draft for human review.

Business Problem

Businesses often receive proposals and other PDF documents containing important information in an unstructured format. Manually reviewing documents and transferring details into spreadsheets can take time and introduce data-entry errors.

Tools Used

- Make.com
- Google Drive
- PDF.co
- OpenAI
- JSON
- Google Sheets
- Gmail

Workflow

1. Google Drive detects a new document.
2. Make.com downloads the PDF file.
3. PDF.co extracts text from the PDF.
4. OpenAI analyses the extracted content.
5. The information is structured into JSON.
6. Google Sheets stores the extracted results.
7. Gmail prepares a report draft for human review.

Test Case

The workflow was tested using a business service proposal from Ahmed Digital Solutions.

The test extracted and organised information including:

- Company and contact information
- Document date and document type
- Project requirements
- Budget: PKR 150,000
- Expected timeline: 6 weeks
- Priority and review status

Testing

Status: Built & Tested.

All 7 of 7 configured Make.com modules executed successfully in the test run.

Business Benefits

- Reduces repetitive manual document review and data entry.
- Converts information from PDFs into structured records.
- Makes key proposal details easier to organise and review.
- Prepares a report draft for a person to check.

Limitations

- Gmail prepares a report draft; the workflow does not automatically send it.
- Extracted information should be reviewed by a person before business decisions are made.
- The successful test used a service proposal; performance on other document formats and layouts may vary.

Learning Reflection

This project helped me practise connecting cloud storage, PDF extraction, AI analysis, structured data, spreadsheets, and email in one end-to-end automation workflow.

Personal learning and portfolio demonstration. No client deployment is claimed.
