
# Granite Docling RAG

A Retrieval-Augmented Generation (RAG) pipeline that allows you to **chat with your documents** using IBM's **Granite** large language model and **Docling** for document parsing.

## 📌 Overview

This project reads and processes documents (PDF, DOCX, TXT, etc.), stores them in a searchable form using embeddings, and allows you to ask natural language questions about their content. The answers are generated using Granite and are **grounded in your document's actual content**.

## 🚀 Features
- 📄 **Document Parsing** with Docling (PDF, DOCX, TXT)
- 🔍 **Semantic Search** over document chunks
- 🧠 **Granite LLM** for natural language answers
- 🗂 **Vector Database** for fast retrieval
- 📝 **Jupyter Notebook** workflow

## 🛠 Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/granite-docling-rag.git
cd granite-docling-rag
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Make sure you have access to the **Granite API** and your API keys are set in environment variables.

## 📂 Usage

1. Place your documents in the `data/` folder.
2. Open the Jupyter Notebook:
```bash
jupyter notebook Granite_Docling_RAG.ipynb
```
3. Run the notebook cells to:
   - Load and parse documents with **Docling**
   - Create embeddings and store them in a vector database
   - Ask questions and get answers using **Granite**

## ⚙️ Workflow

1. **Document Ingestion** → Docling extracts clean text from documents.
2. **Text Chunking** → Large text is split into manageable segments.
3. **Embedding Creation** → Chunks are converted to numerical vectors.
4. **Vector Indexing** → Vectors are stored for fast similarity search.
5. **Query Processing** → Your question is embedded and matched with document chunks.
6. **LLM Generation** → Granite generates an answer using retrieved chunks as context.

## 📌 Example

**Question:**
```
What are the main points discussed in Chapter 3?
```

**Answer:**
```
Chapter 3 discusses the importance of X, the methodology for Y, and the results of Z. It emphasizes...
```

## 📜 License
MIT License. See `LICENSE` file for details.
