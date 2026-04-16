# 🏷️ README 2: Auto Email Labeling System

```markdown
# 🏷️ AI-Powered Email Auto Labeling System

![Workflow Screenshot](./email%20auto%20labeling.png)

## 📌 Overview

An intelligent email classification system that automatically reads incoming emails and applies relevant labels using **Google Gemini AI**. Eliminates manual inbox sorting.

**Time saved:** ~45 minutes daily of manual email organization.

---

## 🎯 Problem Statement

Modern professionals receive 100+ emails daily. Manually sorting into folders (Sponsorship, Job Newsletter, Priority) is tedious and error-prone. This automation:

- Monitors Gmail inbox in real-time
- Uses AI to understand email content
- Automatically applies appropriate labels

---

## 🏗️ Architecture
[Gmail Trigger] → [Gemini AI] → [Text Classifier] → [Add Labels] → [Done]
| | | |
New email Analyze Categorize Apply to
arrives content text into Gmail
categories

text

---

## 🔧 Tech Stack

| Component | Technology |
|-----------|------------|
| Automation Platform | n8n |
| AI Model | Google Gemini Chat Model |
| Classification | Text Classifier node |
| Email Source | Gmail (IMAP Trigger) |
| Labels Applied | Gmail API |

---

## 🏷️ Label Categories

| Label | Trigger Example | Action |
|-------|----------------|--------|
| **Sponsorship** | "We'd like to sponsor your newsletter" | Label + Optional: Log to Sheets |
| **Job Newsletter** | "New remote jobs this week" | Label + Archive |
| **Priority** | "Urgent: Meeting cancelled" | Label + Slack notification |
| **Personal** | "Hey, checking in" | Label + Keep in Inbox |

---

## 📋 Workflow Steps

| Step | Node | Action |
|------|------|--------|
| 1 | **Gmail Trigger** | Watches inbox for new unread emails |
| 2 | **Google Gemini** | Reads email subject + body |
| 3 | **Text Classifier** | Categorizes content into predefined labels |
| 4 | **Add Label (1)** | Applies first matching label |
| 5 | **Add Label (2)** | Applies secondary label if needed |
| 6 | **Execute** | Completes the workflow |

---

## 📊 Sample Classification

**Input Email:**
Subject: Exclusive sponsorship opportunity for your platform
From: partnerships@brand.com
Body: We'd love to sponsor your newsletter reaching 10k developers...

text

**AI Output:**
```json
{
  "detected_label": "Sponsorship",
  "confidence": 0.94,
  "alternative": "Priority",
  "reasoning": "Contains sponsorship offer with clear value proposition"
}
Result: Sponsorship label applied automatically.

📈 Performance Metrics
Metric	Value
Avg Execution Time	~5.33 seconds
Tokens per Email	~846
Accuracy	~90% (varies by email clarity)
Input Size Estimate	~9,235 bytes
🚀 How to Replicate
Prerequisites
n8n instance with Gmail integration

Google Gemini API key

Gmail account with label creation permissions

Setup Steps
Create labels in Gmail

Sponsorship

Job Newsletter

Priority

Personal (optional)

Import workflow

Load the JSON export into n8n

Configure Gmail Trigger

Connect your Gmail account

Set polling interval (e.g., every 5 minutes)

Filter: is:unread

Set up Gemini credentials

Add your API key

Configure Text Classifier

Define your label categories

Provide few-shot examples for accuracy

Test with real emails

Send test emails to your inbox

Verify labels are applied correctly

🐛 Troubleshooting
Issue	Solution
Labels not applying	Check Gmail API permissions
Low classification accuracy	Add more examples to Text Classifier
Workflow timeout	Increase execution timeout in n8n settings
Rate limiting	Add Wait node between trigger cycles
🔄 Next Improvements
Add Slack notification for "Priority" emails

Log "Sponsorship" emails to Google Sheets

Auto-archive "Job Newsletter" after labeling

Add sentiment analysis (positive/negative/neutral)

Train custom classification model for better accuracy

Add email forwarding rules based on labels

📚 Key Learnings
Gmail IMAP trigger can watch for new emails efficiently

Text Classifier node works best with clear category definitions

Gemini API handles email context well (subject + body together)

Labels must exist in Gmail before workflow can apply them

🤝 Real-World Use Cases
Industry	Application
Customer Support	Auto-route tickets by urgency
Sales	Flag sponsorship/partnership inquiries
Job Seekers	Separate job alerts from networking
Agencies	Filter client vs. internal emails
👨‍💻 Author
Built as part of learning AI-powered automation with n8n.

Portfolio: [Your GitHub Link]
LinkedIn: [Your LinkedIn Profile]

📄 License
MIT - Free for personal and commercial use