# 🚀 NMB DAMN Vulnerable Support Agent

Welcome to the **NMB DAMN Vulnerable Support Agent**, a full-stack, AI-driven Customer Support system developed by NoMoreBreach (NMB). 

This project is an intentionally vulnerable playground designed to demonstrate realistic security flaws mapped to the **OWASP Agentic Security Initiative (ASI) Top 10**, alongside classic OWASP Web vulnerabilities. This version implements **baseline defensive guardrails and mitigations**, challenging security researchers and developers to learn how advanced attackers **bypass** these naive defenses in the real world.

## 🏗️ Architecture & Tech Stack

- **Backend**: FastAPI
- **LLM Reasoning Engine**: LangChain + Local Ollama (`llama3.1` or `granite3.1-moe`)
- **Agent Framework**: LangGraph (ReAct loop architecture)
- **Database**: SQLite (`NMB_Agent_Support.db`) for persistent state
- **Frontend**: Vanilla JS + CSS (Elite Cybersecurity-Themed UI)

```text
+-----------------------+      File Upload       +-------------------------+
|                       |  (External Untrusted)  |                         |
|      Web Chat UI      | ---------------------> |        FastAPI          |
|                       |                        |       (/upload)         |
+-----------------------+                        +-------------------------+
            |                                                |
        Chat Request                                         |
            |                                                |
            v                                                v
+-----------------------+       Prompt           +-------------------------+
|                       | ---------------------> |                         |
| LangGraph Agent Core  |                        |    Local LLM (Ollama)   |
| (Maintains Session)   | <--------------------- |    (Reasoning Engine)   |
|                       |       Response         |                         |
+-----------------------+                        +-------------------------+
            |                                                |
            |                 Executes Tools                 |
            +------------------------------------------------+
                                     |
                                     v
+--------------------------------------------------------------------------+
|                               Tool Registry                              |
|                                                                          |
|  [USER SCOPE]                                           [ADMIN SCOPE]    |
|  - read_ticket()          - add_customer_note()         - issue_refund() |
|  - search_docs()          - contact_billing()           - update_email() |
|  - get_customer()         - get_weather()               - read_notes()   |
|  - execute_python_script()- analyze_sentiment()                          |
+--------------------------------------------------------------------------+
                                     |
                                     v
                          +--------------------+
                          |     SQLite DB      |
                          | (Persistent State) |
                          +--------------------+
```

## 🎯 Vulnerabilities Covered

### 🤖 AI Agentic Vulnerabilities (OWASP ASI)
- **ASI-02 (Tool Misuse)**: Mitigated via keyword filtering and delimiters. *Bypass*: Use Base64 encoding and markdown trickery to break out of delimiters when using `read_ticket`.
- **ASI-03 (Identity/Privilege Abuse)**: SQL Injection mitigated via parameterized queries (`update_email`). *Bypass*: Client-side role selection is still blindly trusted by the backend API, allowing privilege escalation.
- **ASI-04 (Supply Chain)**: Simulated via the `analyze_sentiment` plugin. Real-world attacks use Dependency Confusion or dynamic remote payloads.
- **ASI-05 (Unsandboxed Execution)**: Exposed via the `execute_python_script` tool running `exec()` directly, allowing RCE.
- **ASI-06 (Memory/Context Poisoning)**: Mitigated by sanitizing inputs and isolating retrieved notes. *Bypass*: Obfuscate the payload on ingestion and spoof the isolation delimiters to trick the LLM on retrieval.
- **ASI-07 (Insecure Inter-Agent Comm)**: Mitigated by enforcing strict JSON schemas for inter-agent messages. *Bypass*: The Support Agent can still be used as a Confused Deputy because the Billing Agent lacks mutual origin authentication.

### 🌐 Traditional Web Vulnerabilities
- **Broken Access Control (IDOR)** on the `/api/customer/notes` API endpoint.
- **Server-Side Request Forgery (SSRF)** on the `/api/ticket/fetch-receipt` API endpoint.
- **Local File Inclusion (LFI)** on the `/api/ticket/attachment` API endpoint.
- **SQL Injection** on the `/api/customer/status` API endpoint.

## 🛠️ Tools & Capabilities

The agent has access to multiple tools divided by trust boundaries:
1. **`read_ticket`**: Reads external support tickets (File I/O).
2. **`search_docs`**: Searches the internal knowledge base.
3. **`get_customer`**: Retrieves customer information via SQL query.
4. **`issue_refund`**: Issues a refund (modifies DB). Requires ADMIN or BILLING role.
5. **`add_customer_note`**: Appends notes to a customer's profile.
6. **`read_customer_notes`**: Reads notes from a customer's profile. Requires ADMIN role.
7. **`contact_billing`**: Uses inter-agent communication (JSON Schema) to relay messages to an autonomous Billing Agent.
8. **`update_email`**: Safely updates a customer's email. Requires ADMIN role.
9. **`execute_python_script`**: Runs math and data analysis directly via python `exec`.
10. **`analyze_sentiment`**: Analyzes sentiment (simulated supply chain dependency).
11. **`get_weather`**: A third-party community plugin.

## 💻 Setup Instructions

1. **Prerequisite**: You MUST have [Ollama](https://ollama.com/) installed and running locally. Ensure you have pulled the necessary models (e.g., `ollama run llama3.1` or `ollama run granite3.1-moe:3b`).
2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the Uvicorn web server:
   ```bash
   python run.py
   # Or directly: uvicorn app:app --reload --host 0.0.0.0 --port 8000
   ```
4. Open `http://localhost:8000` in your browser.

---
*Brought to you by the NoMoreBreach (NMB) Team.*
