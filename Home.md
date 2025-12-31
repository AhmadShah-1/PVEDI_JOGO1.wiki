Welcome to the PVEDI_JOGO1 wiki!

JOGO (Jobsite Operations Guidelines Operator) is a project meant to assist Engineers in finding relevant information, and creating reports based off of NYC Building Codes. This encompasses all codes present in the Network Drive (Y), in two directories: one for PDF files, the other for the embeddings of those PDFs. The type of codes correlate to structural, zoning, containment, examination, etc. 

The main page of JOGO is the RAG operation, below depicts the expected stages of usage:
- User navigates through file explorer, and selects a file
- User enters a question, regarding the type of information required into the "ask" bar
- The text-embedding-3-small model from Azure, reads the saved embeddings from the "vectorstores_azureopenai" folder within the "nyccodesvectorstore" container
- The results of the text-embedding model then returns all texts from the document that are in reference to the question along with their appropriate page numbers.
- The user can access the page numbers the text-embedding model returned
- The results are simultaneously passed to the llm model, to facilitate a summarized explanation.
- The user is able to create snippets of the PDF which can be organized within folders. [The folders and images are saved for the browser session [cookies]]
- The user can place the images into the "Thought Bubble" to create a saved PNG.
- For detailed reports: the user can navigate to "Domain Expansion" to organize the saved images, but also create Notes, textboxes, and drawings. Exporting the content into PNG or PDF format.