# 🧠 Hackathon II – Phase II  
## **Evolution of Todo: Full-Stack Web Application**

Phase II transforms the **Phase I console Todo app** into a **multi-user, full-stack web application** using **Spec-Driven Development** with Claude Code and Spec-Kit Plus.  

---

## 🎯 Phase II Goal ✅ 

Build a **persistent, web-based Todo application** with:

- User authentication  
- RESTful API endpoints  
- Responsive frontend interface  
- PostgreSQL database persistence  

💡 **Development Approach:**  
Agentic Dev Stack workflow: Write spec → Generate plan → Break into tasks → Implement via Claude Code.

---

## ✨ Features

### Basic Level Functionality
- ➕ Create tasks  
- 📋 View all tasks  
- ✏️ Update tasks  
- ❌ Delete tasks  
- ✅ Mark tasks complete/incomplete  

### Authentication
- User signup/signin via **Better Auth**  
- JWT tokens used to secure backend API  

---

## 🖥️ Technology Stack

| Layer       | Technology |
|------------|------------|
| Frontend   | Next.js 16+ (App Router), TypeScript, Tailwind CSS |
| Backend    | Python FastAPI |
| ORM        | SQLModel |
| Database   | Neon Serverless PostgreSQL |
| Auth       | Better Auth (JWT) |
| Spec-Driven| Claude Code + Spec-Kit Plus |

---

🎯 hackathon-todo/
├── .spec-kit/ # Spec-Kit config
├── specs/ # Feature, API, DB, UI specs
├── CLAUDE.md # Root instructions for Claude Code
├── frontend/ # Next.js app
│ └── CLAUDE.md # Frontend guidelines
├── backend/ # FastAPI server
│ └── CLAUDE.md # Backend guidelines
├── docker-compose.yml
└── README.md


## ▶️ How to Run

**Frontend:**  
```bash
cd frontend
npm install
npm run dev

**Backened**  

cd backend
uvicorn main:app --reload --port 8000
