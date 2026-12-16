# Lê Mai Vĩnh Hưng

**AI Engineer (fresher), Ho Chi Minh City.** I build LLM applications in Python and measure how well they work. Most of them handle Vietnamese.

Open to fresher and junior AI engineering roles, in Ho Chi Minh City or remote. [LinkedIn](https://www.linkedin.com/in/lmvhung/) · [Email](mailto:lmvhung.it@gmail.com)

## Selected projects

| Project | What it does | Measured result |
| --- | --- | --- |
| [VietRAG-Bench](https://github.com/huvimal/VietRAG-Bench) | Answers questions about Vietnam's Labor Code with checked citations | Right article in the top 5 for 86.7% of held-out questions, 73.3% with plain BM25 |
| [SchemaPilot](https://github.com/huvimal/SchemaPilot) | Turns Vietnamese questions into safe PostgreSQL queries | 36 of 40 test questions correct, up from 21 with the schema alone |
| [ToolSmith](https://github.com/huvimal/ToolSmith) | AI agent on its own MCP server, attacked through its documents | Rules in code cut successful attacks from 9 to 4 of 30. Prompt warnings had no effect |
| [InvoiceFlow-VN](https://github.com/huvimal/InvoiceFlow-VN) | Reads Vietnamese invoices offline and catches misread numbers | All 62 readings with wrong or missing numbers were flagged |
| [Huni-EvalOps](https://github.com/huvimal/Huni-EvalOps) | Blocks pull requests that make a prompt or model worse | Lets an 8-point drop through 0.7% of the time, a fixed threshold 26.9% (simulation, 100 cases) |
| [ServeBench](https://github.com/huvimal/ServeBench) | Measures what faster LLM inference costs in quality | 8-bit weights: 1.9x faster, no measurable loss. Q4_K_M: six points less accurate |

More: [VietSupport-Copilot](https://github.com/huvimal/VietSupport-Copilot) (LangGraph support agent), [ModelRouter](https://github.com/huvimal/ModelRouter) (LLM gateway with fallback and budgets), [AdapterForge](https://github.com/huvimal/AdapterForge) (a fine-tuned 0.5B model that matches a prompted 7B model, and the simple baseline that beats both), [AI-Security-Regression-Suite](https://github.com/huvimal/AI-Security-Regression-Suite) (attacks on assistants in English and Vietnamese).

Each README lists what did not work and what the numbers do not prove. The data is public or generated, never from customers.

## Tools

- **LLM applications:** RAG, agents, MCP, LangGraph, text-to-SQL, evaluation
- **Models:** PyTorch, Transformers, PEFT, llama.cpp, Ollama, scikit-learn
- **Backend and data:** Python, SQL, FastAPI, PostgreSQL, SQLite, Pandas
- **Delivery:** Docker, GitHub Actions, automated tests

## Background

- Information Technology graduate, Van Lang University
- Freelance AI response evaluator at Outlier, September to November 2026
