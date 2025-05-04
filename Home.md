# Welcome to the AI-Chatbot-LINE Wiki!

## 📚 Table of Contents

1. [LINE Setup](#line-setup)
2. [Notion Setup](#notion-setup)
3. [Environment Setup](#environment-setup)
4. [Usage](#usage)

---

## LINE Setup

**1. LINE Developers Setup**

Before developing a LINE chatbot, you'll need to create a LINE Developer account and register a Messaging API Channel.

### 1.1 Create a LINE Developer Account

1. Visit the [LINE Developers](https://developers.line.biz/) official website.
2. Log in or sign up for a LINE account.
3. Complete the registration and access the Developer Console.

### 1.2 Create a New LINE Channel

1. In the Developer Console, click “**Console**” on the left sidebar.
2. Click “**Create a new provider**” — this represents your organization or team.
3. Create a new **Messaging API** Channel:

   * Choose "Messaging API" as the channel type.
   * Fill in required info such as app name, description, category, etc.

### 1.3 Get Channel Credentials

1. **Channel ID** – Automatically generated; save this for reference.
2. **Channel Secret** – Required to verify requests from LINE; keep it secure.
3. **Channel Access Token** – Used for sending messages via the LINE Messaging API.

**2. Set Up LINE [Rich Menu](https://developers.line.biz/ja/docs/messaging-api/using-rich-menus/)**

Use the python script [upload_richmenu.py](https://github.com/StevenHsu22/AI-Chatbot-LINE/blob/main/line_setting/upload_richmenu.py) to upload sample rich menu.

## Notion Setup

**1. Create a Notion Database (Table)**

* Log in to your Notion account.
* Create a new **table database** in any page.
* Add the following columns:

  `文法`, `説明`, `例文`, `接続方法`, `類似文法`, `メモ`, `完了`
* Click "Connections" and connect your integration to the database. 

See [reference guide](https://qiita.com/Yusuke_Pipipi/items/b44cb8442932019c52c9).

* Copy the **Database ID** from the URL or use a tool like Notion API Explorer.

---

## Environment Setup

**1. Define Environment Variables (.env file)**

Create a `.env` file in the project root with the following content:

```env
# LINE API Configuration
LINE_CHANNEL_SECRET=your_line_channel_secret
LINE_CHANNEL_ACCESS_TOKEN=your_line_channel_access_token

# Base URL for local or production
BASE_URL=http://localhost:8000  # Use your LINE LIFF URL in production

# Notion API Configuration
NOTION_API_KEY=your_notion_api_key
NOTION_DATABASE_ID=your_notion_database_id

# LLM Configuration (at least one required)
LLM_API_KEY=your_llm_api_key
LLM_API_BASE_URL=your_llm_api_base_url

OPENAI_API_KEY=your_openai_api_key
OPENAI_MODEL=your_openai_model

OLLAMA_MODEL=your_ollama_model

GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_gemini_model
```

## Usage

### 1. Run Locally

```bash
pip install -r requirements.txt
./scripts/start_local.sh
```

### 2. Run Locally with Docker Compose

```bash
./scripts/start_local_docker.sh
```

### 3. Deploy to Render

**Follow these steps to deploy your bot using [Render](https://render.com/):**

1. Push your project to a GitHub repository.

2. Log in to Render and click **“New → Web Service.”**

3. Connect your GitHub repository.

4. Configure your Render service:

   * **Environment:** `Docker`
   * **Build Command:** *(Leave empty — Render will use your `Dockerfile`)*
   * **Start Command:** *(Leave empty — will use `CMD` from `Dockerfile`)*
   * **Environment Variables:** Copy all values from your `.env` file into the "Environment" section in Render.
   * **Region:** Select `Asia` or `Global` depending on your target users.

5. Click **"Deploy"** to start the deployment process.

6. After successful deployment, Render will give you a public URL like:

   ```
   https://line-llm-bot.onrender.com
   ```

7. paste this URL into the **BASE_URL** which in the .env file.