Multi-Agent AI Automation System

This project is a minimal, modular implementation of an AI-driven multi-agent automation architecture using Python and OpenAI models. The system consists of four agents—Planner, Researcher, Coder, and Tester—that collaborate to complete tasks end-to-end.

The agents communicate through a simple orchestration flow and utilize shared tools to perform planning, information retrieval, code generation, and automated code execution.

⸻

Features

Multi-Agent Workflow
	•	Planner Agent: Breaks high-level tasks into manageable steps.
	•	Research Agent: Gathers background information using provided tools.
	•	Coding Agent: Generates Python code based on task instructions.
	•	Testing Agent: Executes generated code and reports output or errors.

Modular Tooling
	•	Lightweight search simulation tool.
	•	Secure code execution environment for testing.

Extensible Architecture
	•	Each agent is defined independently.
	•	Tools can be extended (e.g., real search API, file I/O, database access).
	•	Easy to integrate with LangChain, FastAPI, vector databases, or agent frameworks.

⸻

Project Structure

multi_agent_project/
│── main.py
│── agents.py
│── tools.py
│── requirements.txt
│── README.md


⸻

Installation

1. Clone the repository

git clone <your-repo-url>
cd multi_agent_project

2. Install dependencies

pip install -r requirements.txt

3. Configure environment variables

Create a .env file in the project root:

OPENAI_API_KEY=your_key_here

Ensure the key is valid for your OpenAI account.

⸻

Usage

Run the system using:

python main.py

The program will:
	1.	Generate a task plan.
	2.	Perform simulated research.
	3.	Produce Python code to solve the task.
	4.	Execute and validate the code.

⸻

Example Workflow
	1.	The Planner Agent receives a task such as:
“Create Python code that calculates the factorial of a number.”
	2.	It returns structured steps describing how to approach the problem.
	3.	The Research Agent gathers algorithmic context using a predefined search tool.
	4.	The Coding Agent writes Python code implementing the factorial function.
	5.	The Testing Agent executes the generated code and returns the result or an error message.

⸻

Configuration and Customization

Replace the Search Tool

Edit tools.py to integrate:
	•	Real web search APIs
	•	Internal knowledge bases
	•	Local document retrieval

Extend the Agents

Each agent is a function in agents.py. You can:
	•	Add system prompts
	•	Enable multi-turn conversations
	•	Add memory or vector embedding storage
	•	Integrate LangChain or other agent frameworks

Add Additional Agents

You may create agents such as:
	•	Refactoring Agent
	•	Data Analysis Agent
	•	Validation Agent
	•	Deployment Agent

⸻

Requirements
	•	Python 3.9+
	•	OpenAI API key
	•	Dependencies listed in requirements.txt

⸻

Limitations
	•	The search tool is a stub and should be replaced for real-world use.
	•	Generated code execution is sandboxed but should not be used with untrusted input in production.
	•	This is a minimal example intended for learning, prototyping, and experimentation.

⸻

Future Extensions

Potential enhancements include:
	•	Web-based dashboard for agent communication
	•	Persistent memory using FAISS or Chroma
	•	Background task queue (RQ, Celery)
	•	Rich logging and monitoring
	•	CI/CD integration

⸻
