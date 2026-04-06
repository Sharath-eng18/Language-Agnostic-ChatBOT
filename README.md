# 🎓 ConverseBOT: Language-Agnostic College Enquiry Chatbot

ConverseBOT is an AI-powered, retrieval-augmented generation (RAG) chatbot designed to automate and resolve repetitive college-related queries from students. Built as a college project, it significantly reduces the administrative burden on college staff while providing students with instant, 24/7 assistance.

To make it highly accessible, the bot supports **multilingual voice inputs** and seamlessly integrates as a floating widget over the college website (configured for JBREC by default).

---

## ✨ Features

- **🧠 Retrieval-Augmented Generation (RAG):** Uses your custom college data (PDFs/Text) to provide accurate, context-aware answers.
- **🌍 Multilingual Voice Input:** Integrated Web Speech API allows students to ask queries using their voice in multiple languages (English, Hindi, Spanish, French, Arabic, etc.).
- **💬 Conversational UI:** A modern, floating chatbot widget built with React that overlays smoothly on top of existing college websites.
- **⚡ Open-Source AI Stack:** Powered by HuggingFace models (`moonshotai/Kimi-K2-Instruct`) and sentence-transformers for high-quality, cost-effective inference.
- **🗂️ Vector Search:** Uses Pinecone Vector Database for fast similarity search across college documents.

---

## 🛠️ Tech Stack

**Frontend:**
- React.js (Vite)
- Web Speech API (for multilingual Speech-to-Text)
- Custom CSS

**Backend:**
- Python & Flask
- LangChain (Framework for LLM orchestration)
- Pinecone (Vector Store)
- Hugging Face Hub API (LLM & Embeddings)
- PyPDF (Document Parsing)

---

## 🚀 Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

- **Node.js** (v14 or higher)
- **Python** (v3.8 or higher)
- **API Keys:** You will need free API keys from [Hugging Face](https://huggingface.co/) and [Pinecone](https://www.pinecone.io/).

---

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the `backend/` directory and add your API keys:
   ```env
   HUGGINGFACEHUB_API_TOKEN=your_huggingface_api_token_here
   PINECONE_INDEX_NAME=your_pinecone_index_name_here
   ```

5. **Feed Data to the Bot:**
   - Create a folder named `data/` inside the `backend/` directory.
   - Place your college's information documents (PDFs) inside `backend/data/`.
   - Run the script to generate embeddings and populate your Pinecone vector database:
     ```bash
     python build_vector_store.py
     ```

6. Start the Flask server:
   ```bash
   python app.py
   ```
   > The backend will start running on `http://localhost:5000`.

---

### 2. Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install the Node dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```

4. Open your browser and go to the local URL provided by Vite (usually `http://localhost:5173`). You will see your college website running in an iframe with the ConverseBOT widget floating in the bottom right corner!

---

## 📂 Project Structure

```text
Language-Agnostic-ChatBOT/
├── backend/
│   ├── app.py                  # Main Flask API and LangChain RAG pipeline
│   ├── build_vector_store.py   # Script to chunk PDFs and build Pinecone index
│   ├── requirements.txt        # Python dependencies
│   └── data/                   # Directory to store your college PDFs
│
├── frontend/
│   ├── index.html              # Entry point
│   ├── package.json            # Node dependencies
│   ├── vite.config.js          # Vite configuration
│   └── src/
│       ├── App.jsx             # Main component holding the website iframe & widget
│       ├── components/
│       │   ├── ChatBot.jsx     # Main chat interface logic
│       │   ├── ChatInput.jsx   # Input field with Voice Recognition logic
│       │   ├── ChatMessage.jsx # Message UI component
│       │   └── ChatWidget.jsx  # Floating Action Button (FAB) logic
│       └── styles/             # Modular CSS files for components
│
└── .gitignore
```

---

## 🎙️ How the Multilingual Voice Works

The application uses the browser's native `SpeechRecognition` API (Web Speech API). Students can click the globe icon in the chat input to select their spoken language. When they press the microphone button, the bot transcribes their native language into text and queries the RAG backend to provide an answer.

---

## 📝 License

This project was built for academic purposes. Feel free to fork, modify, and use it for your own institution.
