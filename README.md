# Hadith_Verifier Project Overview

**Hadith Verifier** is an AI-powered research assistant designed to help users investigate Hadith narrations by searching approved Islamic sources, collecting references, and reviewing available scholarly authenticity judgments.

The project uses a multi-agent architecture built with Python, **LangChain**, and **LangGraph**. Each agent performs a specific task, while LangGraph coordinates the research workflow and manages conditional decisions.

The system aims to:

Accept Hadith text from the user.

Validate input and detect potential security threats.

Create a structured research plan.

Search approved Islamic sources.

Collect relevant references and scholarly judgments.

Evaluate the completeness and traceability of the retrieved evidence.

Generate a research report based on the verification decision.

Record workflow activities through execution logs.
# Project Structure

## Project Structure

```text
Hadith_Verifier/
└── Hadith_Verifier_SDAIA_Project.ipynb
    ├── 1. Install Required Packages
    ├── 2. Load API Keys (Groq & Tavily)
    ├── 3. Initialize LLM and Search Tool
    ├── 4. Logging Function
    ├── 5. Approved Sources Configuration
    ├── 6. Define HadithState
    ├── 7. Threat Detection Agent
    ├── 8. Input Validation
    ├── 9. Coordinator Agent
    ├── 10. Hadith Search Agent
    ├── 11. Verification & Reviewer Agent
    ├── 12. Build and Compile LangGraph Workflow
    ├── 13. Execute Hadith Verification
    └── 14. Test Cases
```

# Architecture Diagram

<img width="1462" height="1952" alt="archi_diagram" src="https://github.com/user-attachments/assets/75e4d5b4-f66f-4a22-8b16-08b29b940c65" />

# Workflow Diagram or Explanation

<img width="1920" height="1080" alt="Flowchar HadithVeryfier" src="https://github.com/user-attachments/assets/bf87a4fc-ddcb-4790-9d80-f015383425ac" />


**Workflow Steps:**

**User Input:** The user submits the Hadith text.

**Input Validation:** Checks that the input is not empty and does not exceed 2,000 characters.

**Threat Detection:** Analyzes the input for potential prompt injection, jailbreaks, and other security threats.

**Research Planning:** The Coordinator Agent creates a research plan.

**Information Retrieval:** The Hadith Search Agent searches the approved sources and collects relevant results.

**Evidence Verification:** The Verification & Reviewer Agent evaluates the retrieved evidence and provides findings.

**Conditional Routing:** LangGraph evaluates the review decision:

**APPROVE:** Proceeds to generate the final research report.

**RETRY:** Returns to the Search Agent for one additional search attempt.

**UNCERTAIN:** Proceeds to generate an uncertainty report.

**Report Generation:** The system generates the appropriate report based on the review decision.

**Execution Logging:** The system records the workflow activities.

# Agents and Their Roles

The project contains four main AI agents and a report-generation stage.
## Agents and Their Roles

| Agent | Role and Responsibilities |
|---|---|
| **Threat Detection Agent** | Analyzes user input to detect potential security threats, including prompt injection, jailbreak attempts, and malicious instructions. |
| **Coordinator Agent** | Creates a structured research plan that guides the Hadith investigation and identifies the required research steps. |
| **Hadith Search Agent** | Searches approved Islamic sources using Tavily Search API and collects relevant Hadith references and information. |
| **Verification & Reviewer Agent** | Evaluates retrieved evidence, checks references and scholarly authenticity judgments, identifies missing information, and determines the review decision (`APPROVE`, `RETRY`, or `UNCERTAIN`). |
| **Report Generation** | Generates the appropriate output based on the review decision: a Final Research Report when approved or an Uncertainty Report when evidence is insufficient or unresolved.  These are LangGraph nodes rather than separate LLM-powered agents. |

# Multi-Agent Collaboration

The agents collaborate through LangGraph.

Each agent performs a specialized task, and its output contributes to the next stage of the research process.

The Verification & Reviewer Agent provides the decision that controls the conditional routing, allowing the workflow to approve the research, retry the search, or report uncertainty.

# Technologies & AI Tools Used

## 6. Technologies & AI Tools Used

| Technology / Tool | Purpose |
|---|---|
| **Python** | Main programming language used to develop the project. |
| **Google Colab** | Cloud-based environment for developing and running the notebook. |
| **LangGraph** | Orchestrates the multi-agent workflow and manages conditional routing. |
| **LangChain** | Integrates language models and manages interactions with the LLM. |
| **Groq** | Provides fast LLM inference. |
| **openai/gpt-oss-120b** | Language model used for threat detection, research planning, evidence review, and report generation where applicable. |
| **Tavily Search API** | Searches approved web sources and retrieves relevant Hadith information. |
| **JSON** | Handles structured data and threat detection responses. |


# Approved Research Sources

The project currently searches the following configured domains:

Dorar.net

Shamela.ws

Hadith.islam-db.com

The search results are treated as evidence that must be reviewed. A result appearing on an approved domain does not automatically establish the authenticity of a narration.

# Installation and Setup Instructions

**Prerequisites:**
- Python 3.10 or later.

- Google account to access Google Colab.

- Groq API key (Store this key securely in Google Colab Secrets).

- Tavily API key (Store this key securely in Google Colab Secrets).


**Step 1: Open Google Colab**

Open Google Colab and upload or open:

Hadith_Verifier_SDAIA_Project.ipynb

**Step 2: Install Dependencies**

Run the following command in a notebook cell:

pip install -q langchain langgraph langchain-groq langchain-community tavily-python pandas

**Step 3: Configure API Keys**

The project requires two API keys:

GROQ_API_KEY

TAVILY_API_KEY

Store both keys securely in Google Colab Secrets.

The notebook retrieves the keys using:

from google.colab import userdata
import os

GROQ_API_KEY = userdata.get("GROQ_API_KEY")
TAVILY_API_KEY = userdata.get("TAVILY_API_KEY")

os.environ["GROQ_API_KEY"] = GROQ_API_KEY
os.environ["TAVILY_API_KEY"] = TAVILY_API_KEY

Do not hardcode API keys or upload them to GitHub.

**Step 4: Initialize the LLM and Search Tool**

The notebook initializes the Groq language model and Tavily search client using the configured API keys.

Make sure both services initialize successfully before running the workflow.


# How to Run the Project

Open the Google Colab notebook.

Run the dependency installation cell.

Add the API keys to Google Colab Secrets.

Execute the notebook cells in order.

Wait for the agents and LangGraph workflow to initialize.

Submit the Hadith text using the verify_hadith() function.

Example Input

hadith_text = "إنما الأعمال بالنيات"

result = verify_hadith(hadith_text)



# Future Improvements

The following enhancements could improve the system:

**1- Expanded Source Coverage:** Integrate additional Hadith databases and scholarly references.
**2- User Interface:** Develop a web application to make the system accessible beyond Google Colab.


Developed as a project for the Advanced Agentic AI Systems Engineering Course – SDAIA Academy.
https://github.com/SDAIAAcademy





