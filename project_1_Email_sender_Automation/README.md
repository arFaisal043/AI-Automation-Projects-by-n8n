# 📧 Automated Email Sender with AI Personalization

![Workflow Screenshot](.//1st%20n8n%20project%20(2).png)

## 📌 Overview

A fully automated email sending system that leverages **AI-powered personalization** to send contextual, human-like emails to recipients. Built with n8n and Google Gemini AI.

**Time saved:** ~2 hours per week of manual email drafting and sending.

---

## 🎯 Problem Statement

Sending personalized emails to multiple recipients is time-consuming. Copy-pasting same content feels robotic. This automation solves both problems by:

- Reading recipient data from a source
- Generating unique, contextual email content using AI
- Sending emails automatically through Gmail

---

## 🏗️ Architecture
[Trigger] → [AI Agent] → [Gmail Send] → [Logging]


## 🔧 Tech Stack

| Component | Technology |
|-----------|------------|
| Automation Platform | n8n |
| AI Model | Google Gemini (via Gemini Chat Model node) |
| Email Service | Gmail (SMTP) |
| Memory | Simple Memory (context retention) |
| Trigger | Manual / Webhook |

---

## 📋 Workflow Steps

| Step | Node | Action |
|------|------|--------|
| 1 | **Trigger** | Manual or webhook trigger to start workflow |
| 2 | **AI Agent** | Takes recipient context + generates personalized email |
| 3 | **Google Gemini** | Processes prompt and returns natural language email |
| 4 | **Send Email** | Gmail node sends the generated email |
| 5 | **Logging** | Records success/failure status |

---

## 📊 Sample Output

```json
{
  "recipient": "john@example.com",
  "subject": "Hanging out tonight?",
  "message": "Hey John, was thinking we could catch up at 10pm tonight. Let me know!",
  "status": "sent",
  "timestamp": "2026-04-14T20:08:55Z"
}

---

📚 Key Learnings

- AI Agents can maintain context using Simple Memory
- Gemini API provides high-quality email generation at low cost
- n8n's visual workflow builder accelerates development

---

👨‍💻 Author

Portfolio: [https://github.com/arFaisal043]
LinkedIn: [https://www.linkedin.com/in/abdur-rahman-faisal/]

📄 License
MIT - Free for personal and commercial use