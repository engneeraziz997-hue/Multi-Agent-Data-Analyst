# Multi-Agent Data Analyst

**An intelligent multi-agent system that automatically analyzes CSV datasets using four specialized AI agents, covering data exploration, analysis planning, Python code generation and execution, self-correction, and natural-language insight generation.**

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-LangGraph-purple.svg)](https://www.langchain.com/langgraph)
[![LLM](https://img.shields.io/badge/LLM-GPT--4.1--mini-green.svg)](https://openai.com/)
[![Interface](https://img.shields.io/badge/Interface-Streamlit-red.svg)](https://streamlit.io/)

---

## Table of Contents

- [Overview](#1-overview)
- [Problem Statement](#2-problem-statement)
- [Key Features](#3-key-features)
- [How It Works](#4-how-it-works)
- [System Architecture](#5-system-architecture)
- [Multi-Agent Design](#6-multi-agent-design)
- [Agentic System Concepts](#7-agentic-system-concepts)
- [Security and Code Execution](#8-security-and-code-execution)
- [Technology Stack](#9-technology-stack)
- [Project Structure](#10-project-structure)
- [Prerequisites](#11-prerequisites)
- [Installation](#12-installation)
- [Configuration](#13-configuration)
- [Usage](#14-usage)
- [Execution Workflow](#15-execution-workflow)
- [Limitations](#16-limitations)
- [Future Improvements](#17-future-improvements)
- [License](#18-license)
- [Author](#19-author)

---

## 1. Overview

Multi-Agent Data Analyst is an AI-powered data analysis system designed to automate the process of exploring, analyzing, and interpreting CSV datasets through a coordinated team of four specialized AI agents.

Built with **LangGraph**, the system implements a structured multi-agent architecture rather than a simple Large Language Model (LLM) wrapper.

It uses a shared state mechanism, structured outputs, conditional routing, a self-correction loop, and an isolated code execution process to coordinate the analytical workflow.

The system automatically:

- Examines dataset structure and statistical properties.
- Determines suitable analytical approaches and visualizations.
- Generates Python code using pandas and Plotly.
- Executes generated code and attempts to correct execution failures.
- Interprets generated visualizations and produces natural-language insights.

A web interface powered by **Streamlit** allows users to upload CSV files, initiate the analysis workflow, and explore interactive visualizations alongside written analytical findings.

The system is **data-agnostic**: it does not rely on hardcoded column names or predefined dataset schemas. Instead, it dynamically adapts its analysis to the structure and characteristics of each uploaded dataset.

---

## 2. Problem Statement

Traditional data analysis often requires users to manually inspect datasets, identify relevant analytical methods, write code, execute it, troubleshoot errors, and interpret the results.

This process can be time-consuming and requires programming and data analysis expertise.

This project addresses these challenges by introducing a coordinated multi-agent workflow that automates the analytical process while maintaining clear separation of responsibilities between specialized agents.

The system combines deterministic data inspection with LLM-driven reasoning and executable Python code to produce data-grounded analytical results.

---

## 3. Key Features

- **Automated CSV Analysis:** Upload and analyze datasets without manually defining column names or schemas.
- **Multi-Agent Architecture:** Four specialized agents collaborate through a shared state managed by LangGraph.
- **Deterministic Data Exploration:** Uses pandas to extract reliable dataset statistics and structural information.
- **Intelligent Analysis Planning:** Uses LLM-based structured outputs to determine suitable analyses and visualizations.
- **Dynamic Python Code Generation:** Generates executable analytical code based on the discovered dataset structure.
- **Automated Code Execution:** Executes generated Python code in a separate subprocess.
- **Self-Correction Mechanism:** Detects execution failures and retries code generation using the previous code and error message.
- **Interactive Visualizations:** Generates interactive charts using Plotly.
- **Natural-Language Insights:** Converts analytical outputs into readable explanations and findings.
- **Data-Agnostic Design:** Supports datasets with different structures without relying on predefined column names.
- **Web-Based Interface:** Provides an accessible analysis workflow through Streamlit.

---

## 4. How It Works

The system processes uploaded CSV files through the following stages:

1. **Data Exploration:** Inspects columns, data types, missing values, and descriptive statistics.
2. **Analysis Planning:** Determines appropriate analytical operations and visualization strategies based on the discovered dataset characteristics.
3. **Code Generation:** Generates Python code using pandas and Plotly.
4. **Code Execution:** Executes the generated code in a separate process.
5. **Self-Correction:** If execution fails, the error message and previous code are returned to the Coder agent for correction.
6. **Insight Generation:** Interprets the resulting visualizations and analytical outputs to produce natural-language conclusions.

The workflow is orchestrated by LangGraph and presented through a Streamlit interface.

---

## 5. System Architecture

The system consists of four specialized agents coordinated through a shared state.

Agents do not directly invoke one another. Instead, each agent reads the required information from the shared state and writes its own results back to it.

This design promotes modularity, independent testing, and component replaceability.

### Architecture Diagram

```mermaid
graph TD
    START([CSV Upload]) --> EXP[Explorer Agent]
    EXP --> PLAN[Planner Agent]
    PLAN --> CODE[Coder Agent]
    CODE -->|Execution Successful| WRITE[Writer Agent]
    CODE -->|Execution Error + Attempts Remaining| CODE
    CODE -->|Maximum 3 Attempts Reached| WRITE
    WRITE --> END([Interactive Charts + Insights])
```

### Workflow Components

| Component | Responsibility |
|---|---|
| Explorer | Dataset inspection and deterministic statistical analysis |
| Planner | Analysis strategy selection and structured planning |
| Coder | Python code generation, execution, and self-correction |
| Writer | Interpretation and natural-language insight generation |
| Shared State | Stores and coordinates information exchanged between agents |
| LangGraph | Controls execution flow and conditional routing |
| Streamlit | Provides the user-facing web interface |

---

## 6. Multi-Agent Design

Each agent has a clearly defined responsibility and uses a different execution strategy depending on the nature of its task.

### 6.1 Explorer Agent

**Responsibility:** Dataset inspection and statistical profiling.

**Technology:** pandas.

The Explorer performs deterministic data analysis to establish reliable facts about the uploaded dataset.

Its responsibilities include:

- Identifying dataset columns.
- Detecting data types.
- Counting rows and columns.
- Identifying missing values.
- Calculating descriptive statistics.
- Extracting relevant dataset characteristics.

**Design Rationale:**

Dataset properties such as row counts, column names, and data types are factual information that should be calculated programmatically rather than generated by an LLM.

This reduces hallucination risks and establishes a reliable foundation for subsequent agents.

### 6.2 Planner Agent

**Responsibility:** Analytical strategy selection.

**Technology:** LLM + Pydantic Structured Output.

The Planner analyzes the dataset profile produced by the Explorer and determines which analytical operations and visualizations are appropriate.

Its output is constrained by a Pydantic schema rather than unrestricted natural-language text.

**Design Rationale:**

The Planner's output serves as an input contract for the Coder agent.

Using structured outputs ensures predictable data exchange between agents and reduces ambiguity in downstream execution.

### 6.3 Coder Agent

**Responsibility:** Python code generation, execution, and self-correction.

**Technology:** LLM + pandas + Plotly + subprocess.

The Coder receives the analytical plan and generates Python code to perform the requested analysis and create visualizations.

Its responsibilities include:

- Generating executable Python code.
- Implementing analytical operations.
- Creating Plotly visualizations.
- Executing generated code in a separate process.
- Detecting execution failures.
- Correcting code based on execution errors.

**Self-Correction Mechanism:**

When code execution fails, the system returns the generated code and its associated error message to the Coder agent.

The agent then attempts to generate a corrected version.

The retry process is controlled by a maximum attempt limit (`MAX_CODE_ATTEMPTS`), set to three attempts.

**Design Rationale:**

Generated code must be executable, not merely syntactically plausible. The execution-and-feedback cycle provides a practical mechanism for detecting and correcting implementation errors.

### 6.4 Writer Agent

**Responsibility:** Analytical interpretation and natural-language reporting.

**Technology:** LLM.

The Writer receives the analytical results and generated visualizations and transforms them into readable explanations and conclusions.

Its responsibilities include:

- Interpreting analytical outputs.
- Explaining visualization results.
- Identifying relevant patterns and observations.
- Producing clear, human-readable conclusions.

Unlike the Planner, the Writer uses free-form text because its output is intended for human readers rather than another software component.

A higher temperature setting is used to support more natural and fluent language generation.

---

## 7. Agentic System Concepts

This project implements several practical architectural patterns used in modern agentic systems.

### 7.1 Shared State and Reducers

The system uses a strongly defined shared state based on Python's `TypedDict`.

Each state field has an update policy that determines how information is maintained throughout the workflow.

Two primary update strategies are used:

- **Overwrite:** Replaces previous values with the latest result.
- **Accumulation:** Retains previous values by appending new entries using reducers such as `operator.add`.

This allows the system to maintain both current execution results and historical information, including previous code generation attempts.

### 7.2 Structured Outputs as Inter-Agent Contracts

Structured outputs are used whenever the output of one agent becomes the input of another.

The Planner uses Pydantic schemas to enforce predictable output structures.

In contrast, the Writer produces unrestricted natural-language text because its results are intended for direct human consumption.

This distinction creates a clear boundary between machine-oriented communication and human-oriented reporting.

### 7.3 Conditional Routing and Self-Correction

LangGraph conditional edges control the workflow after code execution.

A routing function examines the shared state and determines the next execution step.

- If execution succeeds, the workflow proceeds to the Writer.
- If execution fails and retry attempts remain, the Coder receives the failed code and error message.
- If the maximum number of attempts is reached, the workflow proceeds to the Writer.

This mechanism provides controlled retry behavior and prevents unlimited execution loops.

### 7.4 Anti-Hallucination Grounding

The system separates factual data extraction from LLM-based reasoning.

The Explorer establishes the dataset's actual properties before the other agents begin their tasks.

Additional validation is applied to generated outputs, including filtering column names suggested by the Planner that do not exist in the actual dataset.

This reduces reliance on unverified LLM-generated assumptions.

### 7.5 Separation of Engine and Interface

The LangGraph workflow operates as an independent analytical engine.

Streamlit acts only as the presentation layer responsible for file uploads, workflow initiation, and result visualization.

This separation allows the analytical engine to be reused independently of the current user interface.

---

## 8. Security and Code Execution

Executing code generated by an LLM introduces security risks that must be explicitly considered.

This project uses a subprocess-based execution mechanism with documented security boundaries.

### 8.1 Threat Model

The current implementation assumes:

- Local execution.
- User-provided datasets.
- A non-adversarial LLM.
- Primary risks arising from incorrect or defective generated code rather than intentionally malicious code.

Potential failures include invalid column references, incorrect operations, and infinite loops.

### 8.2 Implemented Isolation Mechanism

Generated code is executed through Python's `subprocess` module.

The execution process uses a restricted environment configuration and a timeout mechanism.

| Threat | Protection Status | Mitigation |
|---|---|---|
| Application process disruption | Protected to a degree | Separate subprocess |
| Infinite execution loops | Protected | Execution timeout |
| Access to `OPENAI_API_KEY` | Protected through environment isolation | Minimal environment variables are passed to the subprocess |
| Unauthorized filesystem access | Not protected | Subprocess inherits the operating system user's permissions |
| Network access | Not protected | No network-level isolation is implemented |

### 8.3 Security Limitations

**Important:** A subprocess is not a true security sandbox.

Although it provides process separation and limits certain execution failures, it does not prevent generated code from accessing the filesystem or network using the inherited operating system permissions.

Stronger isolation would require additional infrastructure, such as:

- Docker with appropriate security restrictions.
- gVisor.
- Dedicated cloud-based execution environments.
- E2B.
- Modal.

The current implementation should therefore be considered suitable for controlled local experimentation, not for executing arbitrary untrusted code in a production environment.

---

## 9. Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.12 | Core application development |
| Agent Orchestration | LangGraph | Multi-agent workflow coordination |
| LLM Provider | OpenAI | Reasoning, planning, code generation, and reporting |
| LLM Model | GPT-4.1-mini | Language model used by the agents |
| LLM Integration | langchain-openai | OpenAI model integration |
| Structured Output | Pydantic | Schema validation and inter-agent contracts |
| Data Processing | pandas | Dataset inspection and analysis |
| Visualization | Plotly | Interactive data visualization |
| Web Interface | Streamlit | User interface and workflow interaction |
| Code Execution | subprocess | Separate-process execution |
| Configuration | Environment Variables | API key and application configuration |

---

## 10. Project Structure

```text
Multi-Agent-Data-Analyst/
│
├── app.py
├── graph.py
├── state.py
├── config.py
├── data_io.py
│
├── explorer.py
├── planner.py
├── coder.py
├── execute.py
├── writer.py
│
├── requirements.txt
├── .env.example
└── .gitignore
```

### Core Files

| File | Responsibility |
|---|---|
| `app.py` | Streamlit interface, file uploads, workflow execution, and result presentation |
| `graph.py` | LangGraph construction, agent orchestration, and conditional routing |
| `state.py` | Shared state definitions using TypedDict and reducers |
| `config.py` | Centralized configuration, model settings, and execution constants |
| `data_io.py` | CSV loading and input validation |
| `explorer.py` | Explorer agent implementation and deterministic data profiling |
| `planner.py` | Planner agent implementation and Pydantic-based structured planning |
| `coder.py` | Code generation, execution coordination, and self-correction |
| `execute.py` | Subprocess-based code execution and timeout management |
| `writer.py` | Interpretation of results and natural-language insight generation |
| `requirements.txt` | Python project dependencies |
| `.env.example` | Example environment configuration |

---

## 11. Prerequisites

Before running the project, ensure that the following requirements are available:

- Python 3.12.
- An OpenAI API key.
- Git.
- Internet connectivity for API access and dependency installation.

---

## 12. Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/engneeraziz997-hue/Multi-Agent-Data-Analyst.git

cd Multi-Agent-Data-Analyst
```

### Step 2: Create a Virtual Environment

```bash
python3.12 -m venv venv
```

### Step 3: Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Configure the OpenAI API Key

Create a `.env` file in the project root directory:

```env
OPENAI_API_KEY=your_openai_api_key
```

Replace the placeholder with your actual API key.

**Security Note:** Never commit your `.env` file or expose API credentials in the repository.

### Step 6: Run the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## 13. Configuration

The application requires an OpenAI API key to communicate with the language model.

| Variable | Description | Required |
|---|---|---|
| `OPENAI_API_KEY` | Authentication key for OpenAI API access | Yes |

Additional model and execution settings are managed through the project's centralized configuration module.

---

## 14. Usage

Once the application is running:

1. Open the application in your browser.
2. Upload a CSV dataset.
3. Start the analysis by clicking **Run analysis**.
4. Wait for the four-agent workflow to complete.
5. Review the generated interactive visualizations.
6. Explore the natural-language analytical findings.

### Expected Results

The system provides:

- Dataset exploration and statistical information.
- Automatically selected analytical operations.
- Generated and executed Python code.
- Interactive Plotly visualizations.
- Natural-language analytical conclusions.

---

## 15. Execution Workflow

The complete workflow follows a sequential multi-agent execution model with conditional retry behavior.

**Stage 1 — Input Processing**

The uploaded CSV file is loaded and validated.

**Stage 2 — Data Exploration**

The Explorer extracts the dataset's structural and statistical characteristics.

**Stage 3 — Analysis Planning**

The Planner determines suitable analytical operations and visualization strategies.

**Stage 4 — Code Generation and Execution**

The Coder generates Python code and executes it through the subprocess execution mechanism.

**Stage 5 — Error Handling and Self-Correction**

Execution errors are returned to the Coder for correction, subject to the configured maximum attempt limit.

**Stage 6 — Insight Generation**

The Writer interprets the resulting analytical outputs and produces readable conclusions.

**Stage 7 — Result Presentation**

Streamlit presents the generated visualizations and analytical findings to the user.

---

## 16. Limitations

The current implementation has several known limitations:

- Code execution is not protected by a fully isolated security sandbox.
- Filesystem access is not restricted at the operating system level.
- Network access is not blocked for the subprocess.
- The system depends on OpenAI API availability and configured model access.
- Analysis quality depends on dataset quality, structure, and the correctness of generated code.
- The self-correction mechanism is limited to a maximum of three attempts.

These limitations should be considered before using the system with sensitive datasets or in production environments.

---

## 17. Future Improvements

Potential improvements include:

- [ ] Introduce Docker-based or gVisor-based execution isolation.
- [ ] Implement resource limits for CPU and memory consumption.
- [ ] Add network access restrictions for generated code.
- [ ] Support additional file formats such as Excel and Parquet.
- [ ] Introduce downloadable analysis reports.
- [ ] Add persistent analysis history.
- [ ] Implement advanced data validation and profiling.
- [ ] Add support for additional LLM providers.
- [ ] Improve visualization selection and analytical evaluation.
- [ ] Introduce comprehensive automated testing.

---

## 18. License

Specify the project's license in the `LICENSE` file.

---

## 19. Author

**Abdulaziz Alzomor**

AI Engineer | Backend Developer

- **GitHub:** https://github.com/engneeraziz997-hue
- **LinkedIn:** https://www.linkedin.com/in/abdulaziz-alzomor-859022424
- **Email:** engneeraziz997@gmail.com

---

## Acknowledgments

This project was built using the LangGraph ecosystem and several open-source Python libraries.

Special thanks to the developers and maintainers of the tools and frameworks that make modern agentic systems possible.

---

**If you find this project useful, consider giving it a star on GitHub.**
