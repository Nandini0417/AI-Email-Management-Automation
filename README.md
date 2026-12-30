# AI Email Management & Automation System

An AI-powered email management system built using **n8n, Groq, Gmail, and Google Sheets**. It automates email classification, summarization, priority detection, and suggested reply generation, with human approval before creating Gmail drafts.

## Project Overview

Managing incoming emails manually can be time-consuming. This project uses AI automation to organize emails and simplify email handling.

The system consists of two separate n8n workflows.

## Workflows

### Workflow 1: AI Email Management

- Monitors incoming Gmail messages.
- Uses Groq AI to classify emails into categories:
  - Job Opportunities
  - Important
  - General
  - Spam
- Assigns email priority: High, Medium, Low.
- Generates a short email summary.
- Suggests an appropriate reply.
- Stores email information in Google Sheets.

### Workflow 2: AI Email Approval & Draft Automation

- Monitors Google Sheets for updated approval decisions.
- Checks whether an email is approved.
- Creates a Gmail draft containing the suggested reply.
- Updates the Google Sheet to track draft creation.
- Prevents duplicate draft creation through approval and status checks.

**Note:** The system creates drafts only. Emails are not automatically sent.

## Workflow Screenshots

### Workflow 1 – AI Email Management

![AI Email Management Workflow](screenshots/workflow-1-email-management.png)

### Workflow 2 – AI Email Approval & Draft Automation

![AI Email Approval Workflow](screenshots/workflow-2-email-approval.png)

## Technologies Used

- n8n – Workflow automation
- Groq – AI-powered email processing
- Gmail – Email monitoring and draft creation
- Google Sheets – Email tracking and approval management

## Human Approval Process

1. Incoming email is received.
2. AI analyzes and categorizes the email.
3. Email details and suggested reply are stored in Google Sheets.
4. User reviews the suggested reply.
5. User changes the approval decision to Approved.
6. n8n creates a Gmail draft.
7. Google Sheets is updated to indicate that the draft was created.

## Project Files

- `AI Email Management System.json` – Workflow 1
- `AI Email Approval & Draft Automation.json` – Workflow 2

## Setup Requirements

- n8n instance
- Gmail OAuth2 credentials
- Google Sheets OAuth2 credentials
- Groq API key

Import the workflow JSON files into n8n and configure your own credentials and Google Sheets document ID before running them.

## Key Learning Outcomes

- Building AI-powered automation workflows
- Integrating Gmail and Google Sheets
- Using AI for email classification and summarization
- Implementing human-in-the-loop approval
- Creating automated Gmail drafts
- Managing workflow execution and duplicate prevention

## Author

Developed as an AI automation portfolio project using n8n and low-code automation tools.
