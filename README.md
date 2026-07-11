# 🚀 Resume Analyzer & Interview Strategy Generator

An AI-powered MERN stack web application that analyzes resumes, evaluates ATS compatibility, identifies skill gaps, and generates personalized interview preparation strategies using the **Google Gemini API**.

---

## 📌 Features

- 📄 Upload and analyze resumes (PDF)
- 🤖 AI-powered resume evaluation using Gemini API
- 📊 ATS compatibility score generation
- 🎯 Skill gap identification and improvement suggestions
- 💼 Personalized interview strategy and preparation roadmap
- ❓ Technical and behavioral interview question generation
- 📑 Downloadable AI-generated reports
- 🔐 Secure JWT Authentication & Role-Based Authorization
- 📱 Responsive and modern React dashboard

---

## 🛠️ Tech Stack

### Frontend
- React.js
- React Router
- Tailwind CSS
- Axios

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### AI Integration
- Google Gemini API

### Authentication
- JWT Authentication
- Role-Based Authorization

### Other Tools
- Multer
- PDF Parser
- Cloudinary (if used)
- Google Stitch (UI Design)
- Git & GitHub

---

## 🏗️ Architecture

The frontend follows a layered architecture for improved scalability and maintainability.

```
Client (React)
      │
      ▼
REST API (Express.js)
      │
      ▼
Business Logic
      │
      ├── Gemini API
      │
      ▼
MongoDB Database
```

---

## 📂 Project Structure

```
Resume-Analyzer/
│
├── client/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── services/
│
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── services/
│   └── utils/
│
└── README.md
```

---

### Install Dependencies

Backend

```bash
cd server
npm install
```

Frontend

```bash
cd client
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file inside the server folder.

```env
PORT=5000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key

GEMINI_API_KEY=your_gemini_api_key
```

---

## ▶️ Run the Project

Backend

```bash
npm run dev
```

Frontend

```bash
npm run dev
```

---

## 📸 Screenshots

### Dashboard

![Dashboard](assets/home.png)

### Resume Analysis

![Roadmap](assets/Roadmap.png)

### AI Report

![Technical](assets/TechnicalQuestions.png)

---

## 🎯 Future Improvements

- Resume comparison
- Multiple resume templates
- Company-specific ATS optimization
- Job description matching
- Interview performance analytics
- Export reports as PDF

---

## 👨‍💻 Author

**Pratyush Raghuvanshi**

- LinkedIn: https://linkedin.com/in/raghuvPratyush
- GitHub: https://github.com/pratyushraghuv

---

## ⭐ If you found this project helpful, consider giving it a Star.