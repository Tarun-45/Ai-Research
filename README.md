# 🤖 AI Multi-Agent Researcher

An intelligent **multi-agent AI research system** that automatically researches a given topic by using multiple specialized AI agents, gathers information from different sources, analyzes the collected information, and generates a comprehensive research report.

The project uses **Agentic AI, LangGraph, LLMs, web search, and structured workflows** to divide a complex research task into smaller tasks and execute them collaboratively.

---

## 🚀 Key Features

* 🔎 **Automated Web Research** – Searches for relevant information from multiple sources.
* 🤖 **Multi-Agent Architecture** – Multiple specialized agents collaborate on a single research task.
* 🧠 **LLM-Powered Analysis** – Uses LLMs to analyze and summarize collected information.
* 📚 **Source Gathering** – Collects information from different web sources.
* ✍️ **Report Generation** – Produces a structured final research report.
* 🔄 **Agentic Workflow** – Uses LangGraph to control the flow between agents.
* 🛠️ **Tool Calling** – Agents can use external tools such as search utilities.
* 📊 **Research Planning** – Breaks complex research questions into smaller subtasks.
* ⚡ **Parallel Research** – Different research agents can investigate different aspects simultaneously.

---

## 🏗️ Architecture

```text
                         User Query
                             │
                             ▼
                    ┌─────────────────┐
                    │ Research Planner│
                    │      Agent      │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
       ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
       │ Researcher  │ │ Researcher  │ │ Researcher  │
       │    Agent    │ │    Agent    │ │    Agent    │
       │             │ │             │ │             │
       │ Web Search  │ │ Web Search  │ │ Web Search  │
       └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
              │               │               │
              └───────────────┼───────────────┘
                              ▼
                    ┌─────────────────┐
                    │  Analyst Agent  │
                    │                 │
                    │ Compare &       │
                    │ Analyze Results │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Writer Agent   │
                    │                 │
                    │ Generate Final  │
                    │ Research Report │
                    └────────┬────────┘
                             │
                             ▼
                       Final Report
```

---

## 🧠 Agents

### 1. Research Planner Agent

Responsible for understanding the user's research question and breaking it into smaller research tasks.

**Example:**

```text
User Query:
"Impact of Generative AI on Software Development"

Tasks:

1. Current GenAI adoption in software development
2. Benefits of GenAI for developers
3. Risks and limitations
4. Productivity impact
5. Future trends
```

---

### 2. Researcher Agents

Each researcher specializes in a particular subtopic.

For example:

```text
Researcher 1 → GenAI adoption
Researcher 2 → Developer productivity
Researcher 3 → Risks & limitations
Researcher 4 → Future trends
```

Each agent searches for relevant information and returns the collected findings.

---

### 3. Analyst Agent

The analyst receives the research results from multiple agents.

Responsibilities:

* Compare information
* Identify important findings
* Remove irrelevant information
* Detect conflicting information
* Extract key insights
* Organize research findings

---

### 4. Writer Agent

The writer converts the analyzed information into a structured report.

The final report can contain:

```text
Title
Executive Summary
Introduction
Key Findings
Detailed Analysis
Advantages
Challenges
Future Trends
Conclusion
Sources
```

---

## 🔄 Agentic Workflow

The workflow is implemented using **LangGraph**.

```text
START
  │
  ▼
Planner
  │
  ▼
Generate Research Tasks
  │
  ├──────────────┬──────────────┐
  ▼              ▼              ▼
Researcher 1  Researcher 2  Researcher 3
  │              │              │
  └──────────────┴──────────────┘
                 │
                 ▼
              Analyst
                 │
                 ▼
               Writer
                 │
                 ▼
                END
```

LangGraph manages:

* State
* Nodes
* Edges
* Conditional routing
* Agent execution
* Workflow orchestration

---

## 🛠️ Tech Stack

| Technology     | Purpose                            |
| -------------- | ---------------------------------- |
| Python         | Core programming language          |
| LangChain      | LLM application framework          |
| LangGraph      | Multi-agent workflow orchestration |
| LLM            | Reasoning and content generation   |
| Web Search API | Information retrieval              |
| FastAPI        | Backend API                        |
| Streamlit      | User interface                     |
| Pydantic       | Data validation                    |
| python-dotenv  | Environment configuration          |
| Git            | Version control                    |

---

## 📁 Project Structure

```text
AI-Multi-Agent-Researcher/
│
├── app/
│   ├── __init__.py
│   │
│   ├── agents/
│   │   ├── planner.py
│   │   ├── researcher.py
│   │   ├── analyst.py
│   │   └── writer.py
│   │
│   ├── graph/
│   │   ├── workflow.py
│   │   └── state.py
│   │
│   ├── tools/
│   │   ├── web_search.py
│   │   └── scraper.py
│   │
│   ├── services/
│   │   └── research_service.py
│   │
│   └── utils/
│       ├── logger.py
│       └── config.py
│
├── api/
│   └── main.py
│
├── frontend/
│   └── streamlit_app.py
│
├── tests/
│   ├── test_agents.py
│   └── test_workflow.py
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ How It Works

### Step 1 — User Input

The user enters a research question.

```text
"What are the latest applications of Generative AI in healthcare?"
```

### Step 2 — Planning

The planner agent converts the question into multiple research tasks.

```text
Task 1 → Healthcare applications
Task 2 → Medical diagnosis
Task 3 → Drug discovery
Task 4 → Healthcare automation
Task 5 → Risks and limitations
```

### Step 3 — Parallel Research

Multiple researcher agents independently investigate their assigned topics.

```text
Researcher 1 ──► Sources + Findings
Researcher 2 ──► Sources + Findings
Researcher 3 ──► Sources + Findings
Researcher 4 ──► Sources + Findings
```

### Step 4 — Analysis

The analyst agent combines the results.

```text
Research Results
       │
       ▼
    Analysis
       │
       ├── Important Findings
       ├── Key Statistics
       ├── Comparisons
       └── Conflicting Information
```

### Step 5 — Report Generation

The writer agent generates the final research report.

```text
Research Data
     ↓
Analysis
     ↓
LLM
     ↓
Structured Research Report
```

---

## 🧩 Example

### Input

```text
Research the impact of Generative AI on software developers.
```

### Generated Research Tasks

```text
1. GenAI coding assistants
2. Developer productivity
3. Code quality
4. Security risks
5. Future of software development
```

### Output

```text
# Impact of Generative AI on Software Development

## Executive Summary

Generative AI is changing software development by assisting
developers with code generation, debugging, documentation,
testing, and code optimization.

## Key Findings

- Improved developer productivity
- Faster code generation
- Automated documentation
- Assistance with debugging
- Increased security and reliability concerns

## Challenges

- Hallucinated code
- Security vulnerabilities
- Dependency on AI-generated solutions
- Lack of contextual understanding

## Conclusion

Generative AI is likely to become an important development
assistant while human developers remain responsible for
architecture, validation, security, and final decisions.
```

---

## 🔐 Environment Variables

Create a `.env` file:

```env
LLM_API_KEY=your_api_key
SEARCH_API_KEY=your_search_api_key
```

**Never commit API keys to GitHub.**

Add `.env` to `.gitignore`:

```text
.env
__pycache__/
*.pyc
.venv/
```

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/AI-Multi-Agent-Researcher.git

cd AI-Multi-Agent-Researcher
```

### 2. Create virtual environment

```bash
python -m venv venv
```

### 3. Activate environment

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

Create `.env` and add the required API keys.

---

## ▶️ Running the Application

### Streamlit

```bash
streamlit run frontend/streamlit_app.py
```

### FastAPI

```bash
uvicorn api.main:app --reload
```

API documentation will be available through the FastAPI Swagger interface.

---

## 📊 Future Improvements

* [ ] Add persistent research memory
* [ ] Add vector database support
* [ ] Implement RAG-based research
* [ ] Add citation verification
* [ ] Add research quality evaluation
* [ ] Add human-in-the-loop approval
* [ ] Add multi-LLM support
* [ ] Add conversation memory
* [ ] Add LangSmith tracing
* [ ] Deploy using Docker
* [ ] Deploy on AWS/Azure
* [ ] Add authentication and authorization

---

## 🎯 Learning Outcomes

This project demonstrates practical experience with:

* Generative AI
* Large Language Models
* Prompt Engineering
* LangChain
* LangGraph
* Agentic AI
* Multi-Agent Systems
* Tool Calling
* Web Search
* API Development
* FastAPI
* Streamlit
* Workflow Orchestration
* State Management
* LLM Application Development

---

## 💼 Resume Description

**AI Multi-Agent Researcher | Python, LangGraph, LangChain, LLMs, FastAPI**

> Developed a multi-agent AI research system using LangGraph and LangChain that decomposes complex research queries into specialized tasks, performs parallel web-based research through autonomous agents, analyzes and synthesizes findings, and generates structured research reports. Implemented agent orchestration, tool calling, state-based workflows, and FastAPI/Streamlit interfaces for an end-to-end Agentic AI application.

---

## 👨‍💻 Author

**Your Name**

Built as an end-to-end **Generative AI & Agentic AI project** to explore multi-agent orchestration, autonomous research, and LLM-powered workflows.
