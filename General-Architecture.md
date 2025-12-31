## General Tools and Specifications:
*     User[User Browser]
*     Flask[Flask App app.py]
*     Auth[Microsoft Entra ID]
*     BlobService[BlobService storage/blob_service.py]
*     SearchService[SearchService rag/search_service.py]
*     AzureBlob[Azure Blob Storage]
*     AzureOpenAI[Azure OpenAI Embeddings]
*     FAISS[FAISS Vector Store]


## Succinct Program Flow
    User -->|Login| Auth
    Auth -->|Authenticated| Flask
    User -->|Browse Documents| Flask
    Flask -->|List Files| BlobService
    BlobService -->|Query Blobs| AzureBlob
    User -->|Ask Question| Flask
    Flask -->|Search Query| SearchService
    SearchService -->|Download Index| BlobService
    SearchService -->|Load Vectors| FAISS
    SearchService -->|Generate Embeddings| AzureOpenAI
    SearchService -->|Return Results| Flask
    Flask -->|Stream Response| User
    BlobService -->|Generate SAS URL| AzureBlob
    Flask -->|Serve PDF| User
Question and Answer Flow
1. User types question and clicks "Ask"
2. Frontend POSTs to /ask_stream with {"doc_id": "...", "question": "..."}
3. Backend calls SearchService.search(doc_id, question)
4. If index not cached locally:
- Downloads from vectorstores_azureopenai/{doc_id}/ in blob storage
- Saves to temp_indices/{safe_doc_id}/
5. Loads FAISS index with Azure OpenAI embeddings
6. Performs similarity_search_with_score(query, k=5) [Selects top 5 similar results]
7. Extracts page numbers from metadata (0-indexed → 1-indexed conversion)
8. Streams response as NDJSON:
- First: {"type": "meta", "pages": [3,7,12], "pdf_url": "...", "doc_label": "..."}
- Then: {"type": "token", "content": "**Page 3**:\n[snippet text]\n\n"}
9. Frontend receives stream:
- meta event → populates "Relevant Pages" panel, enables PDF viewer
- token events → appends text to chat bubble incrementally

## System Architecture
### Technology Stack
Frontend: 
HTML/CSS/JS 
PDF.js for document rendering
Fabric.js for canvas manipulation
Modular JavaScript: chat.js, pdf_viewer.js, bookmark.js, etc

Backend: 
Python 3.10+
Flask Web framework
ms-identity-python[flask] for authentication
LangChain for RAG pipeline
FAISS (Facebook AI Similarity Search) for vector search

Azure Services:
Azure Blob Storage - Document and vector store storage
Azure OpenAI - Text embeddings for semantic search
Microsoft Identity Platform - User authentication and authorization


### Component Overview:
Frontend Modules:
chat.js - Handles user questions, streams responses from /ask_stream, manages chat UI
pdf_viewer.js - Renders PDFs using PDF.js, handles page navigation, snippet selection
bookmarks.js - Manages saved snippets and folder organization (localStorage [cookies])
thought_bubble.js - Canvas drawing tools using Fabric.js

index.html - Main UI with three-column layout (chat/thought bubble | PDF viewer | bookmarks/pages)
domain_expansion.html - UI for domain expansion route, allowing users to organize images, enter text, highlight, and generate PDFs 

Backend Services:
app.py - Flask application with routes:
- / - Main application (requires authentication)
- /browse_directory - Lists folders and files at a given path
- /get_pdf_url - Generates SAS URL for PDF viewing
- /ask_stream - Performs RAG search and streams results
- /getAToken - OAuth callback handler

storage/blob_service.py - Azure Blob Storage operations:
- list_directory_contents() - Hierarchical folder/file browsing
- get_sas_url() - Generates time-limited signed URLs for blob access
- download_vector_store() - Downloads FAISS indices to local cache

rag/search_service.py - RAG search logic:
- search() - Downloads index, performs similarity search, returns top-k results
- get_document_url() - Constructs blob path and generates PDF URL


