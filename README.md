# n8n Lead Management Automation

## Overview
An n8n workflow that reads lead records from a CSV file, validates email addresses, identifies email domains, uses an LLM to classify lead priority, creates a short summary, and appends the processed records to Google Sheets.


## Workflow Screenshot

![n8n Lead Management Automation](<<img width="1583" height="550" alt="AI-Powered Lead Management Automation" src="https://github.com/user-attachments/assets/0d18850a-ff5a-452f-9fc3-911aefc24e56" />




## Workflow steps
1. Manually trigger the workflow.
2. Read lead data from a CSV file.
3. Extract rows from the CSV.
4. Derive the email domain.
5. Validate email format and flag malformed records.
6. Use a Groq-hosted language model through an n8n LLM chain to assign High, Medium, or Low priority and summarize each lead.
7. Parse the model response and combine it with the original lead fields.
8. Append the processed record to Google Sheets.

## Technologies
- n8n workflow automation
- JavaScript (Code nodes)
- CSV data processing
- Groq LLM integration
- Google Sheets

## Repository structure
```text
n8n-lead-management-automation/
├── lead_management_workflow_public.json
├── data/
│   └── leads_sample.csv
├── screenshots/
└── README.md
```

## Setup notes
- Import the JSON workflow into n8n.
- Place your own sample CSV at the path configured in the **Read/Write Files from Disk** node, or update that node to match your environment.
- Reconnect your own Groq and Google Sheets credentials in n8n.
- Replace the Google Sheets document ID and sheet selection with your own values.
- Review the node settings and test with synthetic/sample lead data before running.

## Data and security
Use synthetic or anonymized sample leads only. Do not commit API keys, OAuth tokens, credential exports, private customer data, or personal contact information.

## Limitations
The workflow depends on locally accessible CSV input, a configured Groq credential/model, and a configured Google Sheets connection. The exported workflow does not include those credentials.

