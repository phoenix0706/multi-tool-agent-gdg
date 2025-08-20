# Weather & Time Agent (Google ADK Demo)

This is a simple AI **Agent** built using the [Google Agent Development Kit (ADK)](https://github.com/google-deepmind/agent-development-kit).  
The agent can answer questions about **weather** and **current time** for supported cities by calling custom Python tools.

---

## 📂 Project Structure

```
multi_tool_agent/
│── __init__.py
│── agent.py          # Main agent code
│── .env              # API key configuration
│── .venv/            # Virtual environment (optional, not checked in)
```

---

## ⚙️ Setup Instructions

### 1. Create & Activate Virtual Environment
```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows CMD
.venv\Scripts\activate.bat
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

### 2. Install Dependencies
```bash
pip install google-adk
```

### 3. Add API Key
Create a `.env` file inside `multi_tool_agent/` and paste your API key:
```bash
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_API_KEY_HERE
```

---

## 🚀 Run the Agent

From the parent folder (not inside `multi_tool_agent/`), run:

### Option 1: Interactive Dev UI
```bash
adk web
```
Open [http://localhost:8000](http://localhost:8000) in your browser.  
Select **multi_tool_agent** from the dropdown and start chatting.

### Option 2: Run in Terminal
```bash
adk run
```

---

## 💡 Example Prompts

- `What is the weather in New York?`  
- `What is the time in New York?`  
- `What is the weather in Paris?` (shows error handling)

---

## 🛠️ Features

- Uses **Gemini 2.0 Flash** model (`gemini-2.0-flash`).
- Demonstrates **tool calling** with:
  - `get_weather(city)` – returns demo weather data.
  - `get_current_time(city)` – returns local time for supported cities.
- Returns both **success** and **error** cases for learning.
- Designed to be extended (add more cities, tools, or memory).

---

## Sample Output 

![alt text](image.png)


## 🔗 References
- [Google ADK Repository](https://github.com/google-deepmind/agent-development-kit)
- [ADK Documentation](https://ai.google.dev/agents/adk/overview)
