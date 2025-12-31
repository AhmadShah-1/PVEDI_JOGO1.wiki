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
