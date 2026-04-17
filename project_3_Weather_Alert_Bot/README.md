# ⛅ Weather Alert Telegram Bot

## Automatic Weather Updates Every 5 Minutes

[![n8n](https://img.shields.io/badge/Built%20with-n8n-orange?logo=n8n&logoColor=white)](https://n8n.io/)
[![Telegram](https://img.shields.io/badge/Platform-Telegram-blue?logo=telegram&logoColor=white)](https://telegram.org/)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

## 📌 Overview

A fully automated weather bot that sends live weather updates to your Telegram every **5 minutes**. No manual asking. No typing. Just automatic alerts.

**Time saved:** You never check weather apps again. It comes to you.

---

## 🎯 Problem Solved

| Before ❌ | After ✅ |
|-----------|----------|
| Open weather app manually | Weather comes to you |
| Check multiple times a day | Auto alerts every 5 minutes |
| Forget to check before going out | Always know current conditions |

---

## 🏗️ How It Works

[Schedule Trigger] → [HTTP Request] → [Aggregate] → [Telegram Bot]


---

## 🔧 Tech Stack

| Component | Technology |
|-----------|------------|
| Automation | n8n |
| Weather Data | WeatherAPI.com (free tier) |
| Messaging | Telegram Bot API |
| Trigger | Schedule Trigger (cron) |

---

## 📋 Workflow Steps

| Step | Node | Action |
|------|------|--------|
| 1 | **Schedule Trigger** | Runs workflow every 5 minutes |
| 2 | **HTTP Request** | Fetches live weather from API |
| 3 | **Aggregate** | Cleans and structures the data |
| 4 | **Telegram Bot** | Sends formatted weather alert |

---

## 📊 Sample Output
🌤️ Dhaka, Bangladesh
⏰ 02:06 AM (Local time)
🌡️ Temperature: 24.7°C (Feels like 26.6°C)
☁️ Condition: Clear
💨 Wind: 9 km/h (ENE)
💧 Humidity: 79%
👁️ Visibility: 10 km

🔔 Alert: Clear skies. Light shirt is fine. Good night!


---

## 🚀 How to Replicate

### Prerequisites

- n8n instance (cloud or self-hosted)
- Free API key from [WeatherAPI.com](https://www.weatherapi.com/)
- Telegram Bot Token (create via [@BotFather](https://t.me/botfather))
- Your Telegram Chat ID

### Setup Steps

**1. Get WeatherAPI Key**
- Sign up at WeatherAPI.com (free)
- Copy your API key

**2. Create Telegram Bot**
- Open Telegram → Search @BotFather
- Send `/newbot` → Follow instructions
- Copy the bot token

**3. Get Your Chat ID**
- Send any message to your bot
- Visit: `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
- Copy your chat ID from response

**4. Configure n8n Workflow**

| Node | Configuration |
|------|---------------|
| **Schedule Trigger** | Interval: 5 minutes |
| **HTTP Request** | URL: `http://api.weatherapi.com/v1/current.json?key=YOUR_KEY&q=Dhaka` |
| **Aggregate** | Combine all data into one message |
| **Telegram Bot** | Chat ID: `YOUR_CHAT_ID` | Message: `{{$json.weather_text}}` |

**5. Activate Workflow**
- Toggle workflow to "Active"
- Bot starts sending alerts every 5 minutes

---

## 📈 Performance

| Metric | Value |
|--------|-------|
| Update Frequency | Every 5 minutes |
| Response Time | ~2-3 seconds |
| API Calls per Day | 288 (free tier allows 10,000+) |
| Cost | Free (both APIs have free tiers) |

---

## 🔄 Next Improvements

- [ ] Add rain alert (sends umbrella reminder)
- [ ] Add daily summary at 8 AM instead of every 5 min
- [ ] Support multiple cities
- [ ] Add commands like `/weather now` for on-demand
- [ ] Include air quality data

---

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| No message received | Check Chat ID and Bot Token |
| API error | Verify API key and city name |
| Workflow not triggering | Check if workflow is set to "Active" |
| Too many messages | Increase interval to 15 or 30 minutes |

---

## 💼 Real-World Use Cases

| User | How They Use It |
|------|-----------------|
| **Delivery rider** | Knows weather without stopping to check phone |
| **Event planner** | Monitors conditions for outdoor events |
| **Farmer** | Tracks temperature and humidity for crops |
| **Commuter** | Decides jacket/umbrella before leaving home |

---

## 📚 What I Learned

- **Schedule Trigger** → Automating at fixed intervals
- **HTTP Request node** → Connecting to external APIs
- **Aggregate node** → Cleaning messy API responses
- **Telegram Bot API** → Sending automated messages

---

## 🔗 Related Projects in This Portfolio

| Project | Description |
|---------|-------------|
| [Email Sender](./email-sender/) | AI-powered personalized email sending |
| [Email Labeler](./email-labeler/) | Automatic email classification with AI |
| **Weather Bot** (this project) | Auto weather alerts every 5 minutes |

---

## 🤝 Connect With Me

I build automations that save time and reduce manual work.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/abdur-rahman-faisal/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/arFaisal043)
[![Email](https://img.shields.io/badge/Email-Contact-red?logo=gmail)](mailto:arfaisal463@gmail.com)

---

## 📄 License

MIT - Free for personal and commercial use

---

**Built with n8n • Weather alerts every 5 minutes • Never surprised by weather again** ☁️