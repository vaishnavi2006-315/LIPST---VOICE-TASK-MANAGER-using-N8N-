<img width="1852" height="627" alt="image" src="https://github.com/user-attachments/assets/2a4270f9-78ae-4fff-b485-5f02da92c2ee" />

🎙️ LIPSY — AI-Powered Voice Task Manager Using n8n

**Turn your voice into organized tasks with AI.**

LIPST is an AI-powered Telegram voice assistant that converts natural-language voice messages into structured tasks, understands deadlines, assigns priorities, and automatically saves tasks to a Notion database.

Built using **n8n, Docker, Telegram Bot API, Whisper Speech Recognition, and Notion API**, the system simplifies personal task management through voice-based interaction.
<img width="935" height="637" alt="image" src="https://github.com/user-attachments/assets/c74bf8b5-f03c-499c-a908-5d6fcd1af6b4" />

---

## 📌 Project Overview

Managing daily tasks manually can be time-consuming. Remembering deadlines, organizing multiple activities, and tracking task progress can become difficult.

LIPST addresses this problem by allowing users to simply send a voice message through Telegram.

The system automatically:

- Receives voice messages through Telegram.
- Converts speech into text using Whisper.
- Extracts multiple tasks from a single message.
- Identifies deadlines and relative dates.
- Assigns task priorities.
- Creates individual task entries in Notion.
- Sends confirmation messages through Telegram.

The goal is to make task management faster, easier, and more accessible through natural conversation.

---
<img width="1778" height="726" alt="image" src="https://github.com/user-attachments/assets/18e22d24-f751-413d-b1df-526f6da8f16d" />

## ✨ Features

### 1. Voice-Based Task Creation
- Send voice messages directly through Telegram.
- Automatic audio file retrieval.
- Speech-to-text conversion using Whisper.

### 2. Multiple Task Extraction
- Extract multiple tasks from one voice message.
- Create separate Notion records for each task.
- Identify individual task descriptions and deadlines.

### 3. Natural Language Deadline Detection
Supports expressions such as:
- Today
- Tomorrow
- Friday
- Sunday
- Next Monday
- In 3 days
- In 2 weeks

### 4. Automatic Priority Detection
- Identifies urgency-related keywords.
- Assigns High or Normal priority based on the configured rules.

### 5. Notion Integration
Automatically stores:
- Task name
- Priority
- Status
- Deadline

### 6. Telegram Confirmation
Receives confirmation messages after tasks are successfully created.

### 7. Self-Hosted Automation
- Runs n8n using Docker.
- Uses persistent Docker volumes.
- Supports external Telegram webhook connectivity through Cloudflare Tunnel.

---
![Uploading image.png…]()

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation engine |
| Docker | Containerization |
| Docker Compose | Container management |
| Telegram Bot API | Voice message input and notifications |
| Whisper | Speech recognition |
| Python-independent JavaScript Code Node | Task extraction and date processing |
| Notion API | Task storage and management |
| Cloudflare Tunnel | Public HTTPS access for Telegram webhooks |
| PowerShell | Local environment management |
| Git & GitHub | Version control and project hosting |

---

## 🏗️ System Architecture

```text
                 USER
                   |
                   |
          Telegram Voice Message
                   |
                   v
          Telegram Trigger
                   |
                   v
          Telegram Get File
                   |
                   v
           Audio Binary Data
                   |
                   v
          Whisper Speech API
                   |
                   v
          Speech-to-Text Output
                   |
                   v
             JavaScript
            Code Processing
                   |
          +--------+--------+
          |                 |
          v                 v
      Task Extraction   Date Detection
          |                 |
          +--------+--------+
                   |
                   v
           Priority Detection
                   |
                   v
             Notion API
                   |
                   v
          Notion Task Database
                   |
                   v
          Telegram Confirmation
                   |
                   v
                  USER
```

### Workflow Explanation

**1. Telegram Trigger**

Listens for incoming Telegram messages and detects voice messages.

**2. Telegram Get File**

Retrieves the audio file from Telegram and provides it as binary data.

**3. Whisper Speech Recognition**

Sends the audio file to the Whisper transcription service and receives the recognized text.

**4. JavaScript Code Processing**

Processes the transcription to identify:
- Individual tasks
- Deadline expressions
- Relative dates
- Task priorities

Each extracted task is converted into an individual structured output item.

**5. Notion Integration**

Creates separate database records for the extracted tasks.

**6. Telegram Confirmation**

Sends a confirmation message to the user after task creation.

---

## 🗄️ Notion Database Structure

The project uses a Notion database named `tasks`.

| Property | Type | Description |
|---|---|---|
| task | Title | Task description |
| priority | Select | Normal / High |
| status | Select | In progress |
| deadline | Date | Task deadline |

Example:

| Task | Priority | Status | Deadline |
|---|---|---|---|
| Complete AI assignment | Normal | In progress | Friday |
| Prepare PowerPoint | Normal | In progress | Sunday |
| Submit project report | Normal | In progress | In 3 days |

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. [Git](https://git-scm.com/downloads)
3. [Telegram](https://telegram.org/)
4. A [Notion account](https://www.notion.so/)
5. A [GitHub account](https://github.com/)

You also need a Telegram bot, a Notion integration, and a working Whisper transcription service.

### Step 1: Clone the Repository

Open PowerShell:

```powershell
git clone https://github.com/vaishnavi2006-315/LIPST---VOICE-TASK-MANAGER-using-N8N-.git
```

Navigate into the project:

```powershell
cd LIPST---VOICE-TASK-MANAGER-using-N8N-
```

### Step 2: Start Docker Desktop

Make sure Docker Desktop is running.

Verify Docker:

```powershell
docker --version
docker compose version
```

### Step 3: Configure Docker Compose

Open the `docker-compose.yml` file.

Configure the n8n service with the required environment variables:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    container_name: n8n
    restart: unless-stopped

    ports:
      - "5678:5678"

    environment:
      GENERIC_TIMEZONE: Asia/Kolkata
      TZ: Asia/Kolkata
      N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS: "true"

      WEBHOOK_URL: ${WEBHOOK_URL}
      N8N_EDITOR_BASE_URL: ${WEBHOOK_URL}
      N8N_HOST: ${N8N_HOST}
      N8N_PROTOCOL: https
      N8N_PROXY_HOPS: "1"

    volumes:
      - n8n_data:/home/node/.n8n

volumes:
  n8n_data:
```

Create a local `.env` file containing your current public tunnel URL:

```env
WEBHOOK_URL=https://your-current-tunnel.trycloudflare.com/
N8N_HOST=your-current-tunnel.trycloudflare.com
```

Replace the example values with your actual tunnel URL.

**Important:** Do not upload `.env` or any API keys, bot tokens, or credentials to GitHub.

### Step 4: Start n8n

Run:

```powershell
docker compose up -d
```

Check the running container:

```powershell
docker ps
```

View logs:

```powershell
docker logs n8n --tail 30
```

### Step 5: Open n8n

Open your browser and visit:

```text
http://localhost:5678
```

Complete the initial n8n setup if this is a new installation.

For your existing installation, use the saved n8n account.

### Step 6: Configure Cloudflare Tunnel

Telegram webhooks require a publicly accessible HTTPS endpoint.

For local development, start Cloudflare Tunnel:

```powershell
docker run -d --name n8n-tunnel --network n8n-project_default cloudflare/cloudflared:latest tunnel --url http://n8n:5678
```

Find the generated URL:

```powershell
docker logs n8n-tunnel 2>&1 | Select-String "trycloudflare.com"
```

Update the `.env` values and restart n8n if the tunnel URL changes.

Quick Tunnel URLs are temporary and can change when the tunnel restarts. This setup is intended for development and testing, not production hosting.

### Step 7: Configure Telegram

1. Open Telegram.
2. Search for `@BotFather`.
3. Create a new bot using `/newbot`.
4. Copy the generated bot token.
5. Open n8n.
6. Create Telegram credentials.
7. Add your bot token securely.
8. Configure the Telegram Trigger node.
9. Activate the workflow.

Never commit the bot token to GitHub.

### Step 8: Configure Whisper

Start or configure the Whisper service.

The existing project uses:

```text
http://whisper:9000/v1/audio/transcriptions
```

The Whisper service must be running and connected to the same Docker network as n8n.

Configure the HTTP Request node with:

- Method: POST
- Endpoint: `http://whisper:9000/v1/audio/transcriptions`
- Authentication: None
- Header: Authorization Bearer token
- Body Content Type: Multipart Form-Data
- Binary File Field: `data`
- Form Field Name: `file`
- Model: `whisper-1`

Keep the API key in a secure credential or environment variable.

### Step 9: Configure Notion

1. Open Notion.
2. Create a database named `tasks`.
3. Add the required properties.
4. Create a Notion integration.
5. Copy its secret into n8n credentials.
6. Share the database with the integration.
7. Configure the Notion Create Page node.
8. Map the extracted task fields to their corresponding database properties.

### Step 10: Test the Workflow

Send this voice message to your Telegram bot:

"Complete my AI assignment by Friday, prepare a PowerPoint presentation by Sunday, submit my project report in three days, and finish my SQL practice next Monday."

Expected result:

- Four separate tasks extracted.
- Four individual Notion records created.
- Deadlines calculated automatically.
- Telegram confirmation messages sent.

---

## 📂 Project Structure

```text
LIPST-VOICE-TASK-MANAGER/
│
├── docker-compose.yml
├── .gitignore
├── .env.example
├── README.md
│
├── workflows/
│   └── telegram-task-manager.json
│
├── docs/
│   ├── architecture.md
│   └── setup-guide.md
│
└── screenshots/
    ├── workflow.png
    ├── telegram-output.png
    └── notion-database.png
```

This is the recommended repository structure. Add the workflow export and documentation files when available.

---

## 📤 Importing the n8n Workflow

If the exported
