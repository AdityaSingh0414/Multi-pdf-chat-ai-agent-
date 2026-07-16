# Multi-PDF Chat Agent 📚🤖

A Streamlit-based web application that allows you to upload multiple PDF documents and ask questions about their contents. The app utilizes LangChain, FAISS (vector database), and Google Gemini (LLM and Embeddings) to retrieve precise answers based on the context of your uploaded files.

## Features
- **Multiple PDF Uploads**: Upload one or multiple PDFs at once.
- **Smart Text Chunking**: Extracts text and splits it into optimal chunks to maintain context continuity.
- **Semantic Search**: Uses Google Gemini Embeddings and FAISS local vector database to find the most relevant sections of your documents.
- **Context-Aware QA**: Leverages Gemini 2.5 Flash to generate accurate answers directly from the PDF context.
- **Robust Error Handling**: Automatically handles empty pages or reading errors without crashing the application.

## Prerequisites
- Python 3.9+
- A Google Gemini API Key (from [Google AI Studio](https://aistudio.google.com/))

## Installation

1. **Clone the repository** (or navigate to the project directory).
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Configure the API Key**:
   Create a `.env` file in the root directory and add your Google API key:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   ```

## How to Run

Start the Streamlit application:
```bash
streamlit run chatapp.py
```

## How to Use
1. Open the local URL (usually `http://localhost:8501`) in your browser.
2. In the sidebar, upload your PDF files.
3. Click the **Submit & Process** button to extract text and generate the vector embeddings database.
4. Type your question in the main text box and press Enter. The chatbot will answer based only on the uploaded documents.
