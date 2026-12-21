# AI Resume Analyzer Automation

An AI-powered Resume Analyzer built using **n8n workflow automation** and **Google Gemini AI**.

This project automatically analyzes uploaded resumes, evaluates ATS compatibility, generates recruiter-style feedback, creates a professional PDF report, and delivers the report through email.

---

## Project Overview

Resume screening is a time-consuming process for recruiters. This automation streamlines the initial review process by extracting resume content, analyzing candidate skills, evaluating ATS compatibility, and generating actionable feedback automatically.

The workflow works like a recruiter reviewing a resume and provides insights to improve job readiness.

---

## Features

- Resume upload through web form
- PDF text extraction
- AI-powered resume analysis
- ATS compatibility scoring
- Skills and experience evaluation
- Project review
- Resume improvement suggestions
- Recommended job roles
- PDF report generation
- Automated email delivery

---

## Workflow

```text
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
```

---

## Tech Stack

- n8n Workflow Automation
- Google Gemini AI
- HTML/CSS
- CloudConvert PDF Conversion
- Gmail Integration
- PDF Processing

---

## How It Works

1. User uploads a resume through the form.
2. Resume text is extracted automatically.
3. Extracted content is analyzed using Google Gemini AI.
4. ATS score and recruiter feedback are generated.
5. HTML report is converted into PDF.
6. PDF analysis report is sent to the candidate through email.

---

## Report Includes

- Candidate Profile Summary
- ATS Compatibility Score
- Skills Assessment
- Experience Review
- Project Analysis
- Resume Strengths
- Areas for Improvement
- Recommended Job Roles
- Recruiter Feedback

---

## Project Structure

```text
AI-Resume-Analyzer-n8n-Automation
│
├── README.md
│
├── workflow
│   └── AI-Resume-Analyzer.json
│
└── screenshots
    ├── workflow.png
    ├── resume-upload-form.png
    ├── resume-analysis-report.png
    └── email-delivery.png
```

---

## Setup Instructions

1. Import the n8n workflow JSON file.
2. Configure Google Gemini API credentials.
3. Configure Gmail credentials.
4. Configure PDF conversion service.
5. Activate the workflow.
6. Submit a resume to generate the report.

---

## How to Use

1. Download or clone this repository.

2. Import the `AI-Resume-Analyzer.json` workflow file into your n8n workspace.

3. Configure your own credentials:
   - Google Gemini API
   - Gmail OAuth
   - CloudConvert PDF Conversion

4. Activate the workflow in n8n.

5. Open the generated form URL.

6. Upload a resume PDF and submit the form.

7. The workflow will analyze the resume and send the ATS analysis report PDF to the provided email address.

---

## Use Cases

- Resume screening automation
- HR workflow automation
- Recruitment process improvement
- Career guidance platforms
- Resume optimization assistance

---

## Future Improvements

- Job description matching
- Resume scoring comparison
- OCR support for scanned resumes
- Candidate analytics dashboard
- Multiple resume format support

---

## Screenshots

### n8n Workflow Automation

Complete workflow showing resume processing, AI analysis, PDF generation, and email delivery.

![Workflow](screenshots/workflow.png)


### Resume Upload Form

User interface for uploading resumes.

![Resume Upload Form](screenshots/resume-upload-form.png)


### Resume Analysis Report

Generated ATS resume analysis report with recruiter feedback.

![Resume Report](screenshots/resume-analysis-report.png)


### Email Delivery

Automated email delivery of the generated PDF report.

![Email Delivery](screenshots/email-delivery.png)

---

## Author

**Vineet Shukla**

LinkedIn:  
https://www.linkedin.com/in/vineetshukla1206
