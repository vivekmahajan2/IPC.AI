# IPC.ai — Indian Legal Intelligence Platform

An intelligent, full-stack Indian Legal AI platform built for Advocates, Law Students, Police Officers, and Litigants. Fully aligned with India's criminal reforms: **Bharatiya Nyaya Sanhita (BNS, 2023)**, **Bharatiya Nagarik Suraksha Sanhita (BNSS, 2023)**, **Bharatiya Sakshya Adhiniyam (BSA, 2023)**, and legacy **IPC/CrPC/IEA** cross-mappings.

---

## 🏛️ System Architecture

```
IPC.ai
│
├── 🏠 Home Dashboard
│
├── 🤖 AI Legal Assistant (Conversational RAG with BNS/BNSS citations)
│
├── 🔍 Legal Search & Section Converter
│   ├── BNS (Criminal offences & community service)
│   ├── BNSS (e-FIR, zero FIR, undertrial bail 479, videography)
│   ├── BSA (Electronic record evidence & 63 certificate)
│   └── Instant Legacy IPC ↔ BNS Converter
│
├── 📄 PDF Generator (ReportLab Backend Engine)
│   ├── FIR Drafts / e-FIR Applications
│   ├── Legal Notices (Recovery / Cheque bounce / Contract breach)
│   ├── Private Magistrate Complaints
│   ├── Sworn Affidavits & Verification Blocks
│   └── Bail Applications (Anticipatory 482 / Regular 480)
│
├── 📑 Document Review System (PyMuPDF + RAG)
│   ├── Text Extraction & Chunking
│   ├── Risk Level Score (Low / Medium / High)
│   ├── Unilateral termination & indemnity breach detection
│   ├── Contradiction & Missing clause analysis
│   └── Actionable Legal Recommendations
│
├── 🕘 History (Consultations, Generated PDFs & Review Audits)
│
├── 👤 Profile & Analytics
│
└── 📞 Contact Us (`POST /api/contact`)
```

---

## ⚡ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18 + Vite + Lucide Icons + Responsive Glassmorphic Legal Theme |
| **Backend** | FastAPI (Python 3.12 async) |
| **Database** | SQLAlchemy Async (SQLite for zero-setup local dev / PostgreSQL Neon compatible) |
| **PDF Generation** | ReportLab (Court-formatted numbered canvas & legal typography) |
| **Document Review** | PyMuPDF (fitz extraction) + Legal RAG Risk Analyzer |
| **AI Orchestration**| Gemini API / OpenAI API / Built-in Statutory Intelligence Engine |
| **Authentication**| OAuth2 JWT + Password Hashing |

---

## 🚀 Quick Start Guide

### 1. Start the FastAPI Backend
```bash
cd backend
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```
- API Documentation (Swagger UI): `http://127.0.0.1:8000/docs`
- Redoc: `http://127.0.0.1:8000/redoc`

### 2. Start the React Frontend
```bash
cd frontend
npm run dev
```
- Web Application: `http://localhost:5173`

---

## 🧪 Verification & Testing

To run the full end-to-end test suite testing database setup, RAG retrieval, IPC converter, chat engine, PDF generator, and PyMuPDF document review:

```bash
cd backend
python verify_system.py
```
# IPC.AI
