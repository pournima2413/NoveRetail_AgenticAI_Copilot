# Enterprise IT Support Agentic RAG Copilot

> A smart IT helpdesk assistant for employees. It answers IT questions using the company's own documents first, checks its own work, searches the internet only when it has to, and shows you every step it took.

**Built with:** LangGraph · FastAPI · Pinecone · Groq · Tavily · HuggingFace Embeddings · HTML/CSS/JavaScript · SQLite · Docker

---

## Table of Contents

1. [What Is This Project? (#1-what-is-this-project)
2. [Key Words Explained Simply](#2-key-words-explained-simply)
3. [The Business Problem](#3-the-business-problem)
4. [Possible Solutions and Why We Picked Agentic RAG](#4-possible-solutions-and-why-we-picked-agentic-rag)
5. [Why This Is a "Forward Deployed Engineer" (FDE) Project](#5-why-this-is-a-forward-deployed-engineer-fde-project)
6. [How the System Is Built (Architecture)](#6-how-the-system-is-built-architecture)
7. [How the Agent Thinks (The Workflow, Step by Step)](#7-how-the-agent-thinks-the-workflow-step-by-step)
8. [Technology Choices: What We Used, What Else Exists, and Why](#8-technology-choices-what-we-used-what-else-exists-and-why)
9. [Project Folder Structure](#9-project-folder-structure)
10. [Setup Guide](#10-setup-guide)
11. [Demo Questions and Why Each One Was Chosen](#11-demo-questions-and-why-each-one-was-chosen)
12. [Adding New Company Documents](#12-adding-new-company-documents)
13. [API Reference](#13-api-reference)
14. [Security Notes](#14-security-notes)
15. [Limitations and Ideas for Improvement](#15-limitations-and-ideas-for-improvement)
16. [FAQ](#16-faq)

---

## 1. What Is This Project?

Imagine a new employee at a company. They need to connect to the VPN, reset a password, or install some software. Today they would:

- search the company intranet and get 50 results, or
- open a support ticket and wait hours for an answer.

This project gives them a **chat window** instead. They type a question in normal English, and the assistant:

1. **Looks in the company's own IT documents first** (the most trusted source).
2. **Checks whether what it found actually answers the question.**
3. If not, **searches the public internet** (for example, for a current Microsoft outage).
4. If that still isn't good enough, **rewrites the question in a better way and tries again.**
5. **Writes an answer based only on the evidence it found**, not on guesses.
6. **Shows every step it took** so IT staff can see *why* it answered the way it did.

It also lets IT admins **upload new documents** (PDF, Word, text, Markdown) so the assistant learns new policies right away, without anyone editing code.

---

## 2. Key Words Explained Simply

If you are new to AI, read this section first. Everything else builds on it.

| Term | Simple meaning | Everyday comparison |
|---|---|---|
| **LLM (Large Language Model)** | An AI that reads and writes text, like ChatGPT. | A very well-read assistant who has never seen *your* company's files. |
| **Hallucination** | When an LLM makes up an answer that sounds right but is wrong. | A person confidently giving directions to a place they've never been. |
| **RAG (Retrieval-Augmented Generation)** | First *find* relevant documents, then let the LLM *answer using them*. | An open-book exam instead of a closed-book exam. |
| **Agentic RAG** | RAG where the AI also *makes decisions*: "Is this evidence good? Should I search elsewhere? Should I try again?" | A researcher who checks their sources and keeps looking if the first book didn't help. |
| **Embedding** | Turning text into a list of numbers that captures its *meaning*. | A GPS coordinate for meaning. Similar sentences end up close together. |
| **Vector database** | A database that stores embeddings and finds the *closest meaning* quickly. | A library where books are shelved by topic and meaning, not alphabetically. |
| **Chunking** | Cutting long documents into small pieces before storing them. | Cutting a textbook into index cards so you can grab just the card you need. |
| **Knowledge Base (KB)** | The company's collection of trusted documents. | The company's official IT handbook shelf. |
| **Grading** | The AI judging whether the retrieved text really answers the question. | A teacher marking a source as "useful" or "not useful". |
| **Query rewriting** | Rephrasing a vague question so the search works better. | Changing "my thing is broken" into "Microsoft Teams crashes after update". |
| **Trace** | A list of every step the agent took. | A receipt showing every decision made. |
| **API** | A way for programs to talk to each other over the network. | A restaurant's order window: you hand in a request and get a response. |

---

## 3. The Business Problem

### The customer

**NovaRetail**, a made-up retail company with **3,000 employees**.

### What's going wrong

The IT team has written lots of helpful documents:

- VPN connection guides
- Password rules
- MFA (multi-factor authentication) policy
- Software installation rules
- Laptop troubleshooting guides
- Service-desk runbooks (step-by-step procedures for support staff)

**But employees still open the same tickets again and again.** Why?

| Reason | What it looks like in real life |
|---|---|
| People don't know where the right document is. | "Is the VPN guide on SharePoint, Confluence, or in an email from 2023?" |
| Keyword search returns too many results. | Searching "VPN" returns 87 pages, most of them irrelevant. |
| A normal chatbot might make things up. | A generic AI might invent a VPN server address that doesn't exist. |
| Internal documents may be incomplete or old. | The handbook was written before the new Teams version came out. |
| Some answers need *current* public information. | "Is Microsoft Teams down right now?" can't be in a handbook. |

### The cost

Each repeated ticket costs IT staff time and leaves employees waiting. With 3,000 employees, even a few repeated questions per person per year adds up to thousands of hours.

### Two example questions that show the challenge

**Question 1:** *"How do I connect to the company VPN from home?"*
The answer **is** in the company handbook. The system should answer from there and **should not** go to the internet. Why? Internal docs are trusted, specific to the company, and don't leak the question outside.

**Question 2:** *"What is the latest Microsoft Teams outage guidance?"*
The handbook **can't** know about today's outage. The system should notice that its internal evidence is weak, search the web, check the web results, and answer **with a clear warning that the information came from outside the company**.

A good system must handle **both** cases correctly, and must *know which case it's in*. That's the heart of this project.

### Business goals

Build a secure IT Support Copilot that:

1. ✅ Searches trusted private knowledge **first**.
2. ✅ Checks whether the evidence is **good enough**.
3. ✅ Uses web search **only when** private knowledge isn't enough.
4. ✅ **Rewrites** weak questions and tries again.
5. ✅ Gives **grounded** answers (based on evidence, not guesses).
6. ✅ **Shows its decision path** for trust and debugging.
7. ✅ Lets authorized staff **add new documents** without coding.

---

## 4. Possible Solutions and Why We Picked Agentic RAG

Before building, a good engineer asks: *"What are all the ways I could solve this, and which is best here?"* Here are the main options.

### Option A: Better keyword search

Improve the intranet search engine.

- 👍 Cheap, simple, well understood.
- 👎 Still returns a *list of links*, not an *answer*. Fails when the employee uses different words than the document ("can't get online from home" vs "VPN").

### Option B: A plain chatbot (just an LLM, no documents)

Put ChatGPT-style AI in front of employees.

- 👍 Easy to set up, great at conversation.
- 👎 **Doesn't know NovaRetail's policies.** Will guess, and guessing about security policy is dangerous (e.g., it might say "sure, share your MFA code with IT").

### Option C: Fine-tune an LLM on company documents

Re-train the AI model so it "memorizes" the handbook.

- 👍 The model "knows" company style and terms.
- 👎 Expensive and slow. **Every time a policy changes, you must re-train.** Still can hallucinate. Hard to show *which document* an answer came from.

### Option D: Basic RAG (Retrieve → Generate)

Find matching document chunks, then have the LLM answer from them.

- 👍 Uses real company documents. Easy to update (just add documents). Can cite sources.
- 👎 **Blindly trusts whatever it retrieves.** If the search returns the wrong chunks (e.g., for the Teams outage question), the LLM will still try to answer from irrelevant text. No fallback, no retry.

### Option E: Agentic RAG ✅ (our choice)

RAG plus decision-making: route, retrieve, **grade**, **fall back to the web**, **rewrite and retry**, then answer.

- 👍 Everything basic RAG offers, **plus** it checks its own evidence, knows when to look elsewhere, and recovers from bad searches.
- 👍 Every decision is logged, so it's explainable.
- 👎 More moving parts, more LLM calls (a bit slower and more costly per question), more to test.

### Side-by-side comparison

| Need | Keyword search | Plain chatbot | Fine-tuning | Basic RAG | **Agentic RAG** |
|---|:---:|:---:|:---:|:---:|:---:|
| Gives a direct answer | ❌ | ✅ | ✅ | ✅ | ✅ |
| Uses company-specific info | ✅ | ❌ | ⚠️ | ✅ | ✅ |
| Low hallucination risk | ✅ | ❌ | ⚠️ | ⚠️ | ✅ |
| Easy to update with new docs | ✅ | ❌ | ❌ | ✅ | ✅ |
| Can use current web info | ❌ | ❌ | ❌ | ❌ | ✅ |
| Checks its own evidence | ❌ | ❌ | ❌ | ❌ | ✅ |
| Recovers from a bad search | ❌ | ❌ | ❌ | ❌ | ✅ |
| Shows why it answered | ⚠️ | ❌ | ❌ | ⚠️ | ✅ |

### Why Agentic RAG is the best fit *here*

The NovaRetail problem has **two kinds of questions** (internal-policy and current-external) and **a high cost for wrong answers** (security policy). Only Agentic RAG handles both kinds *and* checks itself. The extra cost of a few more LLM calls is small compared to the cost of a wrong security answer or a support ticket.

> 💡 **Honest note:** Agentic RAG isn't always best. If every question were answerable from a small, stable handbook, basic RAG would be simpler and cheaper. Pick the simplest thing that solves the real problem.

---

## 5. Why This Is a "Forward Deployed Engineer" (FDE) Project

A **Forward Deployed Engineer** works directly with a customer to turn a technology into something the customer can actually use. The job isn't "make a cool AI notebook". The job is "solve the customer's problem, end to end, in production".

This project goes through every layer an FDE is responsible for:

```
Customer Problem            → "Employees file too many repeated IT tickets"
      ↓
Discovery & Requirements    → Private-first, web fallback, show trace, admin uploads
      ↓
Solution Architecture       → UI → API → Agent → (Pinecone | Tavily) → LLM
      ↓
Data / Knowledge Integration→ Load, chunk, embed, and index company documents
      ↓
Agentic RAG Development     → LangGraph workflow with routing, grading, retry
      ↓
API Development             → FastAPI endpoints for chat, health, ingestion
      ↓
User Interface              → Simple web chat for employees
      ↓
Security + Audit + Testing  → Admin key, SQLite audit log, unit tests
      ↓
Deployment                  → Docker container
      ↓
Observe + Improve           → Use traces and audit logs to find weak spots
```

**Why does this matter?** A notebook proves an idea works. A product means employees can actually use it, admins can maintain it, security teams can approve it, and engineers can debug it. This repository shows both.

---

## 6. How the System Is Built (Architecture)

```
                   ┌─────────────────────┐
                   │   Employee / User   │
                   └──────────┬──────────┘
                              │  types a question
                              ▼
                   ┌─────────────────────┐
                   │ HTML/CSS/JavaScript │   The chat screen in the browser
                   │      Web UI         │
                   └──────────┬──────────┘
                              │ POST /api/chat
                              ▼
                   ┌─────────────────────┐
                   │       FastAPI       │   The backend server (receives requests)
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │     LangGraph       │   The "brain" that decides what to do next
                   │ Agentic RAG Control │
                   └──────────┬──────────┘
                              │
               ┌──────────────┴──────────────┐
               │ (first)                     │ (only if needed)
               ▼                             ▼
       ┌───────────────┐              ┌──────────────┐
       │ Private KB    │              │ Tavily Web   │
       │ Pinecone      │              │ Search       │
       └───────┬───────┘              └──────┬───────┘
               │                             │
               └──────────────┬──────────────┘
                              ▼
                     ┌────────────────┐
                     │ Groq LLM       │   Writes the final, evidence-based answer
                     │ Grounded Answer│
                     └────────────────┘
```

### What each box does, in plain words

| Box | Job | Analogy |
|---|---|---|
| **Web UI** | Where the employee types and reads answers. | The front desk. |
| **FastAPI** | Receives the question, passes it to the agent, sends back the answer. | The receptionist who routes calls. |
| **LangGraph** | Decides the steps: where to look, whether evidence is good, whether to retry. | The manager making decisions. |
| **Pinecone** | Stores company documents by meaning and finds the most relevant pieces. | The company's filing cabinet. |
| **Tavily** | Searches the public internet when company docs aren't enough. | Calling an outside expert. |
| **Groq LLM** | Reads the evidence and writes a clear answer. Also used for routing, grading and rewriting. | The writer who drafts the reply. |
| **SQLite** (not shown) | Saves a log of each question and the steps taken. | The logbook. |

---

## 7. How the Agent Thinks (The Workflow, Step by Step)

```
Question
   ↓
[1] Route Question
   ├── Greeting / simple chat ─────────────→ Direct Answer
   │
   └── IT support question
                ↓
[2] Retrieve from Private Pinecone KB
                ↓
[3] Grade Private Evidence
       ┌────────┴────────┐
       │                 │
     GOOD               WEAK
       │                 │
       ▼                 ▼
Generate from KB    [4] Tavily Web Search
                         ↓
                  [5] Grade Web Evidence
                    ┌────┴─────┐
                    │          │
                  GOOD        WEAK
                    │          │
                    ▼          ▼
              Generate Web  [6] Rewrite Query
                               ↓
                         Retry Private KB
                               ↓
                        Max retry reached?
                               ↓
                    Insufficient Evidence
```

### Each step explained

**[1] Route the question**
The LLM looks at the message and decides: *Is this small talk ("Hello!") or a real IT question?*
- **Why?** Searching databases and the web costs time and money. "Hello" doesn't need any of that.
- **Alternative:** Always search for everything. Simpler, but wasteful and slower.

**[2] Retrieve from the private knowledge base**
The question is turned into an embedding and Pinecone returns the most similar document chunks (e.g., the top 4).
- **Why private first?** Company docs are the most trusted, most specific, and keep questions inside the company.

**[3] Grade the private evidence**
The LLM reads the chunks and answers one question: *"Do these actually help answer the employee's question?"* It returns **GOOD** or **WEAK**.
- **Why?** Vector search *always* returns something, even if it's unrelated. Without grading, the system would happily answer the Teams outage question using the VPN guide.
- **This is the single most important difference from basic RAG.**

**[4] Web search (only if private evidence is WEAK)**
Tavily searches the internet for current information.
- **Why not always search the web?** Web info is less trusted, may not match company policy, and sends the question outside the company.

**[5] Grade the web evidence**
Same check as step 3, but for web results.
- **Why?** The internet is full of off-topic or low-quality pages too.

**[6] Rewrite the query and retry**
If both sources were weak, the LLM rewrites the question to be clearer, then tries again from step 2.
- Example: *"My work communication app is acting strange after the new update"* → *"Microsoft Teams problems after latest update troubleshooting"*
- **Why?** Often the problem isn't missing information. It's a vague question.

**Retry guard / "Max retry reached?"**
The system counts its retries. After a set limit, it stops and honestly says **"I couldn't find enough evidence"**.
- **Why?** Without a limit, the agent could loop forever, burning money and never answering. Saying "I don't know" is far better than making something up.

### Why this counts as "agentic"

**Basic RAG** always does the same thing:

```
Question → Retrieve → Generate
```

**This project** looks at the situation and chooses what to do next:

```
Question → Route → Retrieve → Evaluate evidence → Choose KB or Web
         → Rewrite if needed → Retry → Generate grounded answer
```

The system's next step depends on **what it has learned so far** (its *state*). That ability to decide is what makes it an agent.

---

## 8. Technology Choices: What We Used, What Else Exists, and Why

### Summary table

| Layer | We used | Purpose |
|---|---|---|
| Agent workflow | **LangGraph** | Step-by-step decisions with memory (state) |
| LLM | **Groq** (`openai/gpt-oss-20b`) | Routing, grading, rewriting, answering |
| Embeddings | **HuggingFace `all-MiniLM-L6-v2`** | Turns text into 384 numbers, runs locally |
| Vector DB | **Pinecone** | Stores and searches company documents |
| Web search | **Tavily** | Fallback when company docs aren't enough |
| API | **FastAPI** | Backend server and REST endpoints |
| Frontend | **HTML / CSS / JavaScript** | Employee chat page |
| Audit | **SQLite** | Logs every question and decision path |
| Packaging | **Docker** | Same setup on every machine |

Below, each choice is explained with alternatives. "Best" here means **best for this project's goals**: clear to learn from, quick to demo, and realistic for a company pilot.

---

### 8.1 Agent workflow: LangGraph

**What it is:** A library for building AI workflows as a **graph**: boxes (steps) connected by arrows (decisions). It keeps a shared "state" (the question, retrieved docs, grades, retry count, trace) that every step can read and update.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **Plain Python if/else** | No extra library, full control. | Gets messy fast with loops, retries and state. Hard to visualize. |
| **LangChain chains (LCEL)** | Simple straight-line pipelines. | Not built for loops and branching ("go back and retry"). |
| **LlamaIndex workflows** | Very strong at document indexing and retrieval. | Also a fine choice; LangGraph is more common for explicit agent control flow and matches the reference notebook. |
| **CrewAI / AutoGen** | Multiple AI "agents" chatting and cooperating. | Overkill. We need one predictable workflow, not a team of agents. Less predictable. |
| **Fully autonomous agent (LLM picks tools freely)** | Flexible. | Unpredictable. Might skip grading or search the web first. Bad for security policy questions. |

**Why LangGraph is best here:** Our workflow is a **flowchart with loops** (retry). LangGraph models exactly that, makes every step explicit and testable, and keeps the AI on a **controlled path** rather than letting it do whatever it wants.

---

### 8.2 LLM provider: Groq

**What it is:** A cloud service that runs open-weight LLMs on custom hardware built for **very fast responses**. We use the `openai/gpt-oss-20b` model.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **OpenAI (GPT models)** | High quality, very popular. | Slower and often pricier per call. Kept as an optional fallback in config. |
| **Anthropic Claude / Google Gemini** | High quality, long documents. | Great options; would work fine. Groq was picked for speed and cost in a demo. |
| **Local models (Ollama, vLLM)** | Data never leaves your servers, no per-call fee. | Needs GPU hardware and more setup. Slower on ordinary laptops. |
| **Azure OpenAI / AWS Bedrock** | Enterprise contracts, compliance, data residency. | Common in real companies; more setup for a classroom demo. |

**Why Groq is best here:** Agentic RAG makes **several LLM calls per question** (route, grade, maybe grade again, maybe rewrite, then answer). Speed matters a lot when you multiply it by 4–6 calls. Groq keeps the whole flow feeling quick.

> 💡 In a real deployment, many companies would swap to Azure OpenAI, AWS Bedrock, or a local model for compliance reasons. Because LangGraph separates the *workflow* from the *model*, that swap is small.

---

### 8.3 Embeddings: HuggingFace `all-MiniLM-L6-v2`

**What it is:** A small, free model that turns any text into a list of **384 numbers** that represent its meaning. It runs **on your own machine**.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **OpenAI `text-embedding-3-small`** (1536 numbers) | Higher quality on many tasks. | Costs money per call, and document text is sent to a third party. |
| **Cohere / Voyage embeddings** | Strong retrieval quality. | Paid API, another account to manage. |
| **Larger open models (e.g., BGE, E5)** | Better quality, still free. | Bigger and slower on a laptop. |

**Why MiniLM is best here:** Free, fast, runs locally (company text doesn't leave the machine just to be embedded), and good enough for short IT documents.

> ⚠️ **Important consistency check:** The `.env` example also lists `EMBEDDING_MODEL=text-embedding-3-small` and an `OPENAI_API_KEY`. Make sure your code uses **one** embedding model, and that your **Pinecone index dimension matches it**: `384` for MiniLM, `1536` for `text-embedding-3-small`. If they don't match, ingestion or search will fail. If you change the embedding model, you must **re-ingest all documents**.

---

### 8.4 Vector database: Pinecone

**What it is:** A managed cloud service that stores embeddings and finds the closest matches in milliseconds.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **FAISS** | Free, very fast, runs in memory. | A library, not a server. No built-in persistence, multi-user access, or management. |
| **Chroma** | Easy local setup, great for prototypes. | Fine for demos; less suited to a managed production service. |
| **Qdrant / Weaviate / Milvus** | Powerful, open-source, can self-host. | You must run and maintain the server yourself. |
| **pgvector (PostgreSQL)** | Reuse an existing Postgres database. | Great if the company already runs Postgres; more tuning needed at scale. |

**Why Pinecone is best here:** It's **fully managed** (no servers to run), supports **namespaces** (we keep company IT docs in `company-it-kb`, separate from other data), and behaves like something a real enterprise could adopt. Data added through the upload page is searchable right away.

---

### 8.5 Web search: Tavily

**What it is:** A search API designed **for AI agents**. Instead of returning just links, it returns clean, relevant text that an LLM can read directly.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **SerpAPI / Google Custom Search** | Real Google results. | Returns links and snippets; you still need to fetch and clean pages. |
| **Brave Search API** | Independent index, privacy focus. | Also returns links; more work to turn into LLM-ready text. |
| **Exa** | Meaning-based web search for AI. | Good alternative; Tavily has more direct LangChain/LangGraph integration. |
| **Scraping websites yourself** | Full control. | Fragile, slow, legal and terms-of-service issues. |

**Why Tavily is best here:** It gives LLM-ready content in one call and plugs straight into the LangChain ecosystem, which keeps the web-fallback step short and simple.

---

### 8.6 Backend API: FastAPI

**What it is:** A modern Python web framework for building APIs.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **Flask** | Very simple, widely known. | No automatic API docs or built-in data validation. |
| **Django** | Full website framework with admin, ORM, auth. | Too heavy for a small API. |
| **Node.js (Express)** | JavaScript everywhere. | Our AI code is Python; mixing languages adds complexity. |

**Why FastAPI is best here:** It's Python (same language as LangGraph), it's fast, it **automatically creates interactive API docs** at `/docs`, and it validates request data for you. Great for demos and real services.

---

### 8.7 Frontend: plain HTML, CSS, JavaScript

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **React / Vue / Angular** | Large, complex apps. | Needs a build step and more tooling. Overkill for one chat page. |
| **Streamlit / Gradio** | Very fast Python-only demos. | Looks like a demo tool, harder to customize into a real product UI. |

**Why plain HTML/CSS/JS is best here:** Anyone can read it, no build tools needed, and it's served directly by FastAPI. It shows a real product feel while staying easy to learn from.

---

### 8.8 Audit log: SQLite

**What it is:** A tiny database stored in a single file. No server needed.

| Alternative | Good at | Why not chosen here |
|---|---|---|
| **PostgreSQL / MySQL** | Production, many users at once. | Needs a running database server. |
| **LangSmith / Langfuse** | Rich tracing and dashboards for LLM apps. | Extra service and account; great next step for production. |
| **Plain log files** | Simplest. | Hard to search and analyze. |

**Why SQLite is best here:** Zero setup, yet still a real queryable database. Perfect for showing *"we log every decision"* in a demo. Swap to Postgres or Langfuse later for production.

---

### 8.9 Packaging: Docker

**What it is:** Packs the app and everything it needs into a container that runs the same way everywhere.

**Alternatives:** install directly on a server (works, but "it works on my machine" problems), or serverless platforms (good for scaling but awkward with local embedding models).

**Why Docker is best here:** One command to run the same setup on a laptop, a server, or a cloud platform.

---

## 9. Project Folder Structure

```
FDE_Agentic_RAG_IT_Copilot/
│
├── app/
│   ├── api/
│   │   └── routes.py              # The URLs: /api/chat, /api/health, /api/ingest
│   │
│   ├── core/
│   │   ├── config.py              # Reads settings from the .env file
│   │   └── logging.py             # How log messages are printed
│   │
│   ├── rag/
│   │   ├── state.py               # The "memory" the agent carries between steps
│   │   ├── vectorstore.py         # Connects to Pinecone and the embedding model
│   │   └── workflow.py            # The full LangGraph agent (route, grade, retry...)
│   │
│   ├── services/
│   │   ├── audit.py               # Saves each question + decision path to SQLite
│   │   └── ingestion.py           # Reads PDF/TXT/MD/DOCX and cuts into chunks
│   │
│   └── main.py                    # Starts the FastAPI application
│
├── data/
│   └── sample_kb/                 # Example company documents to start with
│       ├── company_it_handbook.md
│       └── service_desk_runbook.md
│
├── static/
│   ├── css/style.css              # How the chat page looks
│   └── js/app.js                  # How the chat page behaves
│
├── templates/
│   └── index.html                 # The chat page itself
│
├── tests/
│   └── test_ingestion.py          # Automated checks for document loading
│
├── uploads/                       # Where uploaded documents are saved
├── .env.example                   # Template for your secret settings
├── Dockerfile                     # Instructions to build the Docker container
├── ingest_sample_kb.py            # Script to load sample docs into Pinecone
├── requirements.txt               # Python libraries to install
├── run.py                         # Starts the app
└── README.md                      # This file
```

**Where to look first if you're learning:** `app/rag/workflow.py`. That's where the agent's decisions live.

---

## 10. Setup Guide

### What you need before starting

- **Python 3.10+**
- Free/trial accounts and API keys for:
  - **Groq** (LLM)
  - **Pinecone** (vector database)
  - **Tavily** (web search)
  - **OpenAI** (only if your code uses OpenAI embeddings or the OpenAI fallback LLM)

### Step 1: Create a virtual environment

A virtual environment keeps this project's libraries separate from other projects.

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### Step 2: Install the libraries

```bash
pip install -r requirements.txt
```

### Step 3: Create your `.env` file

Create a file called `.env` in the main project folder (you can copy `.env.example`):

```env
# LLM API Keys
GROQ_API_KEY=your_groq_api_key_here
OPENAI_API_KEY=your_openai_api_key_here

# External Search
TAVILY_API_KEY=your_tavily_api_key_here

# Vector Database (Pinecone)
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

# LLM Models
GROQ_MODEL=openai/gpt-oss-20b
OPENAI_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small

# Security
ADMIN_API_KEY=change-me-in-production

# Application Settings
APP_ENV=development
```

#### What each setting means

| Variable | What it's for | Example | Required? |
|---|---|---|---|
| `GROQ_API_KEY` | Lets the app use Groq for routing, grading and answering | `gsk_...` | ✅ Yes |
| `OPENAI_API_KEY` | OpenAI embeddings and/or fallback LLM | `sk-...` | ✅ Yes (per original config; see note in §8.3) |
| `TAVILY_API_KEY` | Lets the app search the web | `tvly-...` | ✅ Yes |
| `PINECONE_API_KEY` | Lets the app use the vector database | `pckey-...` | ✅ Yes |
| `PINECONE_INDEX_NAME` | Name of the Pinecone index | `fde-it-support-rag` | Optional (has default) |
| `PINECONE_NAMESPACE` | A "folder" inside the index to keep IT docs separate | `company-it-kb` | Optional (has default) |
| `GROQ_MODEL` | Which Groq model to use | `openai/gpt-oss-20b` | Optional (has default) |
| `OPENAI_MODEL` | Which OpenAI model to use as fallback | `gpt-4o-mini` | Optional (has default) |
| `EMBEDDING_MODEL` | Which embedding model to use | `text-embedding-3-small` | Optional (has default) |
| `ADMIN_API_KEY` | Password-like key required to upload documents | a long random string | Optional (default `change-me`, **change it!**) |
| `APP_ENV` | `development` or `production` | `development` | Optional (has default) |

### Step 4: Load the sample company documents

```bash
python ingest_sample_kb.py
```

What happens behind the scenes:

```
Company Documents        (the .md files in data/sample_kb/)
   ↓
Load Documents           (read the text)
   ↓
Chunk Text               (cut into small overlapping pieces)
   ↓
Create Embeddings        (turn each piece into numbers that capture meaning)
   ↓
Store in Pinecone        (save so they can be searched by meaning)
```

**Why chunk?** An LLM can only read so much at once, and a small focused piece ("VPN setup steps") matches a question far better than an entire 40-page handbook.

### Step 5: Start the app

```bash
python run.py
```

Then open:

- **Chat page:** http://127.0.0.1:8000
- **Interactive API docs:** http://127.0.0.1:8000/docs

### Optional: Run with Docker

```bash
docker build -t it-copilot .
docker run --env-file .env -p 8000:8000 it-copilot
```

### Optional: Run the tests

```bash
pytest
```

---

## 11. Demo Questions and Why Each One Was Chosen

Each demo question was picked on purpose to **test one specific path** through the agent. Together they prove that every branch of the workflow works. Think of them as test cases you can show to a customer.

| Demo | Question | Path it tests |
|---|---|---|
| A | VPN from home | Private KB → GOOD |
| B | Sharing MFA code | Private KB → GOOD (policy/safety) |
| C | Teams outage | Private KB → WEAK → Web → GOOD |
| D | Vague "app acting strange" | Weak → Rewrite → Retry |
| E | "Hello!" | Direct answer, no search |

---

### Demo A: Private knowledge base success

**Ask:** `How do I connect to the company VPN from home?`

**Expected trace:**
```
Router → KB
Private KB Retrieval
KB Grade → GOOD
Generate from Private KB
```

**Why this question?** It's the **most common kind of IT ticket**: a how-to whose answer already exists in company docs. It proves the "happy path" works.

**What it teaches:** Trusted internal knowledge comes first. No web call is needed, which is faster, cheaper, and keeps the question private.

---

### Demo B: Company policy question

**Ask:** `Can IT support ask me to share my MFA code?`

The internal handbook says employees must **never** share passwords or MFA codes with support staff.

**Expected trace:**
```
Router → KB
Private KB Retrieval
KB Grade → GOOD
Private KB Answer
```

**Why this question?** It's a **security** question where a wrong answer is dangerous. A generic chatbot might give a vague or wrong answer. This also mirrors a real attack: scammers pretend to be IT support to steal MFA codes.

**What it teaches:** RAG lets the AI answer with **company-specific rules it was never trained on**, and get the safety-critical answer right.

---

### Demo C: Current / external information

**Ask:** `What is the latest Microsoft Teams outage guidance?`

**Expected trace (when internal docs don't cover it):**
```
Router → KB
Private KB Retrieval
KB Grade → WEAK
Tavily Search
Web Grade → GOOD
Web Answer
```

**Why this question?** Outages are **time-sensitive**. No handbook can know about today's outage. This forces the agent to **notice its own evidence is weak** and switch sources.

**What it teaches:** Agentic RAG can **choose a different information source** instead of blindly answering from unrelated documents. The answer comes with an **external-source warning** so the employee knows it's not official company guidance.

---

### Demo D: Query rewrite

**Ask:** `My work communication app is acting strange after the new update. What should I do?`

**Why this question?** It's deliberately **vague**: it doesn't say "Teams", and "acting strange" could mean anything. This is how real employees actually write. Both the KB search and the first web search may return weak results.

**What happens:** The agent rewrites the question into something clearer and searches again. A retry limit stops it from looping forever.

**What it teaches:** A failed search doesn't mean failure. The agent can **improve its own question** and try again, while a **retry guard** prevents endless loops.

---

### Demo E: Direct conversation

**Ask:** `Hello!`

**Expected trace:**
```
Router → DIRECT
Direct Answer
```

**Why this question?** Not everything is an IT question. Real users say hello, thanks, or ask "what can you do?"

**What it teaches:** Not every message should trigger expensive database and web searches. Good routing **saves money and time**.

---

### Bonus: question ideas to try yourself

| Question | What you'd expect |
|---|---|
| "What's the password length requirement?" | KB → GOOD |
| "Can I install Spotify on my work laptop?" | KB → GOOD (software policy) |
| "What's the weather in Paris?" | Should route away or answer that it's off-topic |
| "How do I fix error 0x80070005 in Windows Update?" | Likely KB → WEAK → Web |
| "asdfgh" | Should end gracefully with "insufficient evidence" or ask for clarification |

---

## 12. Adding New Company Documents

The sidebar has an **"Add Company Document"** section.

1. Enter the `ADMIN_API_KEY` from your `.env` file.
2. Upload a file of type: `.pdf`, `.txt`, `.md`, or `.docx`.

What the backend does:

```
Upload
  ↓
Validate Type            (reject anything that isn't PDF/TXT/MD/DOCX)
  ↓
Load Text                (extract the words from the file)
  ↓
Recursive Chunking       (split by paragraph, then sentence, then words, as needed)
  ↓
Embeddings               (turn each chunk into numbers)
  ↓
Pinecone Indexing        (save in the company namespace)
  ↓
Immediately Available for Retrieval
```

**Why this matters for the customer:** IT policies change all the time. The IT team **should not need a developer** to edit Python every time a new policy is published. Upload, done.

**Why "recursive" chunking?** It tries to split at natural boundaries (paragraphs first, then sentences) so each chunk stays meaningful, instead of cutting words in half at a fixed character count.

---

## 13. API Reference

### `GET /api/health`

Checks that the server is running.

### `POST /api/chat`

Ask a question.

**Request:**
```json
{
  "question": "How do I reset my company password?"
}
```

**Response:**
```json
{
  "answer": "...",
  "source_used": "private_kb",
  "trace": [
    "Router → KB",
    "Private KB retrieval → 4 chunks",
    "KB evidence grade → GOOD",
    "Answer generation → PRIVATE KB"
  ],
  "citations": []
}
```

| Field | Meaning |
|---|---|
| `answer` | The final answer for the employee. |
| `source_used` | Where the answer came from (e.g., `private_kb`, web, direct, or insufficient evidence). |
| `trace` | Every step the agent took, in order. Great for debugging and trust. |
| `citations` | The documents or web pages used to build the answer. |

### `POST /api/ingest`

Upload a document. **Protected**: you must send the header:

```
X-Admin-Key: <your ADMIN_API_KEY>
```

The document is chunked, embedded and added to Pinecone.

---

## 14. Security Notes

- 🔒 **Never commit `.env` to Git.** Add it to `.gitignore`.
- 🔑 **Change `ADMIN_API_KEY`** to a long random value before any real use.
- 🧾 **Keep secrets in environment variables**, not in code.
- 🎯 **Give each API key only the access it needs.**
- 🏠 **Private-first design** means most questions never leave the company's systems for web search.
- ⚠️ **Web answers are labeled** as external, so employees don't mistake them for official policy.
- 📋 **Audit log** records questions and decision paths so IT can review behavior.

> For a real production rollout, you would also add: single sign-on (SSO) for employees, role-based access (some documents only for some teams), rate limiting, PII filtering in logs, and a review of what data is sent to each third-party API.

---

## 15. Limitations and Ideas for Improvement

**Current limitations**

- The grader is an LLM, so it can occasionally misjudge evidence.
- A single admin key is simple but not as strong as proper user accounts.
- SQLite is fine for a demo but not for many simultaneous users.
- Every question costs several LLM calls (route, grade, maybe rewrite, generate).
- There's no automatic way to remove outdated documents yet.

**Ideas for next steps**

| Improvement | Why |
|---|---|
| Add **hybrid search** (keywords + meaning) | Catches exact terms like error codes that meaning-search can miss. |
| Add a **reranker** | Re-orders retrieved chunks so the best ones come first. |
| Add **SSO + role-based access** | Different teams see only the documents they're allowed to. |
| Move logs to **Postgres or Langfuse/LangSmith** | Dashboards, scale, and deeper tracing. |
| Add an **evaluation set** (questions + expected answers) | Measure quality automatically after every change. |
| **"Create ticket" button** | If the agent can't help, hand off to a human with the full trace attached. |
| **Feedback buttons (👍/👎)** | Learn which answers help and which documents need fixing. |
| **Document versioning / deletion** | Remove outdated policies so they're never retrieved. |

---

## 16. FAQ

**Q: Why not just use ChatGPT?**
ChatGPT doesn't know NovaRetail's internal policies and may invent an answer. This system answers from the company's actual documents and shows its sources.

**Q: Why not fine-tune a model on the handbook?**
Policies change often. With RAG, you just upload the new document. With fine-tuning, you'd need to re-train each time, and you still couldn't easily show where an answer came from.

**Q: Why check the private KB before the web?**
Company documents are more trusted, more specific, and keep questions private. The web is a backup, not the first stop.

**Q: What happens if neither source has the answer?**
The agent rewrites the question and retries up to a limit. If it still can't find good evidence, it honestly says so instead of guessing.

**Q: Why show the trace to users?**
Trust and debugging. Employees can see where the answer came from, and IT staff can see exactly which step went wrong if an answer is bad.

**Q: Can I swap Groq for another LLM, or Pinecone for another vector DB?**
Yes. The workflow (LangGraph) is separate from the specific providers, so swapping is mostly a configuration and small code change. Remember: if you change the embedding model, re-ingest all documents and check the index dimension.

**Q: Is this production-ready?**
It's a realistic pilot. It has the right shape (API, UI, auth on uploads, audit, Docker), but a real rollout would add SSO, role-based access, monitoring, and an evaluation process (see §15).

---

*This is a learning and demonstration project. NovaRetail is a fictional company.*