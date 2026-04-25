# 🧠 NLP + Knowledge Graph — Scoring & Conversation Analysis

> End-to-end NLP pipeline for scoring and analyzing conversations across **Customer Support**, **Sales Calls**, and **HR Interviews**.

**Stack:** spaCy · HuggingFace BERT · Neo4j · LangChain · OpenAI · Pandas · scikit-learn · FastAPI · Flask

---

## 📸 What it does

- **NER + Entity extraction** — spaCy identifies people, organizations, products, dates in every conversation
- **Zero-shot classification** — HuggingFace BART classifies conversation type and quality without fine-tuning
- **Knowledge Graph** — Neo4j stores conversations, agents, topics, outcomes as a queryable graph
- **Personalized scoring** — GPT-4 scores each conversation on 6 dimensions using graph context
- **Advanced prompting** — few-shot, chain-of-thought, and structured output techniques
- **Web UI** — warm editorial-style dashboard with Analyze / Dashboard / Scores views

---

## 🗂 Project Structure

```
nlp_kg_assistant.ipynb     <- Main notebook (run phases 0 to 9)
README.md                  <- This file
```

---

## Stack

| Layer | Technology |
|---|---|
| NLP / NER | spaCy (en_core_web_sm) |
| Classification | HuggingFace BART (zero-shot) |
| Knowledge Graph | Neo4j + Cypher |
| LLM | OpenAI GPT-4o-mini |
| Orchestration | LangChain |
| Data | Pandas + scikit-learn |
| API | FastAPI + Uvicorn (port 8001) |
| Web UI | Flask (auto port) |
| Scoring | Pydantic + GPT-4 as judge |

---

## Quickstart

### 1. Prerequisites

- Neo4j Desktop installed and running locally (bolt://localhost:7687)
- Python 3.10+
- OpenAI API key

### 2. Install dependencies

```bash
pip install openai langchain langchain-openai langchain-community spacy transformers datasets peft accelerate neo4j pandas scikit-learn fastapi uvicorn pydantic python-dotenv flask httpx nest-asyncio torch sentence-transformers
python -m spacy download en_core_web_sm
```

### 3. Configure Phase 1

```python
OPENAI_API_KEY = "sk-proj-..."      # your OpenAI key
NEO4J_PASSWORD = "your-password"    # your Neo4j password
```

### 4. Run all phases top to bottom

Phase 0 to Phase 9. The web UI launches automatically at the end with a clickable link.

---

## Phases

| Phase | What it does |
|---|---|
| 0 | Install all dependencies |
| 1 | Config + OpenAI baseline |
| 2 | 8 synthetic conversations — Customer Support, Sales, HR |
| 3 | NLP pipeline — spaCy NER, key phrases, sentiment signals |
| 4 | HuggingFace zero-shot classification — type + quality |
| 5 | Neo4j Knowledge Graph — ingest + Cypher queries |
| 6 | Personalized scoring — 6 dimensions, graph context + LLM |
| 7 | Advanced prompt engineering — few-shot, CoT, structured output |
| 8 | FastAPI REST API (port 8001) |
| 9 | Flask Web UI — Analyze / Dashboard / Scores |

---

## Knowledge Graph Schema

```
(Person)-[:CONDUCTED]->(Conversation)
(Person)-[:PARTICIPATED_IN]->(Conversation)
(Conversation)-[:COVERS]->(Topic)
(Conversation)-[:ABOUT]->(Product)
(Conversation)-[:RESULTED_IN]->(Outcome)
```

Query directly in Neo4j Browser at http://localhost:7474:

```cypher
MATCH (p:Person {role: 'agent'})-[:CONDUCTED]->(c:Conversation)-[:COVERS]->(t:Topic)
RETURN p.name, collect(t.name) AS topics
ORDER BY p.name
```

---

## Scoring Dimensions (6 dimensions, 1-5 scale)

| Dimension | What it measures |
|---|---|
| Communication | Clarity and structure of agent language |
| Empathy | Emotional intelligence and acknowledgment |
| Resolution | How well the issue was resolved |
| Professionalism | Tone, vocabulary, brand alignment |
| Efficiency | Time-to-resolution, conciseness |
| Overall | Holistic quality score |

---

## API Endpoints (FastAPI port 8001)

| Endpoint | Method | Description |
|---|---|---|
| /analyze | POST | Full NLP + scoring on any conversation |
| /agents | GET | Agent performance stats from graph |
| /topics | GET | Topic network from knowledge graph |
| /resolutions | GET | Resolution rates by conversation type |
| /similar/{id} | GET | Find similar conversations via graph |
| /scores | GET | All pre-computed scores |
| /docs | GET | Swagger UI |

---

## Next Steps

- Fine-tune BERT/CamemBERT with LoRA on labeled conversation dataset
- Add LangGraph for multi-step analysis workflows
- Persist scores to Neo4j for trend analysis
- Docker Compose for Neo4j + FastAPI + Flask
- Add pytest for pipeline and API testing
- Multilingual support with CamemBERT (French)

---

## License

MIT
