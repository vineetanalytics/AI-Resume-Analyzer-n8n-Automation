# AI Resume Analyzer Automation

An AI-powered Resume Analyzer built using n8n workflow automation and Google Gemini AI.

This project automatically analyzes uploaded resumes, evaluates ATS compatibility, generates recruiter-style feedback, creates a professional PDF report, and delivers the report to the candidate through email.

## Project Overview

Manual resume screening takes significant time for recruiters. This automation helps streamline the initial resume review process by extracting resume content, analyzing candidate information, and generating actionable feedback using AI.

The workflow simulates a recruiter-style resume evaluation process with automated report generation.

## Features

- Resume upload through web form
- PDF resume text extraction
- AI-powered resume analysis
- ATS compatibility evaluation
- Skills assessment
- Experience and project review
- Resume strengths identification
- Improvement recommendations
- Recommended job roles
- Professional PDF report generation
- Automated email delivery

## Workflow

Resume Upload

↓

n8n Form Trigger

↓

PDF Text Extraction

↓

Resume Content Processing

↓

Google Gemini AI Analysis

↓

HTML Report Generation

↓

HTML to PDF Conversion

↓

Email Report Delivery


## Tech Stack

- n8n Workflow Automation
- Google Gemini AI
- HTML/CSS
- PDF Processing
- Gmail Integration


## How It Works

1. User uploads a resume in PDF format through the form.

2. The workflow extracts text from the uploaded resume.

3. Resume information is processed and sent to Google Gemini AI.

4. AI analyzes the resume from a recruiter perspective.

5. A detailed ATS Resume Analysis Report is generated.

6. The report is converted into a professional PDF file.

7. The final report is automatically sent to the candidate's email.


## Report Includes

- Candidate Profile Summary
- ATS Compatibility Score
- Skills Assessment
- Experience & Project Review
- Resume Strengths
- Areas for Improvement
- Recommended Job Roles
- Recruiter Feedback


## Project Structure

AI-Resume-Analyzer-n8n-Automation

├── README.md

└── workflow

    └── AI-Resume-Analyzer.json


## Setup Instructions

1. Import the n8n workflow JSON file into your n8n workspace.

2. Configure Google Gemini API credentials.

3. Configure Gmail credentials for email delivery.

4. Connect the PDF conversion service.

5. Activate the workflow.

6. Submit a resume through the form to generate the report.


## Use Cases

- Resume screening automation
- HR workflow automation
- Career guidance platforms
- Resume improvement assistance
- Recruitment process optimization


## Future Improvements

- OCR support for scanned resumes
- Job description matching
- Resume scoring comparison
- Candidate dashboard analytics
- Multiple resume format support


## Screenshots

Add screenshots of:

- n8n workflow automation
- Resume upload form
- Generated PDF report
- Email delivery


## Author

Vineet Shukla

LinkedIn:
https://www.linkedin.com/in/vineetshukla1206
