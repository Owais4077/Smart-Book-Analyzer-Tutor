# AI Book Summary + Explanation Tutor

This project aims to build an AI system that can:
1. Summarize entire books from PDF documents.
2. Provide chapter-wise insights.
3. Explain complex concepts in simple terms.
4. Generate quizzes (Multiple Choice Questions + short questions).
5. Support conversational interaction over the uploaded book.

## Tech Stack
- **Python**
- **LangChain**: For building the AI application.
- **FAISS / ChromaDB**: Vector database for storing embeddings.
- **HuggingFace Embeddings or OpenAI Embeddings**: For creating text embeddings.
- **RAG Pipeline**: Retrieval-Augmented Generation for conversational capabilities.
- **Streamlit**: For the user interface.
- **PyPDF2 / PDFMiner**: For extracting text from PDF documents.
- **python-dotenv**: For managing environment variables.

## Getting Started

### 1. Create Project Folder and Virtual Environment
```bash
mkdir ai-book-tutor
cd ai-book-tutor
python -m venv venv
.\venv\Scripts\activate # On Windows
source venv/bin/activate # On macOS/Linux
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```
The `requirements.txt` file will be generated automatically after the initial setup.

### 3. Set up Environment Variables
Create a `.env` file in the root directory of the project and add your API keys:
```
OPENAI_API_KEY="your_openai_api_key"
# or
HUGGINGFACE_API_TOKEN="your_huggingface_api_token"
```

### 4. Run the Streamlit App
```bash
streamlit run app.py
```

## Features
- **Book Summary**: Get a concise summary of the entire book.
- **Chapter Insights**: Understand key takeaways from each chapter.
- **Concept Explanation**: Simplify difficult concepts for better understanding.
- **Auto Quiz Generator**: Test your knowledge with automatically generated MCQs and short questions.
- **Chat with the Book**: Interact with the AI to ask questions about the book content.
