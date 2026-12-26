# RAG assistant with LangChain (study project)

A notebook that builds a question-answering assistant over a set of PDFs, following a RAG course. I use it to practice the pieces of a RAG pipeline before building a larger one.

## What the notebook does

1. Loads PDFs from `documentos_curso/` and splits them into chunks (1500 characters, 200 overlap).
2. Embeds the chunks with Google's embedding model and stores them in Chroma.
3. Combines lexical search (BM25) and vector search in an ensemble retriever.
4. Answers with Gemini 2.0 Flash in a conversational chain that keeps chat history.
5. Has a starting point for evaluation with RAGAS (faithfulness, answer relevancy, context recall and precision).

## Run it

```bash
python -m venv .venv && source .venv/bin/activate
pip install langchain langchain-community langchain-google-genai chromadb rank_bm25 pypdf python-dotenv ragas datasets
cp .env.example .env   # then fill in your own GOOGLE_API_KEY
jupyter notebook RAG_assistant.ipynb
```

## Limits

- It is a learning notebook, not a service: no API, no tests, no saved evaluation results.
- The source PDFs are course material and are not mine to redistribute.
