# 🚀 MySivi – AI-Powered Facebook Ads Analysis & Reporting Automation

An intelligent marketing automation workflow built using **n8n, Apify, Google Gemini, Google Sheets, and Gmail** to automate Facebook Ads data collection, AI-powered analysis, best ad identification, and email reporting.

This project reduces manual effort by automating the process of collecting advertisements, analyzing their content using AI, organizing insights, and generating reports.

## 📌 Project Overview

Analyzing multiple Facebook advertisements manually can be time-consuming.

MySivi automates this process through an n8n workflow that:

- Collects Facebook Ads data using Apify.
- Extracts relevant advertisement information.
- Analyzes individual advertisements using Google Gemini.
- Processes AI-generated responses.
- Identifies the best advertisement based on AI analysis.
- Stores analyzed data in Google Sheets.
- Automatically generates and sends reports through Gmail.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Apify | Facebook Ads data collection |
| Google Gemini | AI-powered advertisement analysis |
| JavaScript | Data processing and report generation |
| Google Sheets | Store analyzed advertisement data |
| Gmail | Automated email reporting |

## ⚙️ Workflow Architecture

The workflow consists of the following stages:

### 1. Manual Trigger
Starts the automation when the user executes the workflow.

### 2. Facebook Ads Scraping (Apify)
Uses Apify API to collect Facebook advertisement data.

### 3. Extract Ad Fields
A JavaScript node extracts and organizes relevant advertisement information.

### 4. Loop Over Ads
Processes advertisements individually for AI analysis.

### 5. AI Advertisement Analysis (Google Gemini)
Google Gemini analyzes each advertisement and generates insights.

### 6. Wait / Rate Limit Management
Introduces a 5-second delay between processing iterations to help manage API request frequency.

### 7. Parse Gemini Output
Processes AI-generated responses and converts them into structured data using JavaScript.

### 8. Save Results to Google Sheets
Stores the analyzed advertisement data in Google Sheets for further review.

### 9. Find Best Advertisement
Identifies the best advertisement based on the available AI analysis.

### 10. Build Report
Generates a structured report using JavaScript.

### 11. Email Report (Gmail)
Automatically sends the generated report through Gmail.

## 🔄 Workflow Diagram

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Scrape Facebook Ads - Apify]
    B --> C[Extract Ad Fields]
    C --> D[Loop Over Ads]
    D --> E[Analyze Ad - Google Gemini]
    E --> F[Wait 5 Seconds]
    F --> D
    D --> G[Parse Gemini Output]
    G --> H[Save to Google Sheets]
    G --> I[Find Best Ad]
    I --> J[Build Report]
    J --> K[Email Report - Gmail]
```

## ✨ Key Features

- Automated Facebook Ads data collection.
- AI-powered advertisement analysis.
- Individual advertisement processing.
- Structured data extraction using JavaScript.
- API request frequency management.
- Best advertisement identification.
- Automated Google Sheets integration.
- AI-powered reporting.
- Automated Gmail notifications.

## 📸 Workflow Screenshots

### n8n Workflow

![n8n Workflow](screenshots/workflow%20N8N.png)

### Demo Video

A workflow demonstration video is available in the `screenshots` folder.

## 📁 Project Structure

```text
mysivi-fb-ad-analyzer-n8n/
│
├── README.md
│
├── workflow/
│   └── MySivi Ad Analysis.json
│
└── screenshots/
    ├── workflow N8N.png
    └── video .mp4
```

## 🚀 Getting Started

### Prerequisites

Before running this workflow, you need:

- n8n (Cloud or Self-hosted)
- Apify account and API access
- Google Gemini API access
- Google Sheets account
- Gmail account

### Installation

**Step 1: Clone the Repository**

```bash
git clone https://github.com/dipanshu-2106/mysivi-fb-ad-analyzer-n8n.git
```

**Step 2: Import Workflow**

1. Open your n8n instance.
2. Import the JSON workflow file.
3. Configure the required nodes.

**Step 3: Configure Credentials**

Connect the following services inside n8n:

- Apify API
- Google Gemini
- Google Sheets
- Gmail

**Step 4: Configure Google Sheets**

Select your destination spreadsheet for storing advertisement analysis results.

**Step 5: Execute Workflow**

Click Execute Workflow in n8n to start the automation.

## 🔐 Security

- Never upload API keys or access tokens to GitHub.
- Remove sensitive credentials from exported workflow JSON.
- Use n8n Credentials to securely manage integrations.
- Do not expose private account information.

## 🔮 Future Improvements

- Competitor-wise advertisement analysis.
- Advertisement sentiment analysis.
- AI-generated marketing recommendations.
- Performance comparison between advertisements.
- Automated scheduled analysis.
- Interactive analytics dashboard using Power BI or Streamlit.

## 👨‍💻 Author

**Dipanshu Gupta**

B.Tech – Computer Science Engineering  
A.K. University

- GitHub: [dipanshu-2106](https://github.com/dipanshu-2106)
- LinkedIn: [Dipanshu Gupta](https://www.linkedin.com/in/dipanshu-gupta-32b967317/)

---

⭐ If you find this project useful, consider giving this repository a star!

**Built with n8n + AI + Automation ❤️**
