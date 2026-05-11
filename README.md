# 🚀 Hacker News Telegram Automation

An automated **n8n** workflow that tracks the latest "automation" trends on Hacker News and delivers them directly to your Telegram.

![n8n Workflow](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-logo.png)

## 📋 Overview

This project provides a ready-to-use n8n workflow designed to keep you updated with the latest stories in the automation world. It fetches top results from the Hacker News API (via Algolia) and sends the top 3 stories to a specified Telegram chat every morning.

## ✨ Features

- ⏰ **Daily Briefing**: Automatically triggers every day at 9:00 AM.
- 🔍 **Smart Filtering**: Searches for "automation" related stories.
- 📊 **Curated Content**: Limits output to the top 3 most relevant stories to avoid spam.
- 📱 **Telegram Integration**: Beautifully formatted messages delivered straight to your mobile or desktop.

## 🛠️ Workflow Architecture

The workflow consists of four main stages:
1. **Schedule Trigger**: Fires daily at 9:00 AM.
2. **HTTP Request**: Queries the Algolia Hacker News API.
3. **Limit Node**: Ensures only the top 3 items are processed.
4. **Telegram Node**: Formats and sends the message (Title + URL).

## 🚀 Getting Started

### Prerequisites
- An active [n8n](https://n8n.io/) instance.
- A [Telegram Bot](https://core.telegram.org/bots#6-botfather) and your `Chat ID`.

### Installation
1. Download the `My workflow.json` file.
2. Open your n8n instance.
3. Click on **Workflows** > **Import from File...** and select the downloaded JSON.
4. Open the **Send a text message** (Telegram) node.
5. Create or select your **Telegram credentials**.
6. Update the `Chat ID` in the node parameters.
7. Set the workflow to **Active**.

## ⚙️ Configuration

| Node | Parameter | Value |
| :--- | :--- | :--- |
| **Schedule Trigger** | Interval | Daily at 09:00 |
| **HTTP Request** | URL | `https://hn.algolia.com/api/v1/search?query=automation&tags=story` |
| **Limit** | Max Items | 3 |
| **Telegram** | Chat ID | *Your Telegram Chat ID* |

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
*Created as part of the AI in Practice course.*
