# 🌐 Webpage-QA-GenAI

A Generative AI-powered application that allows users to ask questions about webpage content and receive relevant, context-aware answers using Retrieval-Augmented Generation (RAG).

## 📌 Overview

Webpage-QA-GenAI is an AI-based application that extracts content from a given webpage URL, processes the extracted information, and enables users to interact with the webpage through natural language questions.

Instead of manually reading lengthy webpages, users can simply provide a URL and ask questions. The application retrieves relevant information from the webpage and generates answers using a Large Language Model (LLM).

## 🎯 Objectives

- Extract textual content from webpages using their URLs.
- Process and split webpage content into manageable text chunks.
- Generate vector embeddings for semantic search.
- Store and retrieve relevant information using FAISS.
- Use Retrieval-Augmented Generation (RAG) to generate context-aware answers.
- Provide an easy way to interact with webpage content using natural language.

## ✨ Key Features

- **Webpage Content Extraction:** Extracts text content from user-provided webpage URLs.
- **Text Splitting:** Divides extracted content into smaller chunks for efficient processing.
- **Vector Embeddings:** Converts text chunks into numerical vector representations.
- **Semantic Search:** Retrieves relevant content based on the meaning of user queries.
- **RAG-Based Question Answering:** Generates answers using retrieved webpage information.
- **LLM Integration:** Uses Groq-powered language models for response generation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM application development and RAG pipeline |
| Groq | LLM inference and response generation |
| Hugging Face | Embedding models |
| FAISS | Vector storage and similarity search |
| Git & GitHub | Version control and project management |

## ⚙️ Application Workflow

1. User enters a webpage URL.
2. The application extracts the webpage content.
3. Extracted text is divided into smaller chunks.
4. Embeddings are generated for each chunk.
5. Embeddings are stored in the FAISS vector database.
6. User submits a natural language question.
7. FAISS retrieves the most relevant text chunks.
8. Retrieved context is passed to the Groq LLM through LangChain.
9. The LLM generates an answer based on the retrieved webpage content.

## 🏗️ Architecture

**Webpage URL → Content Extraction → Text Splitting → Embeddings → FAISS Vector Store → User Query → Similarity Search → Groq LLM → Generated Answer**

## 📂 Project Structure

```text
Webpage-QA-GenAI/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── src/
│   ├── webpage_loader.py
│   ├── text_splitter.py
│   ├── embeddings.py
│   ├── vector_store.py
│   └── qa_chain.py
│
└── screenshots/
```

*Note: Update this structure to match your actual project files.*

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/krishnavaditake-ux/SiteGPT.git 
```

### 2. Navigate to the Project Directory

```bash
cd Webpage-QA-GenAI
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from [Groq Console](https://console.groq.com/).

### 6. Run the Application

```bash
python app.py
```

*Update the run command if your application uses a different entry point.*

## 🔮 Future Improvements

- Support multiple webpage URLs simultaneously.
- Add conversational memory for follow-up questions.
- Improve retrieval accuracy using advanced retrieval techniques.
- Add source references and citations to generated answers.
- Develop an interactive and user-friendly interface.
- Support additional document formats such as PDF.

## 🔐 Security

- API keys and sensitive credentials are stored in environment variables.
- The `.env` file is excluded from version control.
- Users should never upload private API keys or credentials to GitHub.

## 👨‍💻 Author

**Krishna Ajay Waditake**

GitHub: https://github.com/krishnavaditake-ux

---

⭐ If you find this project useful, consider giving it a star!