# 🚀 AI Interview Coach

An AI-powered interview preparation platform that helps users practice technical interviews with real-time feedback, performance analytics, and smart learning tools.

---

## 🔥 Features

### 🧠 AI Interview System
- Generate interview questions (Easy / Medium / Hard)
- Submit answers and get AI-based evaluation
- Detailed feedback:
  - Score (out of 10)
  - Strengths
  - Weaknesses
  - Improved answer suggestions

---

### 🤖 AI Chatbot Helper
- Ask any concept (e.g., SQL JOIN, Machine Learning)
- Get instant explanations powered by AI

---

### 📊 Performance Analytics (Data Science Feature)
- Track scores across attempts
- Visualize progress using graphs
- Analyze improvement over time

---

### 🎤 Voice Input (Speech-to-Text)
- Speak your answer instead of typing
- Helps improve communication confidence

---

### ⏱ Interview Timer
- Simulates real interview pressure
- Countdown timer during answering

---

### 📄 PDF Report Generation
- Download detailed interview report
- Includes score, feedback, and suggestions

---

### 🌙 Dark Mode UI
- Clean and modern user interface
- Toggle between light and dark themes

---

### 📚 Revision Hub
- Quick revision of important topics
- Helpful for last-minute preparation

---

## 🛠 Tech Stack

### Frontend
- React.js
- CSS
- Chart.js (for analytics)

### Backend
- FastAPI (Python)

### AI Integration
- OpenAI API (for evaluation & chatbot)

---

## 📦 Installation

1. Clone the repository
git clone https://github.com/haavish008/ai-interview-coach.git
cd ai-interview-coach

2. Backend Setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload

3. Frontend Setup
cd frontend
npm install
npm start
