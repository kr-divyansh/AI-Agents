# 🤖 Agentic AI – Learning & Projects

Welcome to my **Agentic AI Repository**! 🚀

This repository documents my journey of learning and building **Agentic AI systems** using Python, LangChain, LangGraph, and Large Language Models (LLMs).

The goal is to understand how AI agents think, make decisions, use tools, manage workflows, and solve real-world problems autonomously.

## 🎯 Learning Objectives

- Understand the fundamentals of Agentic AI.
- Learn how LLMs power intelligent agents.
- Build AI agents using LangChain.
- Design stateful workflows using LangGraph.
- Implement tool calling and function calling.
- Explore memory management and multi-agent systems.
- Build practical Agentic AI projects.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM application development |
| LangGraph | Stateful agent workflows |
| Groq | LLM inference |
| OpenAI Models | Language model integration |
| Hugging Face | Open-source models |
| Pydantic | Structured output and validation |
| FastAPI | API development |
| Streamlit | Frontend development |
| ChromaDB | Vector database |
| Git & GitHub | Version control |

## 📚 Topics Covered

### 1. Fundamentals of LLMs
- Introduction to Large Language Models
- Tokens and Embeddings
- Temperature and Model Parameters
- Prompt Engineering
- System, Human and AI Messages
- Prompt Templates
- Structured Output
- LLM Fine-Tuning
- RAG (Retrieval-Augmented Generation)

### 2. LangChain
- Introduction to LangChain
- Chat Models
- Prompt Templates
- Output Parsers
- LCEL (LangChain Expression Language)
- Chains
- Structured Output
- Tool Calling
- Agents
- Memory and Message History

### 3. LangGraph
- Introduction to LangGraph
- State and State Schema
- Nodes and Edges
- Conditional Edges
- Reducers
- Graph Compilation
- Graph Execution
- Persistence and Checkpointing
- Human-in-the-Loop
- Parallel Execution
- Cycles and Loops

### 4. Agentic AI Concepts
- What is Agentic AI?
- AI Agents vs Traditional LLM Applications
- ReAct Architecture
- Tool-Using Agents
- Planning and Reasoning
- Agent Memory
- Reflection and Self-Correction
- Multi-Agent Systems
- Human-in-the-Loop Agents

### 5. Advanced Concepts
- Multi-Agent Collaboration
- Agentic RAG
- Workflow Orchestration
- Model Context Protocol (MCP)
- Agent Evaluation
- Guardrails and Reliability
- Observability and Monitoring

## 📂 Repository Structure

```text
AGENTIC-AI/
│
├── 01_LLM_Fundamentals/
│   ├── messages.py
│   ├── prompt_templates.py
│   └── structured_output.py
│
├── 02_LangChain/
│   ├── chat_models.py
│   ├── chains.py
│   ├── output_parsers.py
│   └── tool_calling.py
│
├── 03_LangGraph/
│   ├── state.py
│   ├── nodes.py
│   ├── edges.py
│   ├── conditional_edges.py
│   └── reducers.py
│
├── 04_Agentic_AI/
│   ├── react_agent.py
│   ├── tool_agent.py
│   └── memory_agent.py
│
├── 05_Projects/
│   ├── tweet_generator/
│   ├── tweet_evaluator/
│   └── agentic_rag/
│
├── requirements.txt
├── .env.example
└── README.md
```

## 🚀 Projects

| Project | Description | Status |
|---|---|---|
| Tweet Generator | Generates engaging tweets using LLMs | 🔄 Learning |
| Tweet Evaluator | Evaluates tweets using predefined criteria | 🔄 Learning |
| Tool Calling Agent | Agent that uses external tools | 📌 Planned |
| AI Research Agent | Researches topics and generates reports | 📌 Planned |
| Agentic RAG | RAG system with autonomous retrieval workflows | 📌 Planned |
| Multi-Agent System | Multiple agents collaborating on tasks | 📌 Planned |

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd AGENTIC-AI
```

**2. Create a virtual environment**

```bash
python -m venv myenv
```

**3. Activate the environment (Windows)**

```bash
myenv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install -r requirements.txt
```

**5. Configure API keys**

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your `.env` file or expose API keys on GitHub.

## 📈 Learning Approach

My approach is based on:

1. Understanding the theoretical concepts.
2. Implementing them using Python.
3. Building practical applications.
4. Experimenting with different LLMs and frameworks.
5. Improving projects through evaluation and optimization.

## 🎯 Final Goal

To develop a strong understanding of Agentic AI and build production-oriented AI applications that can reason, plan, use tools, retrieve information, and execute
