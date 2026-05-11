<div align="center">

  <img src="https://img.icons8.com/color/96/000000/shield.png" alt="ReliefSync Shield" width="100" height="100">

  # 🌍 ReliefSync AI

  <p align="center">
    <strong>AI-Powered Emergency Response & Volunteer Coordination Platform for NGOs</strong>
  </p>

  <p align="center">
    <img src="https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node" />
    <img src="https://img.shields.io/badge/MongoDB-Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
    <img src="https://img.shields.io/badge/AI_Powered-OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="AI" />
  </p>

  <h3>
    <a href="#-overview">Overview</a>
    <span> · </span>
    <a href="#-key-features">Features</a>
    <span> · </span>
    <a href="#-architecture">Architecture</a>
    <span> · </span>
    <a href="#-tech-stack">Tech Stack</a>
    <span> · </span>
    <a href="#-quick-start">Quick Start</a>
  </h3>
</div>

---

## 🌐 Live Deployments

- **Frontend (Vercel):** [https://relief-sync.vercel.app/](https://relief-sync.vercel.app/)
- **Backend API (Render):** Live on Render

---

## 📋 Overview

**ReliefSync AI** is a modern, full-stack platform designed to transform how NGOs manage crisis response and volunteer operations.

Built from the ground up, it harnesses the power of **Large Language Models (LLMs)** to instantly convert messy, unstructured field reports — whether plain text or complex PDFs — into clean, actionable emergency data. A custom **neural matching engine** then instantly identifies and deploys the best-fit volunteers based on proximity, expertise, and real-time availability — dramatically cutting down response times when every second counts.

---

## ✨ Key Features

### 🧠 AI-Driven Intelligence
- **Smart Report Parsing**: Upload raw field notes or PDF assessments. The system automatically extracts location, required skills, urgency level, and other critical details using the **OpenAI API** (with Gemini fallback support).
- **Intelligent Volunteer Matching**: A proprietary scoring algorithm pairs emergencies with the most qualified operatives in real time.

### 🛡️ Enterprise-Grade Security & Backend
- **JWT + RBAC Authentication**: Secure role-based access for NGO admins and field operatives. Passwords are hashed with `bcryptjs`.
- **Production-Ready API**: Fully RESTful Express backend with Mongoose, input validation, secure CORS, and Helmet protection.

### 💻 Mission Control Dashboard
- **SaaS-Grade UI**: Beautiful, light-themed interface built with React 19 + Tailwind CSS — optimized for clarity under pressure.
- **Real-Time Visibility**: Monitor live missions, incoming reports, volunteer networks, and global operations from one unified dashboard.

---

## 🏗 System Architecture

ReliefSync uses a clean monorepo architecture with completely separated frontend and backend services for easy scaling and maintenance.

<details>
<summary><b>📁 Click to view full project structure</b></summary>
<br/>

```text
ReliefSync-AI/
├── Backend/                    # Express + Node.js API
│   ├── src/
│   │   ├── controllers/        # Auth, Needs, Volunteers, Matching logic
│   │   ├── models/             # Mongoose schemas
│   │   ├── routes/             # REST API endpoints
│   │   ├── middleware/         # JWT auth + file uploads
│   │   └── utils/              # AI wrappers, PDF parsing
│   ├── uploads/                # Temporary PDF storage (gitignored)
│   ├── server.js
│   └── .env
│
├── Frontend/                   # React 19 + Vite
│   ├── src/
│   │   ├── api/                # Axios with JWT handling
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Dashboard, Reports, Volunteers, etc.
│   │   └── layouts/
│   ├── tailwind.config.js
│   └── .env
│
└── .gitignore
```
</details>

<br />

## 🛠 Tech Stack

<div align="center">
  
  | Frontend | Backend | AI & Utilities |
  | :--- | :--- | :--- |
  | **React 19** | **Node.js (v18+)** | **Google Generative AI** |
  | **Vite** | **Express.js (v5)** | **OpenAI API** |
  | **Tailwind CSS v3** | **MongoDB & Mongoose** | **PDF2JSON** |
  | **React Router v7** | **JWT Authentication** | **Nodemailer** |
  | **Lucide React Icons** | **Bcryptjs & Helmet** | **Multer** |

</div>

<br />

## 🚀 Getting Started

Follow these instructions to run the full stack locally.

### ⚙️ Prerequisites
- **Node.js** (v18 or higher recommended)
- **MongoDB** (Local instance or MongoDB Atlas URI)
- **API Keys** for OpenAI or Google Gemini

---

### 1️⃣ Backend Setup

Open your terminal and navigate to the backend directory:

```bash
cd Backend
npm install
```

Create a `.env` file in the `Backend` directory and add the following configuration:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/reliefsync
JWT_SECRET=your_super_secret_jwt_key
OPENAI_API_KEY=your_openai_api_key
# GEMINI_API_KEY=your_google_api_key
```

Start the backend development server:

```bash
npm run dev
```

---

### 2️⃣ Frontend Setup

Open a **new** terminal window and navigate to the frontend directory:

```bash
cd Frontend
npm install
```

Create a `.env` file in the `Frontend` directory:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Start the frontend client:

```bash
npm run dev
```

---

### 3️⃣ Access the Platform

Navigate to `http://localhost:5173` in your browser. Register a new NGO account to initialize the database and access the secure operations dashboard.

<br />


