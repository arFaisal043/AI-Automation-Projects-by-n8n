# 🏷️ README 2: Auto Email Labeling System

# 📧 AI-Powered Email Auto Labeling System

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

📚 Key Learnings
Gmail IMAP trigger can watch for new emails efficiently
Text Classifier node works best with clear category definitions
Gemini API handles email context well (subject + body together)
Labels must exist in Gmail before workflow can apply them

---

🤝 Real-World Use Cases

Industry	Application
Customer Support	Auto-route tickets by urgency
Sales	Flag sponsorship/partnership inquiries
Job Seekers	Separate job alerts from networking
Agencies	Filter client vs. internal emails

---

## 🤝 Let's Connect

I am actively looking for **remote AI Automation engineering roles**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/abdur-rahman-faisal/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/arFaisal043)
[![Email](https://img.shields.io/badge/Email-Contact-red?logo=gmail)](mailto:arfaisal463@gmail.com)

---

📄 License
MIT - Free for personal and commercial use