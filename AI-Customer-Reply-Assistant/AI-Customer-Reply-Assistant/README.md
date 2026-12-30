# AI Customer Reply Assistant

An n8n workflow that helps a small shop draft replies to customer messages, using Google Gemini.

## Flow
Form -> Classify -> Route -> Complaint, Order or Question reply

![Workflow](screenshots/workflow.png)

## Features
- Sorts each message as a complaint, order or question
- Drafts a reply from the business details given
- The owner reads the draft before sending it

## Sample Output
Order example (from an earlier version that replied in Roman Urdu; the current workflow is set to reply in English):

![Order reply](screenshots/order-reply.png)

Complaint example (same earlier version, with a test business name):

![Complaint reply](screenshots/complaint-reply.png)

## Setup
1. Import `workflow.json` in n8n.
2. Add your Google Gemini API key in **Gemini Model**.
3. Click **Execute workflow**, fill in the form and submit.

## Note
Demo project. AI replies can be wrong, so check them before sending.

## Tools
n8n Cloud, Google Gemini (`gemini-3.5-flash-lite`)
