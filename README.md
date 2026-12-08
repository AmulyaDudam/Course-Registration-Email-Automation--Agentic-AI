# Course-Registration-Email-Automation--Agentic-AI

## About the Project
This project automates course registration confirmation emails using
**n8n, Google Forms, Google Sheets, and Gmail**

Students submit their details through a Google Form. The responses are
stored in Google Sheets, where the n8n workflow detects spreadsheet
updates and sends an email to the student with their successful
registration details, fee payment information, and course access
details.

## Workflow
1. Google Form: Students enter and submit their registration
   details.
2. Google Sheets: The submitted details are collected in a
   spreadsheet.
3. Google Sheets Trigger (n8n): The workflow is triggered when the
   connected sheet is updated.
4. Gmail -- Send a message: n8n sends an email to the student with
   the registration confirmation and the relevant fee payment and
   course access information.
   
## Technologies Used
- n8n
- Google Forms
- Google Sheets
- Gmail
  
### Key Features
- Collects student registration details through Google Forms.
- Uses Google Sheets to store form responses.
- Automates registration confirmation emails through Gmail.
- Shares fee payment details and course access information with
  students.

# What I Learned
- Building workflow automations using n8n.
- Connecting Google Sheets with an n8n workflow.
- Using a trigger to respond to spreadsheet updates.
- Automating email notifications with Gmail.
  
#### Note
This repository documents the workflow based on the project
implementation and available screenshot. The workflow screenshot shows a
Google Sheets Trigger connected to a Gmail Send a message node. The
Google Form is the registration input described for this project.

**Agentic AI Journey**
