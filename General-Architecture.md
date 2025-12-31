## Tools and Specifications:
*     User[User Browser]
*     Flask[Flask App app.py]
*     Auth[Microsoft Entra ID]
*     BlobService[BlobService storage/blob_service.py]
*     SearchService[SearchService rag/search_service.py]
*     AzureBlob[Azure Blob Storage]
*     AzureOpenAI[Azure OpenAI Embeddings]
*     FAISS[FAISS Vector Store]


## Program Flow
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

