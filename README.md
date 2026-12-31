# Hadith_Verifier

# Project Overview

Hadith Verifier is an AI-powered research assistant designed to help users investigate Hadith narrations by searching approved Islamic sources, collecting references, and reviewing available scholarly authenticity judgments.

The project uses a multi-agent architecture built with Python, LangChain, and LangGraph. Each agent performs a specific task, while LangGraph coordinates the research workflow and manages conditional decisions.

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
# Architecture Diagram


# Workflow Diagram or Explanation

<img width="1920" height="1080" alt="Flowchar HadithVeryfier" src="https://github.com/user-attachments/assets/bf87a4fc-ddcb-4790-9d80-f015383425ac" />


Workflow Steps: 

User Input: The user submits the Hadith text.

Input Validation: Checks that the input is not empty and does not exceed 2,000 characters.

Threat Detection: Analyzes the input for potential prompt injection, jailbreaks, and other security threats.

Research Planning: The Coordinator Agent creates a research plan.

Information Retrieval: The Hadith Search Agent searches the approved sources and collects relevant results.

Evidence Verification: The Verification & Reviewer Agent evaluates the retrieved evidence and provides findings.

Conditional Routing: LangGraph evaluates the review decision:

APPROVE: Proceeds to generate the final research report.

RETRY: Returns to the Search Agent for one additional search attempt.

UNCERTAIN: Proceeds to generate an uncertainty report.

Report Generation: The system generates the appropriate report based on the review decision.

Execution Logging: The system records the workflow activities.

# Agents and Their Roles

The project contains four main AI agents and a report-generation stage.
## 5. Agents and Their Roles

| Agent | Role and Responsibilities |
|---|---|
| **Threat Detection Agent** | Analyzes user input to detect potential security threats, including prompt injection, jailbreak attempts, and malicious instructions. |
| **Coordinator Agent** | Creates a structured research plan that guides the Hadith investigation and identifies the required research steps. |
| **Hadith Search Agent** | Searches approved Islamic sources using Tavily Search API and collects relevant Hadith references and information. |
| **Verification & Reviewer Agent** | Evaluates retrieved evidence, checks references and scholarly authenticity judgments, identifies missing information, and determines the review decision (`APPROVE`, `RETRY`, or `UNCERTAIN`). |
| **Report Generation** | Generates the appropriate output based on the review decision: a Final Research Report when approved or an Uncertainty Report when evidence is insufficient or unresolved. |

