# Intelligent PDF RAG Assistant

An intelligent PDF Question-Answering assistant built using a **Retrieval-Augmented Generation (RAG)** pipeline. It extracts text from PDF documents, indexes it with **FAISS** and **HuggingFace BGE embeddings**, and uses **Google Gemini** (`google-genai`) to generate accurate, context-aware answers through an interactive **Gradio** web interface.

---

## Features

- **PDF Processing:** Loads and extracts text from uploaded PDF documents using `PyPDFLoader`.
- **Smart Chunking:** Splits large documents into overlapping, searchable chunks with `RecursiveCharacterTextSplitter`.
- **Semantic Vector Search:** Converts text chunks into dense embeddings via `HuggingFaceBgeEmbeddings` (`sentence-transformers`) and indexes them in `FAISS` for fast similarity retrieval.
- **Context-Aware AI Responses:** Uses the **Google GenAI SDK** (`google-genai`) to answer questions grounded strictly in the retrieved PDF context.
- **Secure API Key Handling:** Prompts for the Gemini API key securely at runtime using `getpass`.
- **Interactive Web UI:** Clean, easy-to-use browser interface powered by **Gradio**.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Framework** | LangChain (`langchain`, `langchain-community`, `langchain-text-splitters`) |
| **PDF Loader** | `pypdf` (`PyPDFLoader`) |
| **Embeddings** | `sentence-transformers` (`HuggingFaceBgeEmbeddings`) |
| **Vector Store** | `faiss-cpu` (`FAISS`) |
| **LLM** | Google Gemini (`google-genai`) |
| **UI** | `gradio` |

---

## Installation

Install the required dependencies (works in Google Colab, Jupyter Notebook, or local Python environments):

```bash
pip install -q langchain langchain-community langchain-text-splitters
pip install -q sentence-transformers faiss-cpu pypdf
pip install -q google-genai gradio
