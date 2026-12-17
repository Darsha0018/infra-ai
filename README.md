# INFRA AI – Intelligent Framework for Multimodal Retrieval and Analytics

An end-to-end **Multimodal Retrieval-Augmented Generation (RAG) System** that enables users to upload PDF documents and ask questions about their content, including text, tables, charts, diagrams, and other visual elements.

## Overview

Traditional document-based question-answering systems primarily focus on extracting text, often overlooking valuable information contained in tables, charts, and diagrams.

INFRA AI addresses this limitation through a multimodal RAG pipeline that processes different types of PDF content, converts extracted information into searchable representations, and generates context-grounded answers using Large Language Models.

## Key Features

- **Multimodal PDF Processing:** Extracts text, tables, charts, and diagrams from PDF documents.
- **Visual Content Understanding:** Uses vision-based processing to generate searchable descriptions of images and diagrams.
- **Document Embeddings:** Generates semantic embeddings using Sentence Transformers.
- **Vector Search:** Stores and retrieves relevant information using Pinecone.
- **RAG Pipeline:** Combines retrieved document context with LLM-based answer generation.
- **Context-Grounded Responses:** Generates answers based on retrieved document information.
- **Document Question Answering:** Allows users to ask natural-language questions about uploaded documents.

## System Architecture

1. **Document Upload:** Accepts PDF documents.
2. **Content Extraction:** Uses PyMuPDF to extract text, tables, and visual elements.
3. **Visual Understanding:** Processes charts and diagrams to generate descriptive text.
4. **Embedding Generation:** Converts extracted content into semantic embeddings using Sentence Transformers.
5. **Vector Storage:** Stores embeddings in Pinecone.
6. **Semantic Retrieval:** Retrieves relevant document information based on user queries.
7. **Answer Generation:** Uses Groq-powered LLMs through LangChain to generate context-aware responses.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| RAG Framework | LangChain |
| LLM Integration | Groq |
| Embeddings | Sentence Transformers |
| Vector Database | Pinecone |
| PDF Processing | PyMuPDF |
| AI Architecture | Multimodal RAG |
| Retrieval | Semantic Search |

## How It Works

**User Query → Document Retrieval → Context Construction → LLM Processing → Grounded Answer**

The system retrieves relevant information from both textual and visually derived document content before generating a response.

## Example Use Cases

- Extract insights from financial reports.
- Understand charts and diagrams in research papers.
- Retrieve specific information from technical documentation.
- Ask questions about tables in business reports.
- Summarize important information from lengthy PDF documents.

## Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/INFRA-AI.git
cd INFRA-AI
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file and configure the required API credentials and service settings for Groq and Pinecone.

Keep your API keys private. Never commit your `.env` file.

**5. Run the application**

Use the project's configured application entry point.

## Future Improvements

- Support for additional document formats.
- Improved multimodal retrieval.
- Advanced retrieval evaluation using Precision@K, Recall@K, MRR, and NDCG.
- Improved document chunking and contextual retrieval.
- Enhanced answer quality and response evaluation.

## Author

**Darshan Chavan**

B.E. Artificial Intelligence and Data Science

GitHub: [MY_GITHUB_PROFILE](https://github.com/Darsha0018)

---

*An AI-powered approach to intelligent document understanding and multimodal information retrieval.*
