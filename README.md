# 🤖 My ADK Agent

> A hands-on exploration of Google's Agent Development Kit — building AI agents that think, plan, and act autonomously using LLMs.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat&logo=python)
![Google ADK](https://img.shields.io/badge/Google-ADK-4285F4?style=flat&logo=google)
![Gemini](https://img.shields.io/badge/Gemini-2.0-orange?style=flat&logo=google)
![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat)

---

## 📋 Table of Contents
- [About](#about)
- [What is ADK?](#what-is-adk)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## 📖 About

This project was built as part of the **"Engineer AI Agents with ADK"** Google Cloud skill badge course. It explores how to build, run, and deploy AI agents using Google's Agent Development Kit (ADK) — a framework that lets you create agents capable of multi-step reasoning, tool use, and autonomous task execution.

The goal was to understand how modern AI agents work under the hood — not just calling an LLM, but building systems that can plan, use tools, and complete complex tasks across multiple steps.

---

## 🧠 What is ADK?

**Agent Development Kit (ADK)** is Google's open-source framework for building AI agents powered by Gemini.

Unlike a regular chatbot that just responds to prompts, an **agent**:
- Breaks down complex tasks into steps
- Decides which tools to use and when
- Executes actions (search, calculate, call APIs)
- Reflects on results and adjusts its approach

Think of it as giving an LLM hands — it can actually *do* things, not just *say* things.

---

## ⚙️ Installation

### Prerequisites
- Python 3.11+
- Google Cloud account
- ADK installed

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/sharmamimanshi24/my_adk_agent.git
cd my_adk_agent
```

**2. Create a virtual environment**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Set up Google Cloud credentials**
```bash
gcloud auth application-default login
```

**5. Run the agent**
```bash
adk run agent.py
```

---

## 🚀 Usage

### Basic Example

```python
from google.adk.agents import Agent
from google.adk.tools import google_search

agent = Agent(
    name="my_agent",
    model="gemini-2.0-flash",
    tools=[google_search]
)

response = agent.run("What are the latest developments in AI?")
print(response)
```

### Running with ADK Web UI
```bash
adk web
```
Opens a local web interface to interact with your agent visually.

---

## 📁 Project Structure

```
my_adk_agent/
├── agent.py          # Main agent definition
├── tools/            # Custom tools for the agent
├── requirements.txt  # Python dependencies
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

Please read the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/) before contributing.

---

## 📄 License

This project is licensed under the Apache 2.0 License. See [LICENSE](LICENSE) for details.
---

## 🆘 Support

- **Issues:** [GitHub Issues](https://github.com/sharmamimanshi24/my_adk_agent/issues)
- **Email:** sharma.mimanshi24@gmail.com
- **ADK Docs:** [google.github.io/adk-docs](https://google.github.io/adk-docs)

---

## 👩‍💻 Authors & Acknowledgments

**Mimanshi Sharma**

[![GitHub](https://img.shields.io/badge/GitHub-sharmamimanshi24-181717?style=flat&logo=github)](https://github.com/sharmamimanshi24)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mimanshi--sharma-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/mimanshi-sharma/)

**Acknowledgments:**
- [Google Agent Development Kit](https://google.github.io/adk-docs) — for the framework and documentation
- [Google Cloud Skills Boost](https://cloudskillsboost.google) — Engineer AI Agents with ADK course

---

*Built on Google Cloud · Powered by Gemini 2.0 · 2026*
