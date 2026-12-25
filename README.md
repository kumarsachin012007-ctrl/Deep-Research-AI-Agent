---
title: deep_research
app_file: app.py
sdk: gradio
sdk_version: 6.14.0
---
# Deep Research AI Agent 🔍

An AI-powered Deep Research system designed to go beyond simple question answering. It takes a user's research query, gathers relevant information from the web, analyzes multiple sources, and generates comprehensive, well-structured research reports.

## 🚀 Overview

Deep Research is an intelligent multi-agent system that automates the research process. Instead of providing short, surface-level answers, it performs in-depth web research and produces detailed reports of approximately 3–4 pages, covering important insights, explanations, and relevant findings.

The system uses specialized AI agents to handle different stages of the research workflow, from planning and information gathering to analysis and report writing.

## ✨ Key Features

- **In-Depth Research:** Performs detailed research based on user queries rather than generating simple answers.

- **Real-Time Web Research:** Retrieves relevant information from online sources to support research findings.

- **Multi-Agent Architecture:** Uses specialized agents for planning, searching, researching, and writing.

- **Detailed Report Generation:** Produces comprehensive, structured reports of approximately 3–4 pages.

- **Information Analysis:** Organizes and synthesizes information gathered from multiple web sources.

- **Automated Workflow:** Coordinates different research stages to deliver a complete report with minimal user intervention.

## 🛠️ Tech Stack

- Python
- OpenAI Agents SDK
- Large Language Models (LLMs)
- Web Search and Research Tools
- Multi-Agent Architecture

## 📂 Project Structure

```text
deep_research/
│
├── app.py
├── research_manager.py
├── planner_agent.py
├── search_agent.py
├── writer_agent.py
├── email_agent.py
├── messenger.py
├── simple.py
├── styles.py
│
├── requirements.txt
└── README.md
```

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/kumarsachin012007-ctrl/Deep-Research-AI-Agent.git
cd deep_research
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root and add the required API keys.

```env
OPENAI_API_KEY=your_api_key
```

Add any additional credentials required by your configured services.

### 5. Run the application

```bash
python app.py
```

## 🎯 Project Goal

The goal of this project is to explore how autonomous AI agents can collaborate to perform complex tasks, retrieve information from the web, and transform raw information into meaningful research reports.

Rather than simply answering questions, the system aims to function as an AI research assistant capable of conducting structured, multi-step research.