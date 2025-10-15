# Knowledge-Based Search Engine

## Project Overview
The Knowledge-Base Search Engine is a document search system that leverages **retrieval-augmented generation (RAG)** using OpenAI LLMs. It allows users to upload documents (PDFs or text), index them, and query across them to get **synthesized answers**.  

This project also includes a **static website** demonstrating the search engine in action.

---

## Features
- Upload multiple text/PDF documents.
- Automatic text chunking and indexing for retrieval.
- Query-based document search with context-aware answer generation.
- Integration with OpenAI LLM (`gpt-4o-mini`) for answer synthesis.
- Static website frontend to showcase the search engine.
- Backend API implemented using **FastAPI**.

---

## Project Structure

knowledgebase-search/
│
├── app/
│ ├── main.py # FastAPI app entry point
│ ├── api/
│ │ ├── ingest.py # Endpoint to upload/index documents
│ │ └── query.py # Endpoint to query documents
│ └── core/
│ └── rag.py # RAG and LLM integration
├── static-site/ # Static website showcasing the search engine
├── tests/ # Unit tests for API
├── venv/ # Virtual environment
└── .gitignore



---

## Technologies Used
- **Backend:** Python, FastAPI  
- **Frontend:** Static HTML/CSS/JS  
- **Database:** Local embeddings storage using in-memory lists  
- **LLM:** OpenAI GPT-4o-mini via `openai` Python SDK  
- **Tools:** `python-dotenv` for environment variables  

---

## Installation

1. Clone the repository:

https://github.com/karthikrajesh10/knowledge-based-engine
cd knowledgebase-search
Create and activate a virtual environment:


python -m venv venv
venv\Scripts\activate   # Windows
# OR
source venv/bin/activate  # Mac/Linux
Install dependencies:


pip install -r requirements.txt
Create a .env file in the project root and add your OpenAI API key:

ini
Copy code
OPENAI_API_KEY=your_openai_api_key_here
Usage
1. Run the FastAPI server

uvicorn app.main:app --reload
2. API Endpoints
Upload documents


POST /ingest
Body (form-data):
- file: <PDF or TXT file>
Response:


{
    "message": "Document 'sample.pdf' indexed successfully!",
    "chunks": 1
}
Query documents


POST /query
Body (JSON):
{
    "query": "Your question here"
}
Response:


Copy code
{
    "answer": "Synthesized answer based on documents."
}
3. Static Website
Open the static-site/index.html in your browser to:

Upload documents

Type a query

View results directly

Notes
Ensure .env is included in .gitignore to avoid exposing your API key.

Works with multiple PDFs; large documents are automatically chunked for better retrieval.

Demo
https://youtu.be/fIKqJ_S-IlM

Author
Karthik R S
