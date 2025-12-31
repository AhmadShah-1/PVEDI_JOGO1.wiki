Prerequisites
- Python 3.10 or higher
- Git 
Azure Account with:
- Azure Blob Storage account
- Azure OpenAI resource with embeddings deployment
- Microsoft Entra ID app registration (or B2C tenant, or External ID)

Installation Steps:
1. Clone the repository
```
git clone https://github.com/AhmadShah-1/PVEDI_JOGO1.git
cd PVEDI_JOGO1
```
2. Create virtual environment
```
# Windows
python -m venv venv
venv\Scripts\activate
```
3. Install Dependencies
```
pip install -r requirements.txt
```
4. Configure Environment Variables in .env file if local, edit Azure Environment Variables for production

5. Run App  

Local: Uncomment block of code and replace the Entra Auth in app.py to skip authentication with a test account  
Local: flask run --debug -h localhost -p 5005


Production: Ensure App service Authentication block is present  
Production: There is no specific .sh file or start command needed, just start the app  
Production: Deployment is linked via Github Actions through .github/main_jogo.yml specifying procedure and startup




