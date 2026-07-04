# GenAI Research Paper Assistant

An AI-powered Research Paper Assistant that combines **Semantic Search**, **Natural Language Processing (NLP)**, and **Retrieval-Augmented Generation (RAG)** to help users efficiently search, analyze, and understand research papers.

This project leverages modern AI techniques, including **Sentence Transformers**, **FAISS**, **KeyBERT**, **spaCy Named Entity Recognition (NER)**, and **Google Gemini**, to provide intelligent research assistance.

---

## Project Overview

Traditional keyword-based search systems often fail to retrieve semantically relevant research papers. This project addresses that limitation by using dense vector embeddings and semantic similarity search.

Users can search research papers using natural language queries, retrieve the most relevant documents, generate concise summaries, extract keywords and named entities, and ask questions about the retrieved papers using a Retrieval-Augmented Generation (RAG) pipeline powered by Google's Gemini model.

---

## Features

- Semantic Search using Sentence Transformers
- Fast Vector Similarity Search with FAISS
- Research Paper Recommendation
- Transformer-based Research Paper Summarization
- Keyword Extraction using KeyBERT
- Named Entity Recognition (NER) using spaCy
- AI-powered Question Answering using Google Gemini
- Retrieval-Augmented Generation (RAG)
- AI-generated Literature Review

---

## Project Workflow

```text
User Query
     │
     ▼
Sentence Transformer Embeddings
     │
     ▼
FAISS Semantic Search
     │
     ▼
Top Relevant Research Papers
     │
     ├───────────────┐
     │               │
     ▼               ▼
 Summarization    Keyword Extraction
     │               │
     ▼               ▼
 Named Entity Recognition (NER)
     │
     ▼
Google Gemini (RAG)
     │
     ▼
AI-generated Answers & Literature Review
```

---

## Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Development | Google Colab |
| NLP | spaCy, KeyBERT |
| Embeddings | Sentence Transformers |
| Vector Database | FAISS |
| Deep Learning | Hugging Face Transformers |
| Generative AI | Google Gemini API |
| Data Processing | Pandas, NumPy |

---

## Installation

Clone the repository

```bash
git clone https://github.com/krishnapp2004/genai-research-paper-assistant.git

cd genai-research-paper-assistant
```

Install the required dependencies

```bash
pip install sentence-transformers
pip install transformers
pip install faiss-cpu
pip install keybert
pip install spacy
pip install google-generativeai
pip install pandas
pip install numpy
```

Download the spaCy English model

```bash
python -m spacy download en_core_web_sm
```

---

## Gemini API Setup

Generate a Gemini API key from Google AI Studio:

https://aistudio.google.com/app/apikey

The notebook securely requests your API key at runtime using:

```python
from getpass import getpass

api_key = getpass("Enter your Gemini API Key: ")
```

Your API key is **never stored** in the notebook or repository.

---

## Repository Structure

```
genai-research-paper-assistant/
│
├── research_paper_ai.ipynb
├── README.md
└── requirements.txt (optional)
```

---

## Google Colab

Run the project directly in Google Colab:

https://colab.research.google.com/drive/1oMqyHuYQqOf8cWXDb-X_1eu1N9voeeiO

---

## GitHub Repository

https://github.com/krishnapp2004/genai-research-paper-assistant

---

## Future Enhancements

- Streamlit-based Web Application
- Interactive Chat Interface
- PDF Report Generation
- Citation Generation
- Research Gap Visualization
- Multi-document Question Answering
- Enhanced Recommendation System

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Semantic Search
- Vector Databases (FAISS)
- Sentence Embeddings
- Transformer Models
- Named Entity Recognition (NER)
- Retrieval-Augmented Generation (RAG)
- Large Language Models (Google Gemini)
- Research Paper Analysis using NLP

---

## Acknowledgements

This project was developed as part of my internship at **Coding Blocks School of Technology (CBSOT)**.

Special thanks to the mentors and instructors for providing guidance and an opportunity to explore modern AI and Natural Language Processing techniques.

---

## Author

P P Krishna

GitHub: https://github.com/krishnapp2004



---

## License

This project is intended for educational and research purposes.
