# Project 01 · Lead Capture and Qualification Automation

**Status: Planned — not yet implemented or tested**

## Business problem
Small businesses often receive enquiries through forms or email and then manually copy details into a spreadsheet. This can lead to slow follow-up, incomplete records, and missed enquiries.

## Proposed outcome
Create a simple workflow that captures a new enquiry, stores it in Google Sheets, and uses an AI step to prepare a short lead summary and suggested priority for a human to review.

## Proposed tools
- Google Forms — sample enquiry form
- Make.com — workflow orchestration
- Google Sheets — lead register
- ChatGPT or an available AI integration — summary and qualification assistance
- Gmail — optional notification

Free-tier availability and usage limits must be checked during implementation.

## Planned workflow
1. A test enquiry is submitted through Google Forms.
2. Make.com detects the new response.
3. The workflow validates required fields (for example, name, business email, service requested, and message).
4. The record is added to a Google Sheets lead register.
5. An AI step produces a concise summary and a suggested category using only the submitted information.
6. A notification is sent to the business owner.
7. A human reviews the suggestion and decides whether and how to contact the lead.

**Important:** AI priority is only a suggestion. It must not automatically reject or make consequential decisions about a person.

## Example output (illustrative only)
- Enquiry category: Website automation
- Summary: The prospect wants to reduce manual appointment follow-up.
- Suggested next step: Ask about their current booking process.

This is an example of the intended format, not a result from a live workflow.

## Test plan
- Submit a complete sample enquiry.
- Submit an enquiry with a missing optional field.
- Submit a message with unclear requirements.
- Check that records are not duplicated.
- Check that the AI summary does not invent details.
- Simulate an integration error and document the recovery process.

## Evidence to add after building
- [ ] Make.com scenario screenshot
- [ ] Redacted sample form and sheet
- [ ] Test cases with actual observed outcomes
- [ ] Short demo or walkthrough
- [ ] Notes on errors, limitations, and improvements

## Privacy and safety
Use synthetic test data only. Do not place real customer information, credentials, API keys, or private email addresses in this public repository.

## Next improvements
- Duplicate detection
- Lead-source tracking
- Human approval before sending any outreach
- Clear failure notifications and retry handling
