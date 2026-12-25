# Autonomous Supply Chain Risk Intelligence System

## Overview

This repository demonstrates a Multi-Agent Supply Chain Risk Intelligence System built using LangGraph. The system automates the traditionally manual process of monitoring global signals, assessing logistics impacts, and calculating inventory risks to provide executive-level strategic recommendations.

## System Architecture

The system utilizes a directed graph orchestration pattern:

- **Market Analyst Agent:** Monitors geopolitical and economic volatility.
- **Logistics Coordinator Agent:** Translates market risks into transit delays and lead-time impacts.
- **Inventory Strategist Agent:** Evaluates stock-out probabilities based on current safety stocks and logistics projections.
- **Executive Orchestrator Agent:** Synthesizes all inputs into actionable risk reports.

## Key Features

- **Autonomous State Management:** Precise state control using LangGraph's `TypedDict`.
- **Strategic Reasoning:** Moves beyond simple RAG to multi-step, multi-agent reasoning.
- **Real-world Applicability:** Solves a trillion-dollar business problem (Supply Chain Resilience).

## Getting Started

### Prerequisites

- Python 3.10+
- `langgraph`
- `langchain-openai` (or your preferred LLM provider)

### Installation

Clone the repository:

```bash
git clone https://github.com/code-with-apoorv/My-Agentic-AI.git
```

Navigate into the project:

```bash
cd My-Agentic-AI
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Usage

Run the application:

```bash
python main.py
```

## Performance & Design

The system flow ensures that each agent builds upon the verified context of the previous agent, eliminating "hallucination loops" common in unstructured agent swarms.

## License

MIT
