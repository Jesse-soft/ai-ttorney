# Ai-ttorney

An AI chatbot grounded in the Nigerian Constitution. Ask a question in plain language and it retrieves the relevant constitutional sections before answering, so responses are tied to the actual text rather than the model's memory alone.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Jesse-soft/Jesse-soft/blob/main/Ai-ttorney.ipynb)

> **Status:** working prototype, in active development.
> **Disclaimer:** Ai-ttorney is a technology project, not a lawyer. It does not give legal advice. Always verify answers against the official text and consult a qualified legal practitioner for real legal matters.

---

## Why this exists

Most people never read the constitution that governs them. Ai-ttorney is an attempt to make it searchable and understandable in plain language, with a focus on Nigerian legal and civic questions, especially around elections and citizens' rights.

The long-term goal is an "indigenous" AI attorney that knows Nigeria's constitution, history and culture. This repository is the first step: a retrieval-based chatbot over the constitution.

---

## What it does

- Answers questions about the Nigerian Constitution in plain language
- Retrieves the most relevant sections first, then generates an answer from them
- Rewrites the user's question into search keywords with Gemini, which improves retrieval when people phrase things casually
- Runs entirely in Google Colab on free-tier APIs

---

## How it works

```mermaid
flowchart LR
    A[User question] --> B[Gemini rewrites question into keywords]
    B --> C[BM25 search over 320 constitution sections]
    C --> D[Top matching sections]
    D --> E[Gemini answers using only those sections]
    E --> F[Answer to user]
```

### 1. Data preparation

The constitution text (FAOLEX/PLAC copy) is split into **320 sections** and stored as `constitution_sections.json`. Splitting by section keeps each retrieved passage small, self-contained and easy to cite.

### 2. Query rewriting

A casual question like "can the police just arrest me?" rarely shares words with the legal text. Gemini first rewrites the question into keywords closer to the constitution's own language.

### 3. Retrieval

The keywords are scored against all sections using **BM25**, a keyword-based ranking algorithm. The highest-scoring sections are selected.

### 4. Answer generation

The retrieved sections are passed to Gemini together with the original question, and the model is asked to answer from that text.

---

## Tech stack

| Part | Tool |
| --- | --- |
| Language | Python |
| Model | Gemini (`gemini-3.5-flash`) via the `google-genai` SDK |
| Retrieval | BM25 keyword search |
| Data format | JSON (`constitution_sections.json`) |
| Environment | Google Colab, with files stored in Google Drive |

---

## Getting started

### Prerequisites

- A Google account (for Colab and Drive)
- A free Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Setup

1. Open the notebook in Colab using the badge at the top of this file.
2. Add your API key as a Colab secret:
   - Click the key icon in the left sidebar
   - Add a secret named `GEMINI_API_KEY` and paste your key
   - Turn on notebook access for it
3. Create a folder named `aittorney` in your Google Drive and place `constitution_sections.json` inside it.
4. Run the cells from top to bottom. The first cells mount Drive and install `google-genai`.
5. Ask a question in the chat cell.

### Security note

The API key is read from Colab secrets with `userdata.get("GEMINI_API_KEY")` and is never written into the notebook. Do not paste a key directly into any cell.

---

## Example

```text
Q: What does the constitution say about freedom of expression?
A: (answer drawn from the retrieved section on freedom of expression)
```

Replace this with a real question and answer from your own runs.

---

## Limitations

- **Not legal advice.** Answers can be incomplete or wrong.
- **Keyword retrieval.** BM25 matches words, not meaning, so unusual phrasing can miss the right section even after query rewriting.
- **Constitution only.** It does not yet cover statutes, case law, the Electoral Act or other legal sources.
- **Free-tier limits.** Rate limits on the free Gemini tier can slow or interrupt long sessions.
- **Currency.** Constitutional amendments after the source copy was published are not included.
- **Elections.** For voting dates, procedures and results, use the official electoral commission, not this tool.

---

## Roadmap

- [ ] Show the cited section number alongside each answer
- [ ] Add more sources: the Electoral Act, other statutes and landmark cases
- [ ] Add Nigerian history and culture as context
- [ ] Try embedding-based retrieval alongside BM25
- [ ] Evaluate answer quality against a set of test questions
- [ ] Move from notebook to a web app
- [ ] Evolve from a chatbot into an agent that can take multi-step actions

---

## Project history

1. **Terminal agent** (`agent.py`): the first version, built with the Anthropic SDK.
2. **Chat prototype**: a published chat prototype.
3. **Current version**: a Gemini chatbot with retrieval over the constitution, running on Colab and free-tier APIs.

---

## Author

**Jesse Onyedire**
[LinkedIn](https://linkedin.com/in/jesse-onyedire-92787825b) | [GitHub](https://github.com/Jesse-soft) | onyedirejesse@gmail.com
