# AI Weather Information System 🌦️

## 📌 Project Overview

The **AI Weather Information System** is an AI-powered Telegram chatbot developed using **n8n workflow automation** and **Google Gemini AI**. It allows users to interact with an AI assistant through Telegram and receive simple, understandable weather-related information.

The system uses an AI Agent to process user messages and generate helpful responses. Users can provide weather details such as city, temperature, humidity, and weather conditions. The AI assistant organises the supplied information into a clear and readable weather report.

This project demonstrates how AI and workflow automation can be combined to create an interactive chatbot without developing a separate application.

## 🎯 Objectives

- To develop an AI-powered Telegram chatbot.
- To automate message processing using n8n.
- To integrate Google Gemini AI with a Telegram bot.
- To generate simple and understandable weather reports.
- To provide weather-related suggestions based on user-provided information.
- To demonstrate AI-based workflow automation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n Cloud | Workflow automation |
| Telegram Bot | User interaction |
| Google Gemini AI | AI-powered responses |
| Telegram BotFather | Telegram bot creation |
| JSON | Workflow export format |

## ⚙️ Workflow Architecture

The project contains four main components:

1. **Telegram Trigger:** Receives messages sent by users to the Telegram bot.
2. **AI Agent:** Processes the incoming message and prepares an appropriate response.
3. **Google Gemini Chat Model:** Provides AI capabilities to generate natural-language responses.
4. **Send a Text Message:** Sends the generated response back to the user's Telegram chat.

### Workflow Sequence

`Telegram Trigger → AI Agent → Send a Text Message`

The Google Gemini Chat Model is connected to the AI Agent to generate responses.

## 🚀 How It Works

1. The user opens the Telegram bot and sends a message.
2. The Telegram Trigger detects the incoming message.
3. The message is passed to the AI Agent.
4. Google Gemini processes the request and generates a response.
5. The AI Agent returns the generated response.
6. The Telegram node sends the response to the user.

## 💬 Example Interaction

**User Input:**

City: Kanhangad  
Temperature: 29°C  
Humidity: 70%  
Condition: Cloudy  

**Expected AI Response:**

🌦️ Weather Report – Kanhangad

- Temperature: 29°C
- Humidity: 70%
- Condition: Cloudy

**Suggestion:** Stay hydrated and carry an umbrella if rain is expected.

*The example values are illustrative. The bot does not independently retrieve live weather data.*

## ✨ Key Features

- AI-powered Telegram chatbot.
- Automated message processing.
- Google Gemini AI integration.
- Simple and user-friendly responses.
- Weather report generation from user-provided details.
- Weather-related explanations and suggestions.
- Automated Telegram replies.

## ⚠️ Limitations

- The system does not retrieve live weather information.
- Users must provide weather details for a location-specific report.
- Response quality depends on the information provided by the user.
- An active internet connection and configured Telegram and Gemini credentials are required.

## 🔮 Future Enhancements

- Integrate a live weather data source.
- Add daily weather notifications.
- Include location-based weather reports.
- Add rainfall and wind-speed information.
- Support multiple languages.
- Improve error handling and response formatting.

## 📂 Project Structure

```text
AI-Weather-Information-System/
│
├── README.md
│
├── workflows/
│   └── AI_weather_information_System.json
│
└── screenshots/
    ├── workflow.png
    ├── telegram_bot.png
    └── ai_response.png
```

## ▶️ How to Run the Project

1. Create a Telegram bot using **@BotFather**.
2. Create an account on n8n Cloud.
3. Import the workflow JSON file into n8n.
4. Configure your Telegram bot credentials.
5. Configure your Google Gemini API credentials.
6. Connect the required nodes.
7. Save and activate the workflow.
8. Open your Telegram bot and send a test message.

**Note:** Never upload your Telegram bot token, Gemini API key, or other private credentials to GitHub.

## 🎓 Conclusion

The AI Weather Information System demonstrates the practical use of artificial intelligence and workflow automation. By combining n8n, Telegram, and Google Gemini AI, the project provides an interactive chatbot that can understand user messages and generate weather-related reports.

This project is a beginner-friendly example of building an AI-powered automation system using low-code tools.
