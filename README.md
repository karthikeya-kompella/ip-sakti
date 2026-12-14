# IP-SAKTI Sahayak — Backend

A multilingual assistant that answers intellectual-property and regulatory
questions about Ayurvedic products across jurisdictions, grounded in
regulation documents and citing its sources.

Frontend: [ip-sakti-frontend](https://github.com/karthikeya-kompella/ip-sakti-frontend)

---

## The problem

An Ayurvedic company that wants to sell a product in India, the US or China
faces three different regulators (AYUSH, FDA, NMPA) and three sets of IP rules.
Classical formulations can't be patented in India (Patents Act, Section 3(p))
and are protected through the Traditional Knowledge Digital Library instead,
while a novel formulation may be patentable. Answers are scattered across long
regulation PDFs in several languages.

IP-SAKTI Sahayak lets a user ask in their own language and get an answer
grounded in the relevant regulator's documents, with citations, a confidence
level, and a side-by-side comparison across jurisdictions.

## Features

- **Jurisdiction-aware RAG** — every document is tagged with a regime
  (`IN-AYUSH`, `US-FDA`, `CN-NMPA`), and retrieval only searches the regime asked about
- **Compare jurisdictions** — one question answered per regime, then a synthesis
  that contrasts them
- **Corrective RAG (CRAG)** — an LLM grades each retrieved chunk; when retrieval
  is weak, the query is rewritten and retrieval runs again
- **Ambiguity check** — vague questions get clarifying questions back instead of a guess
- **Confidence score** derived from retrieval quality, returned with every answer
- **Multilingual** — multilingual embeddings; answers in the question's language
  or a requested one, with a check for answers drifting into another script
- **Formulation classifier** — classifies a product description (classical,
  proprietary, new drug, phytopharmaceutical, nutraceutical, cosmetic) and
  explains its IP posture, with a TKDL reference for classical formulations
- **Answer evaluation** — LLM-judged faithfulness and relevancy scores
- **Auth** — email/password with JWT, plus Google sign-in
- **Query cache** — repeated questions served from an in-memory TTL cache

## Architecture

```
React frontend
      │  JWT
      ▼
FastAPI  (/api/v1)
  ├── auth        register, login, Google login
  ├── documents   upload PDF → extract → chunk → embed → Pinecone   (admin)
  ├── query       ambiguity check → CRAG retrieval → generation → confidence
  │   └── compare one answer per regime + synthesis
  ├── classify    formulation type + IP posture
  └── regimes     supported jurisdictions
      │
      ├── PostgreSQL   users, conversations, messages, document records
      ├── Pinecone     chunk vectors with regime / language / doc_type metadata
      ├── Hugging Face Inference API   multilingual embeddings
      └── OpenRouter   LLM for grading, rewriting, generation, evaluation
```

## Tech stack

| Layer | Technology |
|---|---|
| API | FastAPI, Pydantic v2 |
| Database | PostgreSQL, SQLAlchemy |
| Auth | JWT (python-jose), bcrypt (passlib), Google OAuth |
| Vector store | Pinecone |
| Embeddings | `paraphrase-multilingual-MiniLM-L12-v2` via Hugging Face Inference API |
| LLM | OpenRouter |
| PDF parsing | pypdf |
| Cache | cachetools TTL cache |

## API

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/google-login

GET    /api/v1/regimes

POST   /api/v1/documents/upload       (admin) PDF + title, regime, language, doc_type
GET    /api/v1/documents
DELETE /api/v1/documents/{id}         (admin)

POST   /api/v1/query                  question in one regime
POST   /api/v1/query/compare          same question across several regimes

POST   /api/v1/classify               classify a formulation description
```

Interactive docs are at `/docs` once the server is running.

## Running locally

```bash
git clone https://github.com/karthikeya-kompella/ip-sakti.git
cd ip-sakti
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/ipsakti
REDIS_URL=redis://localhost:6379/0
SECRET_KEY=change-me
OPENROUTER_API_KEY=your-openrouter-key
HF_TOKEN=your-huggingface-token
PINECONE_API_KEY=your-pinecone-key
PINECONE_INDEX_NAME=ipsakti-documents
GOOGLE_CLIENT_ID=optional-google-oauth-client-id
```

The Pinecone index must use the embedding model's dimension (384).

```bash
uvicorn app.main:app --reload
```

Tables are created on startup. The API runs at http://127.0.0.1:8000.

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
