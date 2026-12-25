# AI Engineering

A collection of small Python projects covering the core building blocks of AI engineering: chatbots, embeddings, retrieval-augmented generation (RAG), agents, memory, and multi-agent systems.

I built these while following a full AI engineering course (see [Credits](#credits)). Each script is self-contained and focuses on one concept.

## What's inside

| File | Topic | What it does |
| --- | --- | --- |
| `chat_bot.py` | LLM chatbot | Streams replies, limits prompt length, and includes token cost tracking and helpers for trimming and summarizing history |
| `sentiment_analysis.py` | Transformers pipeline | Classifies text as positive, negative, or neutral with a zero-shot model |
| `embedding.py` | Semantic search | Embeds sentences and finds the closest matches to a query |
| `rag.py` | RAG | Splits a PDF into chunks, stores them in Chroma, and answers questions with cited sources |
| `agent.py` | Tool-using agent | Answers questions using web search and a mock weather tool |
| `pydantic_validation.py` | Data validation | Shows a minimal Pydantic model |
| `prompt_template.py` | Structured output | Extracts typed fields from free text using a Pydantic schema |
| `checkpointers.py` | Memory and middleware | Saves conversations to PostgreSQL, switches between sessions, and summarizes long chats |
| `graph.py` | LangGraph workflow | Drafts a paragraph, reviews it, and revises it in a loop |
| `multiagents.py` | Multi-agent system | Routes questions from a main agent to fruit and vegetable experts |

`symptoms.pdf` is the sample document used by `rag.py`.

## Tech stack

- **Language:** Python 3.13
- **LLM:** `openai/gpt-oss-20b`, hosted on Groq
- **Frameworks:** LangChain, LangGraph
- **Models and embeddings:** Hugging Face Transformers, Sentence Transformers
- **Vector store:** Chroma
- **Database:** PostgreSQL
- **Web search:** Tavily

## Getting started

### Prerequisites

- Python 3.13
- [Pipenv](https://pipenv.pypa.io/)
- A [Groq](https://console.groq.com/) API key
- A [Tavily](https://tavily.com/) API key, for `agent.py`
- A [Hugging Face](https://huggingface.co/) token with access to [Llama 3.1 8B](https://huggingface.co/meta-llama/Llama-3.1-8B), for the tokenizer in `chat_bot.py`
- A PostgreSQL database, for `checkpointers.py`

### Installation

```bash
git clone https://github.com/SenuriRT/AI-Engineering.git
cd AI-Engineering
pipenv install
pipenv install openai "psycopg[binary]"
```

### Environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
HF_TOKEN=your_hugging_face_token
DATABASE_URL=postgresql://user:password@localhost:5432/your_database
```

This file is ignored by Git. Never commit your API keys.

## Usage

Run any script with Pipenv:

```bash
pipenv run python rag.py
```

Type `q` to quit the interactive scripts. In `checkpointers.py`, type `ch` to switch between chat sessions.

The first run of some scripts takes longer because the Hugging Face models need to download. `rag.py` also creates a local `chroma/` folder for its vector database.

## Disclaimer

This project is for learning purposes only. The medical content in `symptoms.pdf` and the answers from `rag.py` are not medical advice.

## Credits

Built by following [AI Engineering Full Course | 8+ Hours | LLMs, RAG, LangChain, LangGraph, AI Agents](https://www.youtube.com/watch?v=WIW5hN-hApQ) by [neonlearn](https://www.youtube.com/@neonlearn). 
