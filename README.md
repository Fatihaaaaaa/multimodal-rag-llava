# Multi-Modal RAG with LLaVA and LangChain

This project implements a multi-modal Retrieval-Augmented Generation (RAG)
pipeline capable of processing text, tables, and images extracted from PDF
documents, using only free and open-source models.

The project was developed and executed on Google Colab.

## Overview

The pipeline extracts text, tables, and images from PDFs, summarizes each
modality, indexes the summaries in a vector database, and retrieves the
original content based on semantic queries.

## Technologies

- Python
- Google Colab
- LangChain
- Unstructured
- ChromaDB
- HuggingFace Sentence Transformers
- Groq (LLaMA 3.1)
- LLaVA (Vision-Language Model)

## Author

Fatiha Chaouche
