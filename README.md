# RAG Chatbot using LangChain + Groq

## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) chatbot capable of answering questions from PDF documents.

## Features

- PDF Loader
- Recursive Character Text Splitter
- HuggingFace Embeddings
- FAISS Vector Database
- Similarity Search
- Prompt Engineering
- Groq Llama 3.3 LLM

## Tech Stack

- Python
- LangChain
- Groq
- FAISS
- HuggingFace
- Google Colab

## Architecture

PDF
↓
Document Loader
↓
Chunking
↓
Embeddings
↓
FAISS
↓
Retriever
↓
Prompt
↓
Groq
↓
Answer

## Installation

```bash
pip install -r requirements.txt
```

## Run

Open the notebook and execute all cells.
