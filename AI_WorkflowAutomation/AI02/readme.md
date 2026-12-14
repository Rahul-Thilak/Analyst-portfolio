# Conversational SQL Agent

## Overview

Business users often depend on technical teams to retrieve data from databases, creating delays for simple reporting requests.

This project enables stakeholders to query data using natural language, eliminating the need to write SQL queries manually.

The solution converts conversational prompts into SQL queries, executes them against a MySQL database, and returns relevant results in a user-friendly format.

---

## Problem Statement

Stakeholders needed quick access to data but lacked SQL knowledge.

Common challenges included:

- Dependency on technical teams for data requests
- Slow turnaround for simple questions
- Manual effort spent writing SQL queries
- Limited self-service analytics capabilities

---

## Solution

Built an AI-powered conversational SQL agent using **n8n** that allows users to interact with a database using plain English.

### Example Queries

- "Show total sales by month"
- "Which products generated the highest revenue?"
- "Top 10 customers by order value"
- "How many orders were placed last week?"

The AI translates the request into SQL, queries the database, and returns the results.

---

## Architecture

```text
User Query
    │
    ▼
OpenRouter LLM
    │
    ▼
Generate SQL
    │
    ▼
MySQL Database
    │
    ▼
Return Results
```
Workflow

<img width="755" height="390" alt="image" src="https://github.com/user-attachments/assets/f86890f4-046d-4a95-b7a4-f22bad7d4ba3" />

Chat Agent Window

<img width="950" height="580" alt="image" src="https://github.com/user-attachments/assets/ad1b0f2c-40d8-485e-b986-9b4d277064f0" />


---

## Tech Stack

- n8n
- Docker
- MySQL
- OpenRouter API
- Large Language Models (LLMs)

---

## Key Features

✅ Natural language to SQL conversion

✅ Self-service data access for stakeholders

✅ Local MySQL database integration

✅ Dockerized n8n deployment

✅ OpenRouter model integration

✅ Automated query generation and execution

---

## Business Impact

- Reduced dependency on analysts for routine data requests
- Faster access to business information
- Improved stakeholder self-service capabilities
- Simplified database interaction through natural language

---

## Skills Demonstrated

- AI Workflow Automation
- Prompt Engineering
- SQL
- Database Integration
- Docker
- n8n
- API Integration
- Generative AI Applications

---

## Key Takeaway

Developed a conversational AI agent that enables non-technical users to retrieve data from a MySQL database using natural language, making analytics more accessible and reducing reliance on manual SQL development.
