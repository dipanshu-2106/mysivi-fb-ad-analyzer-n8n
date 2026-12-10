# 🚀 AI-Powered Facebook Ads Analysis & Reporting Automation (n8n)

An AI-powered workflow built using **n8n, Apify, Google Gemini, Google Sheets, and Gmail** to automate Facebook Ads data collection, analysis, ranking, and reporting.

This project collects Facebook Ads data, extracts important advertising information, uses Google Gemini to analyze individual advertisements, identifies the best-performing ad based on AI analysis, stores the analyzed results in Google Sheets, and automatically sends an analysis report through Gmail.

---

## 📌 Project Overview

Analyzing multiple Facebook advertisements manually can be time-consuming, especially when dealing with large amounts of advertising data.

This workflow automates the entire process using AI and workflow automation.

It collects Facebook Ads data through Apify, extracts relevant information, analyzes each advertisement using Google Gemini, identifies the best advertisement, and generates an automated report.

### 🎯 Key Objectives

- Automate Facebook Ads data collection.
- Extract important information from advertisements.
- Use Google Gemini for AI-powered ad analysis.
- Analyze advertisements individually.
- Identify the best advertisement based on AI-generated analysis.
- Store analyzed advertising data in Google Sheets.
- Generate a structured analysis report.
- Automatically deliver the report through Gmail.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Apify | Facebook Ads data scraping |
| Google Gemini | AI-powered advertisement analysis |
| JavaScript | Data extraction, parsing, and report generation |
| Google Sheets | Store analyzed advertisement data |
| Gmail API | Automated email reporting |

---

## ⚙️ Workflow Architecture

The automation consists of the following steps:

### 1. Manual Trigger
The workflow starts when the user manually executes it from n8n.

### 2. Scrape Facebook Ads (Apify)
- Sends a request to the Apify API.
- Collects Facebook advertisement data.
- Retrieves multiple advertisements for analysis.

### 3. Extract Ad Fields
A JavaScript code node processes the scraped data and extracts relevant advertisement fields.

This prepares structured data for the AI analysis stage.

### 4. Loop Over Ads
The workflow processes advertisements individually using a loop.

This allows each advertisement to be analyzed separately.

### 5. Analyze Ad (Google Gemini)
Google Gemini analyzes each advertisement and generates AI-powered insights.

The analysis is performed individually for each collected advertisement.

### 6. Wait 5 Seconds (Rate Limit)
A 5-second delay is introduced between iterations to control the request frequency and reduce the possibility of API rate-limit errors.

### 7. Parse Gemini Output
The JavaScript code node processes the Gemini responses and converts them into structured data.

The parsed results are then sent to two separate branches.

### 8. Save to Google Sheets
The analyzed advertisement data is appended to Google Sheets.

This provides a centralized location to store and review the analysis results.

### 9. Find Best Ad
The workflow identifies the best advertisement from the analyzed results based on the available AI analysis.

### 10. Build