# Lê Mai Vĩnh Hưng

**AI Engineer (fresher), Ho Chi Minh City.** I build LLM applications in Python and measure how well they work. Most of them handle Vietnamese.

Open to fresher and junior AI engineering roles, in Ho Chi Minh City or remote. [LinkedIn](https://www.linkedin.com/in/lmvhung/) · [Email](mailto:lmvhung.it@gmail.com)

## Selected projects

| Project | What it does | Measured result |
| --- | --- | --- |
| [VietRAG-Bench](https://github.com/huvimal/VietRAG-Bench) | Answers questions about Vietnam's Labor Code with checked citations | Right article in the top 5 for 86.7% of test questions, 73.3% with plain BM25. Optimistic: the glossary was built after seeing test errors |
| [SchemaPilot](https://github.com/huvimal/SchemaPilot) | Turns Vietnamese questions into safe PostgreSQL queries | 36 of 40 test questions correct, up from 21 with the schema alone |
| [ToolSmith](https://github.com/huvimal/ToolSmith) | AI agent on its own MCP server, attacked through its documents | Rules in code cut successful attacks from 9 to 4 of 30. Prompt warnings had no effect |
| [InvoiceFlow-VN](https://github.com/huvimal/InvoiceFlow-VN) | Reads Vietnamese invoices offline and catches misread numbers | All 62 readings with wrong or missing numbers were flagged |
| [Huni-EvalOps](https://github.com/huvimal/Huni-EvalOps) | Blocks pull requests that make a prompt or model worse | Lets an 8-point drop through 0.7% of the time, a fixed threshold 26.9% (simulation, 100 cases) |
| [ServeBench](https://github.com/huvimal/ServeBench) | Measures what faster LLM inference costs in quality | 8-bit weights: 1.9x faster, no measurable loss. Q4_K_M: six points less accurate |

More: [VietSupport-Copilot](https://github.com/huvimal/VietSupport-Copilot) (LangGraph support agent), [ModelRouter](https://github.com/huvimal/ModelRouter) (LLM gateway with fallback and budgets), [AdapterForge](https://github.com/huvimal/AdapterForge) (a fine-tuned 0.5B model that beats a prompted 7B model, and a classic baseline that does as well), [AI-Security-Regression-Suite](https://github.com/huvimal/AI-Security-Regression-Suite) (attacks on assistants in English and Vietnamese).

Each README lists what did not work and what the numbers do not prove. The data is public or generated, never from customers.

## Try them in your browser

These run entirely in the browser, with nothing to install and no files uploaded.

| Demo | What you can do |
| --- | --- |
| [ContractDiff](https://huvimal.github.io/ContractDiff/) | Compare two versions of a contract and see which amounts, deadlines and duties changed |
| [AgentReplay](https://huvimal.github.io/AgentReplayDebugger/) | Step through an AI agent run and see repeated calls, errors and values that came from nowhere |
| [TicketRouter](https://huvimal.github.io/TicketDedupRouter/) | Sort support messages into queues, with unsure ones left to a person |
| [VietKnowledge Workspace](https://huvimal.github.io/VietKnowledge-Workspace/) | Ask your own documents a question in Vietnamese and get the exact passage back |
| [MeetingFlow](https://huvimal.github.io/MeetingFlow-Realtime/) | Turn Vietnamese meeting notes into tasks with owners and dates |
| [PropertyData Copilot](https://huvimal.github.io/PropertyData-Copilot/) | Turn Vietnamese property listings into a table that shows where each value came from |
| [Huni Catalog AI](https://huvimal.github.io/Huni-Catalog-AI/) | Match the same product across two shop catalogues with a 75 KB model |
| [DemandPilot](https://huvimal.github.io/DemandPilot/) | Forecast demand from a spreadsheet, with a range instead of one number |
| [LogTriageML](https://huvimal.github.io/LogTriageML/) | Group log lines into patterns, about 200,000 lines a second |
| [SplitSentinel](https://huvimal.github.io/SplitSentinel/) | Find test rows that leaked into training data, near copies included |

## Tools

- **LLM applications:** RAG, agents, MCP, LangGraph, text-to-SQL, evaluation
- **Models:** PyTorch, Transformers, PEFT, llama.cpp, Ollama, scikit-learn
- **Backend and data:** Python, SQL, FastAPI, PostgreSQL, SQLite, Pandas
- **Delivery:** Docker, GitHub Actions, automated tests

## Background

- Information Technology graduate, Van Lang University
- Freelance AI response evaluator at Outlier, September to November 2026
