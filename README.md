# AstraDB RAG Application

## Overview

In this assignment, I implemented a Retrieval Augmented Generation (RAG) system using AstraDB and LangChain. The goal of the project was to build a question-answering application that retrieves information from a PDF document and generates grounded responses using a local language model.

The system follows a complete GenAI workflow including document loading, text chunking, embedding generation, vector storage, retrieval, and answer generation.

---

## Technologies Used

- Python
- LangChain
- AstraDB (DataStax Vector Database)
- HuggingFace Transformers
- FLAN-T5 (Local LLM)
- Streamlit concepts (session understanding)
- Vector Embeddings

---

## Project Pipeline

PDF Document  
→ Text Splitting  
→ Embedding Generation  
→ AstraDB Vector Storage  
→ Retriever  
→ Local LLM  
→ Generated Answer

---

## Features Implemented

- Connected LangChain with AstraDB vector database
- Stored document embeddings in cloud database
- Built a Retrieval Augmented Generation pipeline
- Generated grounded answers from document context
- Handled out-of-context questions safely
- Used a local LLM instead of external APIs

---

## Challenges I Faced

While implementing this project, I faced several practical challenges:

- Understanding AstraDB connection setup and authentication initially took time.
- Managing token limits was difficult because large context chunks caused model failures.
- I encountered multiple compatibility issues between LangChain and Transformers versions.
- AstraDB sometimes went into idle mode, which caused request timeout errors during testing.
- Running a local model on CPU required optimization to avoid long response times.

Solving these issues helped me better understand real-world challenges involved in deploying GenAI systems.

---

## Key Learnings

Through this assignment, I learned how production-style RAG systems work and why vector databases are important for scalable AI applications. I also understood how retrieval grounding improves answer reliability and reduces hallucination.

---

## How to Run

1. Create Python virtual environment (Python 3.11 recommended)
2. Install dependencies:

   pip install -r requirements.txt

3. Add your AstraDB credentials:

   ASTRA_DB_APPLICATION_TOKEN  
   ASTRA_DB_API_ENDPOINT  
   ASTRA_DB_ID

4. Run the notebook:

   AstraDB_RAG.ipynb

---

## Submission Notes

Sensitive credentials were removed before submission and replaced with placeholders for security reasons.