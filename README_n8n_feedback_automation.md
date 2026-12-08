# Customer Feedback Analysis and AI Reply Automation

An AI-powered customer feedback automation project built using **n8n, Groq LLMs, and LangChain**. This workflow analyzes customer feedback, identifies sentiment and urgency, classifies customer issues, and generates professional customer-service responses automatically.

## 📌 Project Overview

Customer feedback plays an important role in improving customer satisfaction and service quality. However, manually analyzing feedback and preparing responses can be time-consuming.

This project uses AI and workflow automation to simplify the process by automatically analyzing customer messages, identifying key issues, classifying feedback, and generating appropriate responses.

## ⚙️ Workflow Preview

![Customer Feedback AI Automation Workflow](workflow-preview.png.png)

*Complete workflow designed and connected using n8n.*

## 🔄 Workflow Explanation

The automation consists of the following steps:

1. **Manual Trigger:** Starts the workflow manually.
2. **Get Feedback:** Retrieves customer feedback through an HTTP Request node.
3. **Set Feedback Item:** Limits the feedback data to the item being processed.
4. **Classify Feedback:** Uses an LLM to identify sentiment, topic, urgency, and key issue.
5. **Structured Output Parser:** Ensures the classification follows the required JSON structure.
6. **Set Classification Result:** Organizes the classification results.
7. **Generate Reply:** Generates a professional response based on customer feedback and classification.
8. **Send Generated Reply:** Sends the classification results and generated response to an HTTP endpoint.

## ✨ Key Features

- **Sentiment Analysis:** Identifies positive, neutral, and negative feedback.
- **Topic Classification:** Categorizes feedback into billing, product, support, or general.
- **Urgency Detection:** Identifies low, medium, and high-priority feedback.
- **Key Issue Extraction:** Summarizes the main customer concern.
- **AI Reply Generation:** Creates professional and context-aware customer responses.
- **API Integration:** Uses HTTP requests to retrieve and submit feedback.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Groq | LLM provider |
| GPT-OSS 20B | Feedback classification |
| GPT-OSS 120B | Response generation |
| LangChain | LLM integration |
| HTTP Request | API communication |
| JSON | Structured output |

## 📂 Repository Structure

```text
n8n-Workflow-Automation/
│
├── Customer_Feedback_AI_Automation.json
├── workflow-preview.png
└── README.md
```

## 🚀 How to Import the Workflow

1. Download the JSON workflow from this repository.
2. Open your n8n workspace.
3. Select **Import from File**.
4. Upload the downloaded JSON file.
5. Configure your own Groq API credentials.
6. Configure the required HTTP Header Auth credentials.
7. Review the API endpoint URLs and assessment ID placeholder.
8. Test the workflow using sample customer feedback.

**Note:** The included API endpoints are specific to the n8n learning course environment. They may require modification for independent use.

## 🔐 Security

- Credential references have been removed from the public workflow export.
- The assessment ID has been replaced with a placeholder.
- Never upload API keys, passwords, or access tokens to GitHub.
- Do not publish real customer information or execution logs.

## 🎯 Project Objective

The objective of this project is to demonstrate how AI-powered workflow automation can simplify customer feedback analysis, identify important customer issues, and automate professional response generation.

## 👨‍💻 Author

**Aditya Kumar Sharma**

B.Tech – Computer Science and Engineering (Data Science)

GitHub: [Adityakrsharma7910](https://github.com/Adityakrsharma7910)

---

*Built with n8n, Groq, and AI-powered workflow automation.*
