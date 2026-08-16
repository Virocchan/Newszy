# Newszy 📰

Newszy is an automated news aggregation pipeline built with **n8n**. It fetches articles from multiple RSS feeds, extracts and summarizes content using Groq AI, stores the data in a PostgreSQL database, and sends formatted updates directly to a Telegram bot.

## 🚀 Features

*   **Multi-Source Aggregation:** Pulls data from up to three different RSS feeds simultaneously.
*   **AI Summarization:** Utilizes the Groq API to extract key information and generate concise, 1-2 sentence summaries for every article.
*   **Duplicate Filtering:** Automatically identifies and removes duplicate articles before processing.
*   **Database Logging:** Archives all processed articles and AI summaries into a PostgreSQL database.
*   **Telegram Delivery:** Broadcasts beautifully formatted news alerts to a Telegram chat.

## 🛠️ Setup & Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Virocchan/Newszy.git](https://github.com/Virocchan/Newszy.git)
    ```
2.  **Import to n8n:**
    *   Open your n8n instance.
    *   Go to **Workflows** -> **Add Workflow**.
    *   Click the **...** menu in the top right and select **Import from File**.
    *   Select the `news.json` file from this repository.
3.  **Configure Credentials:**
    You will need to set up the following credentials inside n8n for the nodes to function:
    *   **Groq API Key:** For the Groq Chat Model.
    *   **PostgreSQL Credentials:** For the database connection.
    *   **Telegram Bot Token:** For the Telegram output node.
4.  **Activate:** 
    Toggle the workflow to **Active** (Publish) to start the Schedule Trigger.
