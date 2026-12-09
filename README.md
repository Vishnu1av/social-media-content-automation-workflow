# 🚀 Social Media Content Automation Using n8n & Google Gemini

An automated social media content generation workflow built using **n8n, Google Gemini AI, Google Sheets, LinkedIn, and X (Twitter)**.

This project automates the process of collecting article content, summarizing it using AI, generating platform-specific social media posts, and publishing content to social media platforms.

The main objective is to reduce manual content creation efforts and make social media management faster, easier, and more efficient.

---

## 📌 Project Overview

Managing multiple social media platforms requires time and effort. Creating unique content, summarizing articles, and publishing posts separately on each platform can become repetitive.

This project solves that problem by building an automated workflow using n8n and Google Gemini AI.

The workflow retrieves article information from Google Sheets, generates a summary using Gemini, and then creates separate social media content for LinkedIn and X (Twitter).

### Key Features

- **Automated Article Processing:** Retrieves article information from Google Sheets.
- **AI-Powered Summarization:** Uses Google Gemini to summarize article content.
- **LinkedIn Content Generation:** Generates professional and engaging LinkedIn posts.
- **X (Twitter) Content Generation:** Creates short, engaging posts suitable for X.
- **Parallel Processing:** Generates content for multiple platforms through separate workflow branches.
- **Workflow Automation:** Reduces manual content creation and publishing tasks.
- **Customizable Prompts:** Allows modification of AI prompts to control the generated content.

---

## 🏗️ Workflow Architecture

The workflow follows a simple automated pipeline:

1. Google Sheets Trigger
2. Google Gemini – Summarize Article
3. Parallel execution of two branches:
   - LinkedIn Content Generation
   - X (Twitter) Content Generation
4. Publish the generated content to the respective platforms.

### Workflow Diagram

![Social Media Content Automation Workflow](workflow-architecture.png)

---

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| Google Gemini AI | Article summarization and content generation |
| Google Sheets | Input data source |
| LinkedIn API | Publishing LinkedIn posts |
| X (Twitter) API | Publishing posts on X |
| JSON | Workflow export and configuration |
| GitHub | Version control and project documentation |

---

## 🔄 How the Workflow Works

### 1. Google Sheets Trigger

The workflow starts when the configured Google Sheets Trigger detects the relevant spreadsheet event.

Google Sheets acts as the input source for the article information.

### 2. Article Summarization Using Google Gemini

The article information is passed to Google Gemini through an LLM chain.

Gemini analyzes the provided content and generates a concise summary.

This summary becomes the input for the next stage.

### 3. LinkedIn Content Generation

The summarized article is passed to a dedicated LinkedIn LLM chain.

Google Gemini generates a professional LinkedIn post based on the provided summary.

The generated content is then passed to the LinkedIn publishing node.

### 4. X (Twitter) Content Generation

At the same time, another workflow branch processes the article summary.

A separate Gemini LLM chain generates a short post suitable for X (Twitter), following the character limit and hashtag instructions in the prompt.

The generated content is passed to the X publishing node.

### 5. Automated Publishing

The final content is sent to the respective publishing nodes.

- LinkedIn node publishes the generated LinkedIn post.
- X node publishes the generated post, provided the required API access and credentials are configured.

---

## 📂 Project Structure

```text
social-media-content-automation-workflow/
│
├── Social-Media-Content-Automation.json
│
├── workflow-architecture.png
│
├── README.md
│
├── LICENSE
│
└── .gitignore
```

### File Description

| File | Description |
|---|---|
| `Social-Media-Content-Automation.json` | Sanitized n8n workflow export |
| `workflow-architecture.png` | Visual representation of the workflow |
| `README.md` | Project documentation |
| `LICENSE` | MIT License |
| `.gitignore` | Prevents sensitive and unnecessary files from being tracked |

---

## 🛠️ Installation and Setup

Follow these steps to configure and run the workflow.

### Prerequisites

Before starting, make sure you have:

- An n8n account or self-hosted n8n instance.
- A Google account with Google Sheets access.
- Google Gemini API access.
- LinkedIn API access and appropriate permissions.
- X Developer API access if you want to publish to X.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Vishnu1av/social-media-content-automation-workflow.git
```

Navigate to the project directory:

```bash
cd social-media-content-automation-workflow
```

### Step 2: Import the Workflow into n8n

1. Open your n8n dashboard.
2. Create a new workflow.
3. Select the workflow import option.
4. Import `Social-Media-Content-Automation.json`.
5. Review the imported nodes and connections.

**Important:** The GitHub JSON is a sanitized workflow export. You must configure your own credentials and replace the placeholder IDs before running it.

### Step 3: Configure Google Sheets

1. Connect your Google account to n8n.
2. Select your Google Sheets document.
3. Configure the spreadsheet and sheet information.
4. Ensure the article data matches the fields expected by your workflow.

### Step 4: Configure Google Gemini

1. Obtain your Gemini API credentials.
2. Add the required Google Gemini credentials in n8n.
3. Connect the credentials to the Gemini model nodes.
4. Test the summarization and content generation steps.

### Step 5: Configure Social Media Credentials

**LinkedIn:**
1. Configure LinkedIn credentials in n8n.
2. Authorize the required account and permissions.
3. Configure the LinkedIn publishing node.

**X (Twitter):**
1. Set up an X Developer account.
2. Obtain the required API access and credentials.
3. Configure the X credentials in n8n.
4. Connect them to the publishing node.

Note: X API access and publishing may require a paid API plan, depending on the available access tier.

### Step 6: Test and Activate

1. Execute the workflow manually for testing.
2. Verify the article summarization output.
3. Check the generated LinkedIn and X content.
4. Verify the publishing nodes.
5. Activate the workflow once everything is configured correctly.

---

## 🔐 Security Considerations

This repository contains a sanitized workflow export.

For security:

- Never upload API keys or access tokens to GitHub.
- Never publish private credentials or OAuth tokens.
- Keep sensitive configuration in n8n credentials.
- Avoid sharing original workflow exports containing personal or account-specific information.
- Review workflow JSON files before committing changes.

---

## 🎯 Use Cases

This workflow can be useful for:

- Social media managers.
- Digital marketing teams.
- Content creators.
- Marketing agencies.
- Developers learning n8n automation.
- Businesses looking to automate repetitive content creation tasks.

---

## 🚀 Future Improvements

Some possible enhancements for this project include:

- Add Facebook and Instagram publishing.
- Integrate additional AI models.
- Add automatic hashtag generation.
- Implement content approval before publishing.
- Add scheduled social media posting.
- Store generated content and publishing status in Google Sheets.
- Add error handling and workflow notifications.
- Generate platform-specific images using AI.

---

## 📚 Learning Outcomes

Through this project, I explored and implemented:

- Workflow automation using n8n.
- Integration of Google Gemini AI with automation workflows.
- LLM chains and prompt engineering.
- Google Sheets integration.
- Social media API integrations.
- Branching and parallel workflow execution.
- Git and GitHub for project version control.

---

## 👨‍💻 Author

**Vishnu**

GitHub: [Vishnu1av](https://github.com/Vishnu1av)

Project Repository: [Social Media Content Automation Workflow](https://github.com/Vishnu1av/social-media-content-automation-workflow)

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
