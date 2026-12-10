<p align="center"><img src="https://raw.githubusercontent.com/biswal-prem-5677/google-adk-learning/main/assets/banner.svg" alt="Google ADK Learning" width="100%"/></p>

# Google ADK Learning

> A hands-on repository documenting my journey into **Google Agent Development Kit (ADK)**, multi-agent systems, tool calling, orchestration, memory, structured outputs, and AI agent deployment.

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Google ADK](https://img.shields.io/badge/Google-ADK-orange?logo=google)](https://google.github.io/adk-docs/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## About

This repository contains my implementations, experiments, and modifications while learning how to build production-oriented AI agents with Google's Agent Development Kit.

The goal is not only to follow tutorials, but to understand the underlying architecture and gradually turn the concepts into independent AI systems.

---

## Learning Roadmap

| Module | What I'm Learning |
|---|---|
| `marketing_campaign_agent` | Multi-agent orchestration and marketing workflows |
| `tools_agent` | Tool calling and Google Search integration |
| `multi_model` | Working with multiple AI models and providers |
| `structured_output` | Reliable structured responses with Pydantic |
| `sessions_and_agents` | Sessions, state, and agent memory |
| `deploying_agents` | Deploying ADK agents |
| `agents_and_callbacks` | Agent lifecycle and callbacks |
| `agentspan_demo` | Durable execution and resilient agent workflows |

---

## Modules

### 01. Marketing Campaign Agent

`marketing_campaign_agent/`

A multi-agent workflow exploring:

- Market research
- Campaign strategy
- Messaging
- Ad copy generation
- Visual concepts
- Agent orchestration

### 02. Tools and Tool Calling

`tools_agent/`

Exploring how AI agents interact with:

- Built-in tools
- Custom tools
- Google Search
- External capabilities

### 03. Multi-Model Orchestration

`multi_model/`

Experiments with using different AI models and providers within agent workflows.

### 04. Structured Output

`structured_output/`

Exploring reliable structured responses using:

- Pydantic
- Schemas
- Structured agent outputs

### 05. Sessions and Agents

`sessions_and_agents/`

Learning about:

- Sessions
- State
- Memory
- Multi-turn interactions
- Agent context

### 06. Agent Deployment

`deploying_agents/`

Exploring the deployment of ADK agents and production-oriented workflows.

### 07. Agents and Callbacks

`agents_and_callbacks/`

Exploring:

- Before-agent callbacks
- After-agent callbacks
- Lifecycle management
- Logging
- Input/output processing

### 08. Durable Execution

`agentspan_demo/`

Exploring durable AI agent execution and workflows that can recover from interruptions or failures.

---

## Tech Stack

- **Python**
- **Google Agent Development Kit (ADK)**
- **Gemini**
- **Google Search**
- **Pydantic**
- **Python Dotenv**
- **Multi-Agent Orchestration**

---

## Project Structure

```text
google-adk-learning/
│
├── agents_and_callbacks/
├── agentspan_demo/
├── deploying_agents/
├── marketing_campaign_agent/
├── multi_model/
├── sessions_and_agents/
├── structured_output/
├── tools_agent/
│
├── .gitignore
├── README.md
└── requirements.txt
