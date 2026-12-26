# 🤖 AI-Powered PDF Chatbot Using RAG

An AI-powered PDF question-answering application built using Python, LangChain, Retrieval-Augmented Generation (RAG), Hugging Face Embeddings, FAISS Vector Database, and Ollama.

The application allows users to upload PDF documents and ask questions about their content. It retrieves relevant information from the uploaded documents and generates context-aware answers using a Large Language Model (LLM).

## 🚀 Features

- **PDF Upload:** Upload and process PDF documents.
- **Text Extraction:** Extract textual content from PDF files.
- **Text Chunking:** Split documents into smaller, manageable chunks.
- **Text Embeddings:** Convert text into numerical vector representations using Hugging Face embeddings.
- **Vector Database:** Store and search document embeddings using FAISS.
- **Semantic Search:** Retrieve relevant document content based on user questions.
- **AI-Powered Responses:** Generate answers using the Ollama language model.
- **Interactive Interface:** Ask questions through a Streamlit web application.
- **Source References:** Display relevant document sources for answers.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Streamlit | Interactive web interface |
| LangChain | RAG application framework |
| Hugging Face | Text embeddings |
| FAISS | Vector database and similarity search |
| Ollama | Local Large Language Model |
| PyPDF | PDF text extraction |

## 🏗️ Project Architecture

The application follows a Retrieval-Augmented Generation (RAG) workflow.

1. User uploads a PDF document.
2. PDF text is extracted using PyPDF.
3. Extracted text is divided into smaller chunks.
4. Hugging Face converts chunks into embeddings.
5. Embeddings are stored in the FAISS vector database.
6. User submits a question.
7. FAISS retrieves the most relevant document chunks.
8. Retrieved context is passed to the Ollama LLM.
9. The chatbot generates an answer based on the retrieved document content.

## 📁 Project Structure

```text
AI-Powered-PDF-Chatbot-Using-RAG/
│
├── app.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
│
├── sample_company_handbook.pdf
│
└── demo_questions_and_expected_behaviour.txt
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Powered-PDF-Chatbot-Using-RAG.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Powered-PDF-Chatbot-Using-RAG
```

### 3. Create a Virtual Environment

```bash
py -3.11 -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Install and Configure Ollama

Download Ollama:

https://ollama.com/download

Download the language model:

```bash
ollama pull llama3.2:3b
```

Make sure the Ollama service is running before starting the application.

### 6. Run the Application

```bash
streamlit run app.py
```

Open the local application URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## 💬 How to Use

1. Open the chatbot application.
2. Upload a PDF document.
3. Click the **Process PDFs** button.
4. Wait for the document processing to complete.
5. Enter your question in the chat interface.
6. Receive an AI-generated answer based on the uploaded PDF.

## 📊 Example Questions

After uploading the sample company handbook, try questions such as:

- What is the company's leave policy?
- What are the working hours?
- What is the employee attendance policy?
- What are the company holidays?

The chatbot retrieves relevant information from the PDF and generates answers using the RAG pipeline.

## 📦 Dependencies

The project uses the following Python libraries:

- streamlit
- langchain
- langchain-community
- langchain-huggingface
- langchain-ollama
- sentence-transformers
- faiss-cpu
- pypdf

Install all dependencies using:

```bash
pip install -r requirements.txt
```

## 🔮 Future Improvements

- Support multiple PDF uploads and document collections.
- Add conversation memory for multi-turn interactions.
- Implement advanced RAG techniques such as hybrid search and reranking.
- Add FastAPI backend integration.
- Add document-level access control.
- Implement RAG evaluation to measure retrieval and answer quality.
- Deploy the application using Docker and a cloud platform.

## 🎯 Learning Outcomes

Through this project, I explored:

- Retrieval-Augmented Generation (RAG).
- Large Language Model (LLM) integration.
- Semantic search and vector databases.
- Text extraction and document processing.
- Embedding generation and similarity search.
- Building interactive AI applications using Python.

## 👩‍💻 Author

**Aditi Sahu**

AI/ML | Python | Generative AI | Data Analytics

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
