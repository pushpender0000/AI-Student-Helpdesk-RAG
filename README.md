# AI Student Helpdesk Assistant

## Overview
A Retrieval-Augmented Generation (RAG) assistant that answers
student questions using a fictional student handbook PDF.

## Features
- PDF text extraction using pypdf
- Character-based overlapping chunking
- Zero-shot and few-shot classification
- Keyword-based retrieval
- Grounded prompt generation
- LangChain pipeline using LCEL
- HTTP 429 retry with exponential backoff
- Evaluation using six test questions

## Technology Stack
- Python
- Google Colab
- LangChain Core
- pypdf
- Requests
- Groq API
- GPT-OSS 20B

## Architecture

PDF → Text Extraction → Chunking → Keyword Retrieval
→ PromptTemplate → RunnableLambda → LLM → StrOutputParser
→ Answer Evaluation

## How to Run
1. Open the notebook in Google Colab.
2. Create a free Groq API key.
3. Add GROQ_API_KEY to Colab Secrets.
4. Upload student_handbook.pdf.
5. Run all cells sequentially.

## API Provider
Groq's free-tier API is used instead of DeepSeek to avoid
API charges. The original RAG workflow remains unchanged.

## Security
The API key is stored securely in Colab Secrets and is not
embedded in the source code.

## Author
Pushpender Singh
