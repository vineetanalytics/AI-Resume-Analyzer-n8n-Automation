# 🚀 AI Resume Analyzer Automation

An AI-powered resume analysis system built using **n8n Workflow Automation** and **Google Gemini AI** that automatically reviews resumes, evaluates ATS compatibility, generates recruiter-style feedback, and delivers a professional PDF report.

---

## 📌 Project Overview

Resume screening is a time-consuming process for recruiters and candidates.

This automation streamlines the initial resume review process by extracting resume content, analyzing candidate skills, evaluating ATS compatibility, and generating actionable improvement suggestions using Artificial Intelligence.

The workflow works as an AI recruitment assistant that helps candidates understand their resume quality and improve job readiness.

---

## ✨ Features

- Resume upload through web form
- Automatic PDF text extraction
- AI-powered resume analysis
- ATS compatibility scoring
- Skills and experience evaluation
- Project analysis
- Resume improvement suggestions
- Recommended job roles
- Professional PDF report generation
- Automated email delivery

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Google Gemini AI | Resume Analysis & Feedback Generation |
| HTML/CSS | Report Design |
| CloudConvert API | PDF Conversion |
| Gmail Integration | Automated Email Delivery |
| PDF Processing | Resume Text Extraction |

---

## 🔄 Workflow

```
Resume Upload
↓
n8n Form Trigger
↓
PDF Text Extraction
↓
Resume Data Processing
↓
Google Gemini AI Analysis
↓
ATS Score & Feedback Generation
↓
HTML Report Creation
↓
PDF Conversion
↓
Email Delivery
```

---

## 🤖 AI Resume Analysis

The AI evaluates:

- ATS compatibility score
- Candidate profile summary
- Technical skills
- Experience relevance
- Project quality
- Resume strengths
- Improvement areas
- Suitable job roles

Example:

```
ATS Score:
85/100

Strengths:
Strong SQL, Excel and Power BI projects

Improvement:
Add more measurable project outcomes

Recommended Roles:
Junior Data Analyst
BI Analyst
MIS Analyst
```

---

## 🏗️ System Architecture

```
Resume Input
↓
PDF Processing
↓
n8n Workflow
↓
Google Gemini AI
↓
HTML Report Generation
↓
PDF Conversion
↓
Email Delivery
```

---

## 📂 Project Structure

```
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

## ⚙️ Setup Instructions

1. Import the n8n workflow JSON file.

2. Configure required credentials:

- Google Gemini API
- Gmail OAuth
- CloudConvert API

3. Activate the workflow.

4. Open the generated form URL.

5. Upload a resume PDF.

The system will automatically analyze the resume and send the generated PDF report through email.

---

## 📸 Screenshots

### n8n Workflow

![Workflow](screenshots/workflow.png)

### Resume Upload Form

![Upload Form](screenshots/resume-upload-form.png)

### AI Resume Analysis Report

![Report](screenshots/resume-analysis-report.png)

### Email Delivery

![Email](screenshots/email-delivery.png)

---

## 🎯 Use Cases

- Automated resume screening
- HR recruitment assistance
- Candidate evaluation systems
- Resume optimization platforms
- Career guidance tools

---

## 🔮 Future Improvements

- Resume vs Job Description matching
- AI-generated application messages
- Resume scoring comparison
- OCR support for scanned resumes
- Candidate analytics dashboard

---

## 👨‍💻 Author

**Vineet Shukla**

GitHub:  
https://github.com/vineetanalytics

LinkedIn:  
https://www.linkedin.com/in/vineetshukla1206/
