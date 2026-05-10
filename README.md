# RAG Document Chatbot

This is an NLP project for asking questions over uploaded documents using Retrieval-Augmented Generation (RAG). The app lets a user upload PDF or text files, converts the content into embeddings, stores them in a FAISS vector database, and answers questions using retrieved document context with a Hugging Face language model.

## Project Overview

The goal of this project is to demonstrate a practical document question-answering workflow:

1. Upload one or more knowledge documents.
2. Split the document text into smaller chunks.
3. Create embeddings for each chunk.
4. Store the embeddings in a local FAISS vector store.
5. Retrieve the most relevant chunks for a user question.
6. Generate an answer using an LLM with the retrieved context.

This project was prepared as a personal/educational NLP and RAG chatbot implementation.

## Features

- Streamlit interface with two main pages:
  - Document embedding
  - RAG chatbot
- PDF and text file support
- Local FAISS vector store creation and update
- Hugging Face model integration
- Conversational retrieval with short chat memory
- Source text display for retrieved context
- Configurable chunk size, chunk overlap, temperature, and response length

## Tech Stack

- Python
- Streamlit
- LangChain
- FAISS
- Hugging Face Hub
- Sentence Transformers
- PyTorch
- pypdf

## Project Structure

```text
.
+-- chatbot_streamlit_combined.py   # Streamlit UI for embedding and chatbot pages
+-- falcon.py                       # Document loading, chunking, vector store, and RAG logic
+-- requirements.txt                # Python dependencies
+-- Document-pdfs/                  # Sample documents
+-- vector store/                   # Local FAISS vector stores
+-- devcontainer/                   # Optional development container settings
```

## Setup

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root if you want to use a Hugging Face API token:

```env
API_KEY=your_hugging_face_token_here
```

Do not commit the `.env` file to GitHub.

## Running the App

Start the Streamlit app:

```bash
streamlit run chatbot_streamlit_combined.py
```

Then open the local Streamlit URL shown in the terminal.

## How to Use

1. Open the **Document Embedding** page.
2. Upload PDF or text files.
3. Choose an existing vector store or create a new one.
4. Save the vector store.
5. Open the **RAG Chatbot** page.
6. Select a vector store and ask questions about the uploaded documents.

## Notes Before Publishing

Before uploading this project to GitHub:

- Remove private files, API keys, tokens, and personal data.
- Keep `.env` out of version control.
- Only include documents that you are allowed to share publicly.
- If any code or text was copied from another repository, follow that repository's license and add proper attribution.
- If this project was only inspired by similar public projects but implemented independently, no code attribution is usually required.

## License

No license has been selected yet. Add a license before publishing if you want others to reuse your code.
