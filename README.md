# 🩺 AI-Powered Medical Chatbot

An intelligent medical question-answering chatbot built using Retrieval-Augmented Generation (RAG). The application retrieves relevant information from medical reference books and generates natural-language responses using a Large Language Model (LLM).

The system uses LangChain, Pinecone, HuggingFace Embeddings, Groq and Flask to provide a conversational interface for exploring medical information.


## ✨ Features

- Medical Question Answering: Ask questions related to medical topics in natural language.
- Retrieval-Augmented Generation (RAG): Retrieves relevant information from a medical knowledge base before generating responses.
- Semantic Search: Uses HuggingFace sentence embeddings to find contextually relevant medical information.
- Vector Database: Stores and retrieves document embeddings using Pinecone.
- LLM Integration: Uses Groq-hosted language models to generate conversational responses.
- PDF Processing: Extracts and processes information from medical reference books.
- Conversational Interface: Provides a simple web-based chat interface using Flask.
- Context-Grounded Responses: Designed to answer using retrieved medical context and avoid unsupported claims.

---

## 🛠️ Tech Stack

| Technology            | Purpose                                      |
| --------------------- | -------------------------------------------- |
| Python                | Core programming language                    |
| LangChain             | LLM application development and RAG pipeline |
| HuggingFace           | Text embedding generation                    |
| Pinecone              | Vector database                              |
| Groq                  | LLM inference                                |
| Flask                 | Backend web framework                        |
| PyPDF                 | PDF document extraction                      |
| HTML, CSS, JavaScript | Frontend interface                           |
| Git & GitHub          | Version control                              |

---

## 🏗️ System Architecture

The application follows a Retrieval-Augmented Generation architecture.

```text
          Medical Reference Books (PDF)
                       |
                       v
                PDF Extraction
                       |
                       v
                 Text Splitting
                       |
                       v
             HuggingFace Embeddings
                       |
                       v
                Pinecone Database
                       |
              USER ASKS A QUESTION
                       |
                       v
              User Query Embedding
                       |
                       v
             Semantic Similarity Search
                       |
                       v
             Retrieve Relevant Chunks
                       |
                       v
                Prompt Template
                       |
                       v
                  Groq LLM
                       |
                       v
             Contextual Answer Generation
                       |
                       v
                Flask Chat Interface
```

### How It Works

1. Medical reference PDFs are loaded and their text is extracted.
2. Extracted text is divided into smaller, overlapping chunks.
3. HuggingFace generates vector embeddings for each chunk.
4. Embeddings and associated metadata are stored in Pinecone.
5. When a user asks a question, the query is converted into an embedding.
6. Pinecone retrieves the most relevant document chunks.
7. Retrieved context is passed to the LLM through a prompt template.
8. Groq generates a response, which is returned through the Flask application.

---

## 📁 Project Structure

```text
Medical-Chatbot/
│
├── data/
│   └── Medical_book.pdf
│
├── src/
│   ├── __init__.py
│   ├── helper.py
│   └── prompt.py
│
├── templates/
│   └── chat.html
│
├── .env
├── .gitignore
├── requirements.txt
├── setup.py
├── store_index.py
├── app.py
└── README.md
```

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

- Python 3.10 or later (use a version supported by your dependencies)
- Anaconda or Miniconda
- Git
- A Pinecone account
- A Groq API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Navigate to the project directory:

```bash
cd Medical-Chatbot
```

### Step 2: Create a Conda Environment

```bash
conda create -n medibot python=3.10 -y
conda activate medibot
```

### Step 3: Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory and add your API credentials:

```env
PINECONE_API_KEY=your_pinecone_api_key
GROQ_API_KEY=your_groq_api_key
```

- Get your Pinecone API key from [Pinecone](https://www.pinecone.io/).
- Get your Groq API key from [Groq Console](https://console.groq.com/).
- Never upload your `.env` file or expose API keys publicly.

### Step 5: Add Medical PDF Documents

Place your medical reference PDF files inside the `data/` directory.

```text
data/
    Medical_book.pdf
```

### Step 6: Create and Populate the Pinecone Index

Run the indexing script:

```bash
python store_index.py
```

### Step 7: Start the Flask Application

After successfully creating the vector index, run:

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:8080/
```

You can now interact with the Medical Chatbot.

---

## 🔑 Environment Variables

| Variable           | Description                          |
| ------------------ | ------------------------------------ |
| `PINECONE_API_KEY` | API key for Pinecone vector database |
| `GROQ_API_KEY`     | API key for Groq LLM inference       |
