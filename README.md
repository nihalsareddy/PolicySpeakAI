# PolicySpeakAI

**PolicySpeakAI** is a Vernacular Employee Training Bot designed to streamline employee onboarding and training by allowing organizations to upload company policy PDFs. The system intelligently processes, embeds, and serves these policies through an interactive AI chatbot. It supports vernacular translations, text-to-speech, and automated quiz generation to assess employee comprehension.

---

## 🚀 Features

- **Automated Policy Processing:** Upload any company policy PDF. The system extracts text, organizes it into structured modules, and embeds it into a vector database for semantic search.
- **Interactive AI Chat (RAG):** Employees can ask questions about the policies and get accurate, context-aware answers powered by a Retrieval-Augmented Generation (RAG) pipeline.
- **Vernacular Support:** Real-time translation of policies and chatbot responses to support diverse, multi-lingual workforces.
- **Text-to-Speech (TTS):** Listen to policy content and chatbot responses for better accessibility.
- **Quiz Generation & Progress Tracking:** Automatically generates quizzes based on the uploaded policies. Tracks employee progress and completion status.
- **Secure User Authentication:** JWT-based authentication system with secure password hashing for employee login and signup.

---

## 🛠️ Tech Stack

### **Backend**
- **Framework:** FastAPI (Python)
- **Database:** PostgreSQL (via SQLAlchemy)
- **Vector Store:** Milvus / Zilliz Cloud
- **AI & RAG:** LangChain, LangGraph
- **Embeddings & LLMs:** NVIDIA NIM (`llama-3.2-nv-embedqa-1b-v2`), OpenAI
- **PDF Processing:** PyMuPDF4LLM

### **Frontend**
- **Framework:** Next.js (React)
- **Styling:** Tailwind CSS

---

## ⚙️ Setup Instructions

### 1. Prerequisites
- Python 3.10+
- Node.js 18+
- PostgreSQL server running locally or in the cloud
- Zilliz Cloud (Milvus) account

### 2. Backend Setup
Navigate to the `Backend` directory:
```bash
cd Backend
```

Create and activate a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

Install the dependencies:
```bash
pip install -r ../requirements.txt
```

Set up your `.env` file in the `Backend` directory with the following variables:
```env
DATABASE_URL=postgresql://user:password@localhost/policyspeak
SECRET_KEY=your_jwt_secret_key
OPENAI_API_KEY=your_openai_key
ZILLIZ_CLOUD_URI=your_zilliz_cluster_uri
ZILLIZ_CLOUD_USERNAME=your_zilliz_user
ZILLIZ_CLOUD_PASSWORD=your_zilliz_password
ZILLIZ_CLOUD_API_KEY=your_zilliz_api_key
NVIDIA_API_KEY=your_nvidia_nim_key
SARVAM_API_KEY=your_sarvam_api_key
```

Run database migrations:
```bash
python migrate_db.py
```

Start the FastAPI server:
```bash
uvicorn main:app --reload --port 8000
```

### 3. Frontend Setup
Open a new terminal and navigate to the `frontend` directory:
```bash
cd frontend
```

Install the dependencies:
```bash
npm install
```

Set up the `.env.local` file (if necessary) to point to your backend:
```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Start the Next.js development server:
```bash
npm run dev
```

The frontend will be accessible at `http://localhost:3000`.

---

## 🤝 Contributing
Contributions are welcome! Please fork the repository and submit a pull request with your enhancements.

## 📝 License
This project is licensed under the MIT License.
