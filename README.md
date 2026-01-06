# 📚 University Information Chatbot

A conversational AI chatbot powered by LLaMA that answers frequently asked questions about university information using retrieval-augmented generation (RAG) with vector embeddings.

## Features

- **Conversational Interface**: Interactive chat interface built with Streamlit
- **RAG Pipeline**: Combines document retrieval with LLaMA language model for accurate answers
- **Vector Database**: Uses Chroma for efficient semantic search across FAQ documents
- **Conversation Memory**: Maintains chat history for contextual responses
- **HuggingFace Embeddings**: Advanced text embeddings for semantic understanding

## Tech Stack

- **LLM**: LLaMA 3.1 (8B) via Groq API
- **Embeddings**: HuggingFace Embeddings
- **Vector DB**: Chroma
- **Framework**: LangChain
- **UI**: Streamlit
- **Data Source**: CSV-based FAQ documents

## Prerequisites

- Python 3.8+
- Groq API key (free tier available at [console.groq.com](https://console.groq.com))
- Internet connection for downloading embeddings models

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Kakon5/chatbot_faq_llama.git
cd chatbot_faq_llama
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create a `.env` file in the project root and add your Groq API key:

```
GROQ_API_KEY="your_groq_api_key_here"
```

## Usage

### 1. Vectorize FAQ Data (First Time Only)

Before running the chatbot, you need to vectorize your FAQ documents:

```bash
python vectorized_data.py
```

This will:

- Load FAQ documents from `resource/FAQ_University.csv`
- Split documents into chunks for better retrieval
- Generate embeddings using HuggingFace
- Store vectors in the Chroma database

### 2. Run the Chatbot

Start the Streamlit application:

```bash
streamlit run main.py
```

The chatbot will open in your browser at `http://localhost:<<port>>`

## How It Works

1. **Document Vectorization** (`vectorized_data.py`):

   - Loads FAQ data from CSV files
   - Splits documents into manageable chunks (200 chars with 50-char overlap)
   - Generates embeddings using HuggingFace models
   - Stores in Chroma vector database for fast retrieval

2. **Query Processing** (`main.py`):
   - User submits a question through the Streamlit interface
   - Query is converted to embeddings
   - Chroma retrieves the most relevant FAQ documents
   - LLaMA processes the question with retrieved context
   - Response is displayed with chat history maintained

## Configuration

### Embedding Model

Currently uses the default HuggingFace embeddings. Can be customized by modifying the `HuggingFaceEmbeddings()` initialization in both scripts.

### LLM Parameters

- **Model**: `llama-3.1-8b-instant`
- **Temperature**: 0 (deterministic responses)
- **Chain Type**: stuff (combines all relevant docs into single prompt)

### Text Splitting

- **Chunk Size**: 200 characters
- **Overlap**: 50 characters

Adjust these values in `vectorized_data.py` for different retrieval behavior.

## FAQ Dataset Format

The `FAQ_University.csv` should contain columns for questions, answers, or relevant FAQ content. The CSV loader will automatically process the data.

## Troubleshooting

### Invalid API Key Error

- Verify your Groq API key is correctly set in `.env`
- Ensure the key is wrapped in quotes

### Embedding Model Download Issues

- First run may take time downloading HuggingFace models
- Ensure you have sufficient disk space
- Check internet connection

### Empty Responses

- Verify FAQ documents are properly vectorized
- Run `vectorized_data.py` again
- Check that `vector_db/` directory exists and contains data

## Dependencies

- langchain
- langchain-groq
- langchain-huggingface
- langchain-chroma
- langchain-community
- streamlit
- chromadb
- python-dotenv

## Future Enhancements

- Add support for multiple document formats (PDF, TXT, DOCX)
- Implement source citation in responses
- Add user feedback mechanism
- Support for multiple languages
- Performance optimization for large FAQ databases
