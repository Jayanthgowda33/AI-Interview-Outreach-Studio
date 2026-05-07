# AI Interview Outreach Studio 🚀

AI-powered Resume Analyzer and Interview Outreach Platform built using FastAPI, React, LLMs, and ATS Scoring.

---

# 📌 Features

✅ Resume Upload & PDF Parsing  
✅ ATS Score Checker  
✅ AI-Powered Recruiter Email Generator  
✅ FastAPI Backend APIs  
✅ React + Vite Frontend  
✅ Resume Keyword Matching  
✅ Swagger API Documentation  
✅ Modern UI Dashboard  
✅ LLM Integration (Groq/OpenAI/Gemini Ready)

---

# 🛠️ Tech Stack

## Frontend
- React.js
- Vite
- Tailwind CSS
- Axios

## Backend
- FastAPI
- Python
- Uvicorn
- Pydantic

## AI/LLM
- Groq API
- Gemini API
- LangChain (Optional)

## PDF Processing
- pdfplumber

---

# 📂 Project Structure

```bash
AI-Interview-Outreach-Studio/
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── services/
│   │   └── App.jsx
│
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── ai/
│   │   ├── utils/
│   │   └── main.py
│
├── uploads/
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

# 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Interview-Outreach-Studio.git
```

```bash
cd AI-Interview-Outreach-Studio
```

---

# 2️⃣ Backend Setup

```bash
cd backend
```

## Create Virtual Environment

```bash
python -m venv venv
```

## Activate Environment

### Windows

```bash
venv\Scripts\activate
```

### Linux/Mac

```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Backend

```bash
uvicorn app.main:app --reload
```

Backend runs on:

```bash
http://127.0.0.1:8000
```

Swagger Docs:

```bash
http://127.0.0.1:8000/docs
```

---

# 3️⃣ Frontend Setup

Open new terminal:

```bash
cd frontend
```

Install packages:

```bash
npm install
```

Run frontend:

```bash
npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

# 📡 API Endpoints

## Resume Upload

```http
POST /upload-resume
```

Uploads PDF resume and extracts text.

---

## ATS Score Checker

```http
POST /ats-score
```

Checks resume against job description.

---

## AI Email Generator

```http
POST /generate-email
```

Generates recruiter outreach emails using AI.

---

# 🧠 Example ATS Request

```json
{
  "resume_text": "Python FastAPI React LangChain",
  "job_description": "Looking for AI Engineer with Python React"
}
```

---

# 📧 Example Email Generator Request

```json
{
  "name": "Jayanth",
  "role": "AI Engineer",
  "skills": "Python, FastAPI, React, LangChain"
}
```

---

# 🚀 Future Improvements

- JWT Authentication
- MongoDB/PostgreSQL Integration
- Resume Ranking System
- AI Interview Question Generator
- LinkedIn Outreach Automation
- Vector Database Integration
- RAG-based Resume Intelligence

---

# 📸 Screenshots

Add screenshots here after UI completion.

---

# 👨‍💻 Author

## Jayanth Gowda S K

- Python Developer
- Gen AI Engineer
- FastAPI & LLM Developer

---

# ⭐ Support

If you like this project:

⭐ Star the repository  
🍴 Fork the project  
🛠️ Contribute improvements

---

# 📜 License

MIT License
