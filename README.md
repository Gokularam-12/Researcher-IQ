# ResearchIQ AI 
### Autonomous Multi-Agent Research & Intelligence Platform

ResearchIQ AI is an AI-powered research platform that uses multiple AI agents to collect, analyse, and organize information from different sources.

It generates detailed research reports with relevant references, helping users understand complex topics quickly.

## Features

- **Autonomous Research:** Collects information based on user queries.
- **Multi-Agent Collaboration:** Specialized agents work together to complete research.
- **Source Analysis:** Collects and summarizes information from multiple sources.
- **Smart Report Generation:** Creates structured and detailed research reports.
- **Research Memory:** Maintains context throughout the research process.
- **PDF Export:** Allows users to download research reports.
- **Web Research:** Searches online sources for relevant information.

## How It Works

1. User enters a research topic.
2. Research Planner Agent creates research questions.
3. Research Agents collect information from different sources.
4. Analysis Agent reviews and summarizes the findings.
5. Report Agent generates the final research report.

## Tech Stack

- Python
- LangGraph
- LangChain
- OpenAI / Gemini
- Tavily Search API
- FastAPI
- React
- Docker

##  Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd ResearchIQ-AI
```

### 2. Configure Environment Variables

Create a `.env` file and add your API keys:

```env
OPENAI_API_KEY=your_api_key
TAVILY_API_KEY=your_api_key
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Application

```bash
python -m uvicorn main:app --reload
```

Open your browser:

```text
http://localhost:8000
```

## Project Purpose

ResearchIQ AI aims to simplify research through autonomous AI agents that work together to gather information, analyse findings, and generate useful reports.

## License

This project follows the Apache License 2.0.