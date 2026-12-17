# Document-Based Question Answering using RAG

A Python-based Retrieval-Augmented Generation (RAG) application that allows users to ask questions about PDF documents. It uses LangChain for document processing, OpenAI for embeddings and language model responses, and Qdrant for vector storage and similarity-based retrieval.

## Features

- **PDF Ingestion:** Load PDF documents using LangChain's `PyPDFLoader`.
- **Text Chunking:** Split extracted document content into smaller chunks using `RecursiveCharacterTextSplitter`.
- **Embedding Generation:** Generate vector embeddings using OpenAI's `text-embedding-3-large` model.
- **Vector Storage:** Store document embeddings in a Qdrant vector database.
- **Similarity Search:** Retrieve relevant document chunks based on user queries.
- **Question Answering:** Provide retrieved document context to an OpenAI language model to generate answers.

## Technology Stack

- Python
- LangChain
- OpenAI API
- Qdrant
- Docker
- Docker Compose

## Project Structure

```text
python-rag-document-qa/
│
├── rag/
│   ├── index.py
│   ├── chat.py
│   ├── docker-compose.yml
│   └── .env.example
│
├── .gitignore
├── requirements.txt
└── README.md
```

## How It Works

The application follows a basic RAG workflow:

1. **Document Loading:** `index.py` loads a PDF document using LangChain's `PyPDFLoader`.
2. **Text Splitting:** The extracted content is divided into chunks using `RecursiveCharacterTextSplitter`.
3. **Embedding Generation:** OpenAI embeddings are generated for the document chunks.
4. **Vector Storage:** The embeddings and associated document information are stored in a Qdrant collection named `learning_rag`.
5. **Similarity Retrieval:** `chat.py` searches the Qdrant collection to retrieve relevant chunks based on the user's question.
6. **Answer Generation:** The retrieved context is passed to an OpenAI language model along with the user's question to generate an answer.

## Prerequisites

- Python 3.10 or later
- Docker Desktop with Docker Compose
- OpenAI API key
- A PDF document for processing

## Setup and Execution

### 1. Configure Environment Variables

Create a `.env` file inside the `rag/` directory using `.env.example` as a reference.

Add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key
```

### 2. Provide a PDF Document

Place your PDF document inside the `rag/` directory.

The default PDF filename in `index.py` is:

```python
pdf_path = Path(__file__).parent / "nodejs.pdf"
```

If your PDF has a different filename, update `nodejs.pdf` in `index.py` accordingly.

### 3. Start the Qdrant Vector Database

Run the following command from the project root:

```bash
docker compose -f rag/docker-compose.yml up -d
```

Qdrant will be available at:

```text
http://localhost:6333
```

### 4. Index the PDF Document

Run the indexing script:

```bash
python rag/index.py
```

This loads the PDF, splits its content, generates embeddings, and stores them in Qdrant.

### 5. Ask Questions About the Document

After indexing is complete, run:

```bash
python rag/chat.py
```

Enter your question when prompted:

```text
Ask something:
```

The application retrieves relevant document chunks and uses them as context to generate an answer.