# 🎓 ITM University – Academic AI Intelligence Portal

An AI-oriented academic information portal designed to bring university academic resources, policies, student data interfaces, and intelligent assistance concepts together in one centralized platform.

## 📌 Overview

The **Academic AI Intelligence Portal** is a web-based project designed to simplify how students access and explore academic information.

Students often need to search across different sources for university policies, academic rules, and student-related information. This project aims to provide a centralized platform with multiple academic modules to make information access easier and more organized.

## 🎯 Problem Statement

Academic information is often distributed across multiple documents, notices, and university systems. Finding relevant information can be time-consuming.

This project proposes a centralized academic portal that brings different academic functionalities together in one interface.

## ✨ Key Modules

### 1. AI Academic Assistant
- Chat-based academic assistance interface.
- Allows students to enter academic queries.
- Demonstrates an assistant-style response workflow.

### 2. Ordinance & Policy Knowledge Base
- Search and filter interface for academic policies.
- Demonstrates document-based information organization.
- Includes BM25 and Dense Vector Search concepts.

### 3. ERP & SQL Studio
- Student-related sample data interface.
- SQL query display and data filtering concepts.
- Demonstrates structured academic data access.

### 4. RAG Analytics
- Visual representation of a Retrieval-Augmented Generation (RAG) architecture.
- Demonstrates retrieval-related concepts and analytics.
- Provides a foundation for future AI integration.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| TypeScript | Type-safe application development |
| Vite | Development server and build tool |
| Tailwind CSS | Styling and responsive UI |
| Lucide React | Icons |
| Recharts | Data visualization |
| TanStack React Query | Data fetching setup |
| Wouter | Client-side routing |
| Radix UI | UI components |

## 🏗️ Project Architecture

```text
Student / User
      |
      v
React + TypeScript Frontend
      |
      v
Academic AI Intelligence Portal
      |
      |-- AI Academic Assistant
      |
      |-- Ordinance & Policy Knowledge Base
      |
      |-- ERP & SQL Studio
      |
      |-- RAG Analytics
      |
      v
Sample Data & Demonstration Workflows
```

## ⚙️ Installation & Setup

### Prerequisites
- Node.js
- npm or pnpm
- Git

### Step 1: Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Navigate to the project folder

```bash
cd academic-ai-portal
```

### Step 3: Install dependencies

If using npm:

```bash
npm install
```

If using pnpm:

```bash
pnpm install
```

### Step 4: Start the development server

```bash
npm run dev
```

Or, if using pnpm:

```bash
pnpm dev
```

Open the local URL shown in your terminal to view the application.

## 🚀 Future Enhancements

- Integration of a real LLM-based academic assistant.
- Backend development using Python and FastAPI.
- RAG pipeline for university document-based question answering.
- PDF document processing and text extraction.
- Embeddings and vector search using FAISS.
- PostgreSQL database integration.
- Student authentication and role-based access.
- Academic performance analytics.
- Cloud deployment.

## 📚 Learning Outcomes

Through this project, the following concepts are explored:

- React and TypeScript application development.
- Component-based frontend architecture.
- Academic information management.
- Search and information retrieval concepts.
- SQL and structured data access.
- Retrieval-Augmented Generation (RAG) architecture.
- Data visualization.

## 📌 Current Implementation Status

This repository currently contains a frontend prototype with demonstration workflows and sample data.

The chatbot responses, policy search concepts, SQL interface, and RAG analytics are not yet connected to a production AI backend or live university database.

Real LLM integration, document retrieval, database execution, authentication, and backend services are planned future enhancements.

## 👩‍💻 Author

**Diksha Shakya**

B.Tech – Computer Science & Engineering  
ITM University, Gwalior

---

⭐ If you find this project interesting, feel free to explore the repository!
