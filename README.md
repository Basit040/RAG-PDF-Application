# RAG PDF Application

A production-ready Retrieval-Augmented Generation (RAG) application for ingesting PDF documents and querying them using AI. Built with FastAPI, Inngest, Qdrant, and Streamlit.

## Features

- 📄 **PDF Ingestion**: Upload and process PDF documents with automatic chunking and embedding
- 🔍 **Semantic Search**: Query your documents using natural language
- 🤖 **AI-Powered Answers**: Get contextual answers from your documents using GPT-4o-mini
- ⚡ **Async Workflows**: Built with Inngest for reliable, observable background processing
- 🎯 **Vector Search**: Powered by Qdrant for fast and accurate semantic retrieval
- 🖥️ **User-Friendly UI**: Streamlit interface for easy interaction

## Architecture

- **FastAPI**: REST API server with Inngest integration
- **Inngest**: Workflow orchestration with throttling and rate limiting
- **Qdrant**: Vector database for semantic search
- **OpenAI**: Text embeddings (text-embedding-3-large) and LLM (GPT-4o-mini)
- **LlamaIndex**: PDF processing and text chunking
- **Streamlit**: Interactive web interface

## Prerequisites

- Python 3.12+
- Qdrant running locally on port 6333
- OpenAI API key
- Inngest Dev Server (for local development)

## Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd ai-agent-rag-production-app
   ```

2. **Install dependencies using uv**
   ```bash
   uv sync
   ```

   Or with pip:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   INNGEST_API_BASE=http://127.0.0.1:8288/v1
   ```

4. **Start Qdrant**
   
   Using Docker:
   ```bash
   docker run -p 6333:6333 qdrant/qdrant
   ```

5. **Start Inngest Dev Server**
   ```bash
   npx inngest-cli@latest dev
   ```

## Usage

### 1. Start the FastAPI Server

```bash
uv run uvicorn main:app --reload
```

The API will be available at `http://localhost:8000`

### 2. Start the Streamlit Interface

```bash
uv run streamlit run streamlit_app.py
```

The UI will open in your browser at `http://localhost:8501`

### 3. Using the Application

**Upload PDFs:**
1. Navigate to the Streamlit interface
2. Use the file uploader to select a PDF
3. The system will automatically chunk and embed the document
4. Documents are stored in Qdrant for retrieval

**Query Documents:**
1. Enter your question in the query form
2. Adjust the number of chunks to retrieve (default: 5)
3. Click "Ask" to get AI-generated answers
4. View the answer and source documents

## Project Structure

```
.
├── main.py              # FastAPI app with Inngest functions
├── streamlit_app.py     # Streamlit user interface
├── data_loader.py       # PDF processing and embedding
├── vector_db.py         # Qdrant vector database operations
├── custom_types.py      # Pydantic models for type safety
├── .env                 # Environment variables (not in git)
└── uploads/             # Uploaded PDF storage (created automatically)
```

## API Endpoints

### Inngest Functions

**1. RAG: Ingest PDF**
- **Event**: `rag/ingest_pdf`
- **Throttle**: 2 requests per minute
- **Rate Limit**: 1 request per 4 hours per source_id
- **Steps**:
  - Load and chunk PDF
  - Generate embeddings
  - Upsert to Qdrant

**2. RAG: Query PDF**
- **Event**: `rag/query_pdf_ai`
- **Steps**:
  - Embed query
  - Search Qdrant
  - Generate AI answer with context

## Configuration

### Embedding Settings
- **Model**: `text-embedding-3-large`
- **Dimensions**: 3072
- **Chunk Size**: 1000 characters
- **Chunk Overlap**: 200 characters

### LLM Settings
- **Model**: `gpt-4o-mini`
- **Max Tokens**: 1024
- **Temperature**: 0.2

### Vector Database
- **Collection**: `docs`
- **Distance Metric**: Cosine similarity
- **URL**: `http://localhost:6333`

## Development

### Running Tests
```bash
uv run pytest
```

### Type Checking
```bash
uv run mypy .
```

### Code Formatting
```bash
uv run black .
uv run isort .
```

## Troubleshooting

### Error: "limit: Field required"
This occurs if you use `count` instead of `limit` in `inngest.Throttle()`. Ensure you're using:
```python
throttle=inngest.Throttle(limit=2, period=datetime.timedelta(minutes=1))
```

### Qdrant Connection Error
Ensure Qdrant is running:
```bash
docker ps | grep qdrant
```

### Inngest Dev Server Not Running
Start the Inngest dev server:
```bash
npx inngest-cli@latest dev
```

### OpenAI API Errors
Verify your API key is set correctly in `.env` and has sufficient credits.

## Production Deployment

For production deployment:

1. **Update Inngest Configuration**
   ```python
   inngest_client = inngest.Inngest(
       app_id="rag_app",
       is_production=True,
       event_key=os.getenv("INNGEST_EVENT_KEY"),
       signing_key=os.getenv("INNGEST_SIGNING_KEY")
   )
   ```

2. **Use Managed Qdrant**
   - Sign up for Qdrant Cloud
   - Update connection URL in `vector_db.py`

3. **Deploy FastAPI**
   - Use services like Railway, Render, or AWS
   - Ensure environment variables are set

4. **Deploy Streamlit**
   - Use Streamlit Cloud or any hosting service
   - Point to your FastAPI backend

## License

MIT License

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## Support

For issues and questions, please open a GitHub issue.