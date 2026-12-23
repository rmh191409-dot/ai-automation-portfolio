Project 08 — AI-Powered Customer Support & Order Management System

Status: Built & Tested

Overview

This project demonstrates an AI-assisted customer support workflow built with Make.com. It processes incoming customer emails, extracts order details, checks a Google Sheets order list, and prepares a relevant Gmail response draft for human review.

The workflow includes separate paths for orders that are found and orders that cannot be matched.

Workflow

1. Gmail — Watch incoming emails: Receives customer support inquiries.
2. OpenAI — Extract information: Identifies customer details and the order number from the inquiry.
3. JSON — Parse structured data: Structures the extracted information.
4. Google Sheets — Search orders: Looks for a matching order record.
5. Router — Conditional paths: Directs the workflow according to whether a matching order is found.
6. OpenAI — Generate response: Creates an appropriate response for the relevant outcome.
7. Gmail — Create draft: Saves the generated response as a draft for human review.

Test Scenarios

Scenario 1 — Order Found

- Test order: #1002
- Product: Black Shoes
- Result: The workflow retrieved the order's processing status and generated a relevant customer response draft.

Scenario 2 — Order Not Found

- Test order: #9999
- Result: The workflow recognised that no matching order record was found and generated a response asking the customer to verify the order details.

Testing result: Both scenarios worked successfully during testing.

Tools & Technologies

- Make.com
- OpenAI
- Google Sheets
- Gmail
- JSON

Key Learning Outcomes

- Connecting multiple applications in a Make.com scenario.
- Extracting customer and order information with AI.
- Structuring extracted information with JSON.
- Using a router for conditional workflow logic.
- Handling missing order records.
- Keeping a human review step before customer communication.

Workflow Limitations

- Gmail creates response drafts; this project does not automatically send replies.
- Order matching depends on the information available in the connected Google Sheets records.
- The scenario was tested with the two example cases described above; broader production reliability has not been established.
- This is a personal portfolio demonstration, not a client deployment.

Project Purpose

This capstone project demonstrates how AI and workflow automation can support customer service teams by organising incoming inquiries, retrieving available order information, and preparing responses while keeping a human in control of the final communication.
