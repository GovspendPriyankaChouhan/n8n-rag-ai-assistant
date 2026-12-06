# n8n RAG AI Assistant

An end-to-end Retrieval-Augmented Generation (RAG) demonstration built with n8n, Google Drive, Google Gemini, Hugging Face embeddings, and Pinecone. The project uses a fictional office-supplies business knowledge base to demonstrate document ingestion and conversational question answering.

## Project overview

The solution is implemented as two separate n8n workflows. They are separate because document ingestion and user-facing chat have different triggers and purposes; together, they form one project.

### Workflow 01 — RAG Document Ingestion

**Purpose:** Load a document from Google Drive, extract and split its content, create embeddings, and insert the resulting documents into Pinecone.

Main nodes:
1. **Google Drive Trigger** — detects a newly created file in the configured Drive location.
2. **Download file** — downloads the file content.
3. **Default Data Loader** — loads document content from the downloaded binary file.
4. **Recursive Character Text Splitter** — splits the loaded content into smaller chunks.
5. **Hugging Face Inference Embeddings** — creates vector embeddings for the document chunks.
6. **Pinecone Vector Store** — inserts the embedded documents into the configured Pinecone index.

The workflow export also contains an HTTP Request node used during the original Pinecone index setup. It is disconnected from the ingestion execution path and is not required for routine document ingestion once the index has been created. Review and configure it separately before using it for any index-management operation.

### Workflow 02 — Conversational RAG AI Agent

**Purpose:** Accept a chat question, retrieve relevant knowledge from Pinecone, and generate a conversational answer.

Main nodes:
1. **When chat message received** — receives the user's message.
2. **AI Agent** — orchestrates the response and retrieval process.
3. **Google Gemini Chat Model** — generates the natural-language response.
4. **Pinecone Vector Store** — provides the knowledge-search tool used by the agent.
5. **Hugging Face Inference Embeddings** — embeds the search query using the compatible embedding model.
6. **Simple Memory** — maintains conversational context.

## Architecture

```text
Google Drive
    |
    v
Google Drive Trigger -> Download file
                              |
                              v
                       Default Data Loader
                              ^
                              |
                  Recursive Character Text Splitter
                              |
                              v
                    Pinecone Vector Store
                              ^
                              |
                    Hugging Face Embeddings


Chat Trigger -> AI Agent -> Response
                  |   |  \
                  |   |   +-> Simple Memory
                  |   +------> Google Gemini Chat Model
                  +----------> Pinecone Knowledge Search
                                  ^
                                  |
                         Hugging Face Embeddings
```

## Technology stack

- **n8n** — workflow automation and AI orchestration
- **Google Drive** — source document storage and trigger
- **Google Gemini** — conversational language model
- **Hugging Face Inference** — text embedding generation
- **Pinecone** — vector database and semantic retrieval
- **RAG** — retrieval-augmented response generation pattern

## Sample knowledge base

`knowledge-base/Northstar_Office_Supplies_Knowledge_Base.pdf` is a fictional sample document used to demonstrate the workflow. Northstar is only the example business represented in the knowledge-base content; it is not the name of the project or repository.

## Repository structure

```text
n8n-rag-ai-assistant/
├── README.md
├── workflows/
│   ├── 01-rag-document-ingestion.json
│   └── 02-conversational-rag-ai-agent.json
├── knowledge-base/
│   └── Northstar_Office_Supplies_Knowledge_Base.pdf
└── screenshots/
    └── (add workflow screenshots here)
```

## Setup overview

1. Create or open an n8n instance.
2. Create a Google Drive folder for the documents and upload the sample PDF.
3. Create a Pinecone index. Its vector dimension and similarity metric must match the selected embedding model and the model used by both workflows.
4. Import the two JSON workflow files from the `workflows` folder into n8n.
5. Reconnect your own Google Drive, Pinecone, Hugging Face, and Google Gemini credentials in the imported nodes.
6. Select/configure the correct Google Drive folder and Pinecone index in the relevant nodes.
7. Confirm that the same compatible Hugging Face embedding model is used for ingestion and retrieval.
8. Test document ingestion, then test the chat workflow with questions answered by the sample PDF.
9. Activate/publish the workflows only after testing and checking the credentials and permissions.

**Important:** Workflow exports do not contain usable credentials. You must reconnect credentials and review node settings after importing. The Pinecone index must already exist before the ingestion workflow can insert documents.

## Security

- Never commit API keys, access tokens, passwords, credential exports, or private webhook URLs.
- Use n8n's credential manager rather than hardcoding secrets in workflow nodes.
- Review exported JSON files before publishing them publicly.
- If a key has ever been exposed, revoke it and create a replacement.

## Current scope and limitations

- The sample knowledge base is fictional and intended for demonstration.
- The ingestion trigger is configured for newly created files; update detection, duplicate prevention, and deletion synchronisation are not implemented as dedicated features in this version.
- The assistant's answer quality depends on document quality, chunking, embedding compatibility, retrieval settings, and the language model.
- This is a knowledge-retrieval assistant; it does not place orders, issue refunds, or perform business transactions.

## Possible future enhancements

- Handle document updates and deletions.
- Add duplicate detection and metadata filters.
- Include source references in answers.
- Add retrieval evaluation and response-quality testing.
- Add logging, retries, and error notifications.
- Connect the assistant to a helpdesk or order-management system.

## Project outcome

This project demonstrates how to build a document ingestion pipeline and a conversational RAG assistant using low-code workflow automation, embeddings, vector search, and a large language model.
