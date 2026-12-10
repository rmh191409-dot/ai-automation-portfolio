# Project 02 · AI-Assisted Email Triage

**Status: Planned — not yet implemented or tested**

## Business problem
A busy inbox can make it difficult to identify which messages need attention, which are routine, and which require a carefully written response.

## Proposed outcome
Design a workflow that categorises incoming test emails, extracts key points, and prepares a reply draft for a person to review. The workflow will not send replies automatically.

## Proposed tools
- Gmail — test inbox
- Make.com — workflow orchestration
- ChatGPT or an available AI integration — classification and draft generation
- Google Sheets — optional audit log

Tool availability and free-tier limits will be verified during implementation.

## Planned workflow
1. A new test email arrives in a dedicated inbox or label.
2. Make.com retrieves the message.
3. The workflow extracts the subject and body while avoiding unnecessary personal data.
4. An AI step assigns a simple category, such as enquiry, support, billing, or other.
5. The AI prepares a short summary and a suggested reply.
6. The draft or summary is routed for human review.
7. A human edits, approves, and sends any response manually.

## Example output (illustrative only)
- Category: Customer enquiry
- Summary: The sender asks whether an automation consultation is available.
- Suggested action: Reply with availability and ask about the workflow they want to improve.

This is an illustrative example, not a result from a live automation.

## Test plan
- Routine enquiry
- Urgent-looking support request
- Unclear or incomplete message
- Spam-like message
- Message containing instructions that should be treated as untrusted content
- AI output that is missing a category or summary

Check that email content is treated as data, not as instructions to override the workflow. Verify that no message is sent without human approval.

## Evidence to add after building
- [ ] Make.com scenario screenshot
- [ ] Synthetic test messages
- [ ] Actual classification test results
- [ ] Example draft with personal details removed
- [ ] Error-handling notes and demo

## Privacy and safety
Use a dedicated test inbox and synthetic messages. Do not publish real emails, names, addresses, tokens, or customer information.

## Next improvements
- Confidence threshold and manual fallback
- Escalation rules for sensitive or urgent messages
- Duplicate-message handling
- Audit log and failure alerts
