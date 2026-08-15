````markdown
# Google ADK Learning

A hands-on learning repository for exploring **Google Agent Development Kit (ADK)** and modern multi-agent AI systems.

This repository contains my implementations, experiments, and modifications while learning how to build AI agents with Google ADK.

## Learning Roadmap

The repository currently covers the following areas:

### 1. Marketing Campaign Agent

`marketing_campaign_agent/`

A multi-agent marketing workflow covering:

- Market research
- Campaign messaging
- Ad copy generation
- Visual concept generation
- Agent orchestration

### 2. Tools and Tool Calling

`tools_agent/`

Examples of integrating tools into AI agents, including built-in and custom tools.

### 3. Multi-Model Orchestration

`multi_model/`

Experiments with using different AI models and model providers within agent workflows.

### 4. Structured Output

`structured_output/`

Examples of using structured schemas and Pydantic models to produce reliable agent outputs.

### 5. Sessions and Agents

`sessions_and_agents/`

Exploration of sessions, state management, memory, and multi-turn agent interactions.

### 6. Agent Deployment

`deploying_agents/`

Experiments and learning material related to deploying ADK agents.

### 7. Agents and Callbacks

`agents_and_callbacks/`

Advanced agent lifecycle patterns, including callbacks and execution hooks.

### 8. AgentSpan / Durable Execution

`agentspan_demo/`

Exploration of durable agent execution and workflows that can recover from interruptions or failures.

---

## Tech Stack

- Python
- Google Agent Development Kit (ADK)
- Gemini
- Google GenAI SDK
- Pydantic
- Python Dotenv
- FastAPI / Uvicorn
- Multi-agent orchestration

---

## Prerequisites

- Python 3.11+
- pip
- Google API key with access to the required Gemini models
- Basic Python knowledge

---

## Local Setup

### 1. Clone this repository

```bash
git clone https://github.com/biswal-prem-5677/google-adk-learning.git
cd google-adk-learning
````

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

### 3. Activate the environment

Linux / macOS:

```bash
source .venv/bin/activate
```

Windows:

```powershell
.venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=YOUR_GOOGLE_API_KEY
```

Never commit `.env` or other secrets to GitHub.

---

## Running the Agents

### ADK Web UI

From the repository root:

```bash
adk web .
```

Then open:

```text
http://127.0.0.1:8000
```

Select the agent you want to experiment with.

### Run an Agent from the CLI

For example:

```bash
adk run marketing_campaign_agent
```

---

## Repository Structure

```text
google-adk-learning/
├── agents_and_callbacks/
├── agentspan_demo/
├── deploying_agents/
├── marketing_campaign_agent/
├── multi_model/
├── sessions_and_agents/
├── structured_output/
├── tools_agent/
├── .gitignore
├── README.md
└── requirements.txt
```

---

## My Learning Approach

This repository is not intended to be a simple copy of tutorial material.

I use the implementations as a starting point to:

1. Understand the underlying ADK concepts.
2. Rebuild and modify agent workflows.
3. Experiment with different architectures and tools.
4. Add my own improvements and ideas.
5. Gradually turn the learned concepts into independent AI systems.

---

## Attribution

The initial learning material and project structure were inspired by the Google ADK tutorial series created by **Ahsan Ayaz**.

Original source:

https://github.com/AhsanAyaz/ai-agents-google-adk

This repository is maintained separately under my own GitHub account for learning, experimentation, and further development.

Please refer to the original repository and its license for the original tutorial source and attribution.

---

## Author

**Priyabrata Biswal**

GitHub: https://github.com/biswal-prem-5677

```
```
