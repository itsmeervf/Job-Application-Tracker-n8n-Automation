# Gmail Job Application Tracker

An AI-powered workflow that automatically tracks job applications sent through Gmail using n8n, Google Gemini, and Google Sheets.

## Overview

Keeping track of job applications can become time-consuming when applying to multiple companies.

This project automates the process by retrieving labeled emails from Gmail, extracting relevant application information using Google Gemini, and storing the results in a Google Sheets spreadsheet.

## Features

- **Scheduled automation:** Runs automatically every 8 hours.
- **Gmail integration:** Retrieves emails carrying a specific Gmail label.
- **AI-powered extraction:** Uses Google Gemini through an n8n Basic LLM Chain to identify company names, email subjects, and recipient email addresses.
- **Structured output:** Uses an n8n Structured Output Parser to ensure the extracted information follows a predefined JSON structure.
- **Google Sheets integration:** Automatically records applications with their date and initial status.
- **Automatic label management:** Removes the processing label after successfully adding an application to Google Sheets.

## Workflow Architecture

The workflow consists of the following steps:

1. **Schedule Trigger:** Starts the workflow every 8 hours.
2. **Get Many Messages:** Retrieves Gmail messages with the specified processing label.
3. **Basic LLM Chain:** Sends email information to Google Gemini for extraction.
4. **Google Gemini Chat Model:** Processes the email content and extracts the required information.
5. **Structured Output Parser:** Formats the AI response into structured JSON.
6. **Append Row in Sheet:** Adds the extracted information to Google Sheets.
7. **Remove Label from Message:** Removes the processing label after successful insertion.

### Workflow Diagram

```text
Schedule Trigger
       |
       v
Get Many Gmail Messages
       |
       v
Basic LLM Chain
   /          \
  v            v
Google       Structured
Gemini       Output Parser
  \            /
   \          /
       |
       v
Append Row in Google Sheets
       |
       v
Remove Gmail Label
```

## Technologies Used

- **n8n** – Workflow automation
- **Gmail API** – Email retrieval and label management
- **Google Gemini** – AI-powered information extraction
- **Basic LLM Chain** – LLM processing in n8n
- **Structured Output Parser** – Structured JSON generation
- **Google Sheets API** – Application data storage

## Extracted Information

| Field | Description |
|---|---|
| Company | Company name |
| Subject | Email subject |
| Email | Recipient email address |
| Date | Date and time recorded by the workflow |
| Status | Initial application status (`en cours`) |

## Requirements

- An n8n account
- A Gmail account
- Google Gemini credentials
- A Google Sheets account and spreadsheet
- A Gmail label for emails to process

## Setup

1. Import the workflow JSON into n8n.
2. Connect your Gmail account.
3. Configure your Google Gemini Chat Model credentials.
4. Connect your Google Sheets account.
5. Create a Gmail label for emails to process.
6. Select your Google Sheets document and worksheet.
7. Configure the Gmail label ID in both Gmail nodes.
8. Test the workflow before activating the schedule.

