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



## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## Support

For issues and questions, please open a GitHub issue.
