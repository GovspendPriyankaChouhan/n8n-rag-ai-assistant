# n8n RAG AI Assistant

An end-to-end Retrieval-Augmented Generation (RAG) AI assistant built using n8n, Google Gemini, Hugging Face, Pinecone, and Google Drive.

This project demonstrates how business documents can be ingested, processed, converted into vector embeddings, and retrieved to support context-aware conversational AI responses.

## Project Overview

The solution consists of two independent but connected workflows:

1. **RAG Document Ingestion** – Processes documents and stores their embeddings in Pinecone.
2. **Conversational RAG AI Agent** – Retrieves relevant information from Pinecone and uses an AI agent to answer user questions.

A fictional company, Northstar Office Supplies, is used as the sample knowledge-base scenario.

## Architecture

### Workflow 01 — RAG Document Ingestion

**Objective:** Automatically process documents uploaded to a designated Google Drive folder and store their content in Pinecone.

Workflow components:

- **Google Drive Trigger:** Detects newly created files.
- **Download File:** Downloads the selected document.
- **Default Data Loader:** Extracts document content.
- **Recursive Character Text Splitter:** Divides content into smaller chunks.
- **Hugging Face Embeddings:** Converts text into vector embeddings.
- **Pinecone Vector Store:** Stores the processed documents for retrieval.

![RAG Document Ingestion Workflow](RAG_01.png)

### Workflow 02 — Conversational RAG AI Agent

**Objective:** Answer user questions using relevant information retrieved from the indexed knowledge base.

Workflow components:

- **When Chat Message Received:** Receives the user's message.
- **AI Agent:** Orchestrates the question-answering process.
- **Google Gemini Chat Model:** Generates conversational responses.
- **Pinecone Vector Store:** Retrieves relevant knowledge-base information.
- **Hugging Face Embeddings:** Converts queries into vectors for retrieval.
- **Simple Memory:** Maintains conversational context.

![Conversational RAG AI Agent](RAG_02.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and AI orchestration |
| Google Drive | Document storage and ingestion trigger |
| Google Gemini | Conversational language model |
| Hugging Face | Text embedding generation |
| Pinecone | Vector database and semantic retrieval |
| RAG | Grounded knowledge retrieval |

## Sample Knowledge Base

The project includes a fictional office supplies knowledge base containing:

- Company information
- Product catalogue and pricing
- Ordering and payment procedures
- Shipping and delivery policies
- Returns and refund procedures
- Product warranties
- Customer support information
- Frequently asked questions

**Sample document:** `Northstar_Office_Supplies_Knowledge_Base.pdf`

## Example Use Cases

The assistant can respond to questions such as:

- What products are available?
- What is the price of a particular product?
- What are the available payment options?
- What is the delivery timeline?
- What is the return and refund policy?
- What warranty applies to a product?

Responses are generated using information retrieved from the knowledge base.

## Setup Instructions

To reproduce this project:

1. Set up an n8n instance.
2. Configure Google Drive credentials.
3. Upload the sample PDF to a designated Google Drive folder.
4. Create a Pinecone index compatible with the selected embedding model.
5. Configure Hugging Face embedding credentials.
6. Configure Google Gemini credentials.
7. Import the two workflow JSON files from the `workflows` directory.
8. Reconnect the required credentials and configure the Google Drive folder.
9. Configure the Pinecone index in both workflows.
10. Activate the ingestion workflow and publish the conversational workflow.

**Note:** API credentials are not included in this repository. Configure your own credentials before executing the workflows.

## Current Implementation Scope

- Document ingestion is configured for newly created files.
- PDF extraction and text chunking are implemented.
- Vector embeddings are stored in Pinecone.
- The conversational agent retrieves information from the vector store.
- Simple Memory supports conversational context.

Document update synchronisation, duplicate detection, document deletion handling, and retrieval evaluation are potential future enhancements.

## Future Enhancements

- Support additional document formats.
- Implement document update and deletion synchronisation.
- Add duplicate document detection.
- Include source citations in responses.
- Improve retrieval using metadata filtering and reranking.
- Add retrieval accuracy and response-quality evaluation.
- Implement workflow error handling and monitoring.
- Integrate with customer support systems.

## Project Outcome

This project demonstrates the practical implementation of a document-based RAG architecture using workflow automation, vector databases, embedding models, and conversational AI.

It showcases how unstructured business information can be transformed into a searchable knowledge base and made accessible through a conversational interface.

**Technologies:** n8n | RAG | Google Gemini | Hugging Face | Pinecone | Google Drive | AI Agents
