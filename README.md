# Medical Chatbot (LangChain + Pinecone + Flask)

A lightweight medical question-answering chatbot built with LangChain, Pinecone, Hugging Face embeddings, and a Flask web UI. The project extracts text from PDFs in the `data/` folder, creates embeddings, stores them in a Pinecone index, and serves a Retrieval-Augmented Generation (RAG) chat interface.

**Project structure**
- `app.py` : Flask app that serves the chat UI and performs retrieval + generation.
- `store_index.py` : Script to load PDFs, split text, create embeddings and populate the Pinecone index.
- `src/helper.py` : PDF loading, text splitting, and Hugging Face embeddings helper functions.
- `src/prompt.py` : System prompt used for the assistant.
- `templates/chat.html` : Simple front-end chat UI.
- `static/style.css` : Styles for the chat UI.
- `data/` : Place your PDF files here to index.
- `Dockerfile` : Docker image recipe.
- `requirements.txt` : Python dependencies.

**Key technologies**
- Python 3.10
- Flask (web UI)
- LangChain (chains, document loaders, text splitter, embeddings)
- Pinecone (vector store)
- Hugging Face sentence-transformers (model: `all-MiniLM-L6-v2`)
- OpenAI (chat model integration via LangChain)
- pypdf (PDF handling)
- python-dotenv (env var management)


**Environment variables**
Create a `.env` file (or set system env vars) with:

```
PINECONE_API_KEY=your_pinecone_api_key
OPENAI_API_KEY=your_openai_api_key
```

The app and indexing script read these keys (see `app.py` and `store_index.py`).


## Setup (local)

1. Clone the repo and change directory:

```powershell
cd C:\path\to\Build-a-Complete-Medical-Chatbot-with-LLMs-LangChain-Pinecone-Flask-AWS
```

2. (Recommended) Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```powershell
pip install -r requirements.txt
```

4. Add your `.env` file with `PINECONE_API_KEY` and `OPENAI_API_KEY`.

5. Put the PDF files you want to index into the `data/` directory.

6. Build the Pinecone index and upload embeddings:

```powershell
python store_index.py
```

This script will:
- Load PDFs from `data/` (via `src/helper.py`)
- Split documents into chunks
- Create embeddings with Hugging Face `all-MiniLM-L6-v2`
- Create a Pinecone index (if missing) and upsert vectors

7. Run the web app:

```powershell
python app.py
```

Open `http://localhost:8080` and interact with the chat UI.


## Running with Docker

Build image:

```powershell
docker build -t medical-chatbot .
```

Run container (use an `.env` file or pass env vars):

```powershell
docker run -p 8080:8080 --env-file .env medical-chatbot
```


## How it works (high level)
- PDF files are loaded using `langchain.document_loaders.PyPDFLoader`.
- Text is split into chunks with `RecursiveCharacterTextSplitter`.
- Embeddings are created using `HuggingFaceEmbeddings('all-MiniLM-L6-v2')`.
- Embeddings are stored in a Pinecone index via `langchain_pinecone.PineconeVectorStore`.
- At query time, the Flask app calls a retrieval chain: find top-k similar chunks and generate an answer using an LLM via LangChain's `ChatOpenAI`.


## Notes, tips & troubleshooting
- Ensure your Pinecone account is configured for Serverless (region/config) if using ServerlessSpec; otherwise adjust `store_index.py` accordingly.
- The sample uses `ChatOpenAI(model="gpt-4o")` via LangChain — change the model string if you want to use other OpenAI models.
- Embedding dimension for `all-MiniLM-L6-v2` is 384 — used when creating the Pinecone index.
- If you see performance issues indexing, split fewer documents at a time or adjust `chunk_size` in `src/helper.py`.
- Keep API keys secret. Do not commit `.env` or keys to source control.


## Next steps / Improvements
- Add authentication to the web UI.
- Persist conversation history and metadata for auditing.
- Add batching or async upserts for large datasets.
- Add unit tests and CI checks.


## Credits
Original author info in `setup.py` (Boktiar Ahmed Bappy). This README was generated from the repository layout and code.


---
If you'd like, I can also:
- Add examples `.env.example` and a small `README` section for Pinecone account setup.
- Create a short script to verify environment and run a quick smoke test.

