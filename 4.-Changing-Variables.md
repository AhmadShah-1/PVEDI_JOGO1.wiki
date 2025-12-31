# Required Keys
For single tenant app:  
On Azure, navigate to App registrations/<your app>, copy tenant ID from Overview  
AUTHORITY=https://login.microsoftonline.com/<Directory (tenant) ID\>

On Azure, navigate to App registrations/\<your app\>, copy Application ID from Overview  
CLIENT_ID=\<Application (client) ID\>

On Azure, navigate to App registrations/<your app>/Manage/Certificates & secrets, create a "New client secret", copy the "Value" [You will never be able to view this again]  
CLIENT_SECRET=\<Secret Key\>

On Azure, navigate to App registrations/\<your app\>/Manage/Authentication, register both local URL and web URL
Local:  
REDIRECT_URI=http://localhost:5005/getAToken

Note that the Production URL must use https  
Production:  
REDIRECT_URI=https://\<app domain\>/getAToken

Storage Connections (Blob Storage):  
Navigate to \<Storage Account\>/Security + networking/Access keys and copy the "Connection String"  
AZURE_STORAGE_CONNECTION_STRING=\<Connection String\>

Azure Embedding Model:  
Navigate to <Azure OpenAi resource>/Resource Management/Keys and Endpoint  
AZURE_OPENAI_API_KEY=\<KEY1\>  
AZURE_OPENAI_ENDPOINT=\<Endpoint\>  
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=\<Deployment name of model\> // You must create a model deployment first  
AZURE_OPENAI_API_VERSION="2023-05-15"  