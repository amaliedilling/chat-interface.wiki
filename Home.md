# 🚀 Chat Interface Documentation

This document provides an overview of the **Chat Interface** system, covering its architecture, setup, file structure, and future development plans.

# 📖 INTRODUCTION

This document outlines the development of a user interface for a modular system that supports multiple contexts, starting with the **AAU Concierge** and the **Abundant Feedback Model (AFM)**. The goal is to deliver a **unified, seamless user interface (UI)** where users can interact through a chat-based system.  

In addition to the interface, this document includes considerations for the system’s **modular architecture** and **back-end processes**.  

---

## ⚙️ MODULAR SYSTEM: USE CASES AND FUNCTIONS

This **web-based chat interface** is designed to support different use cases by utilizing **modular functionalities**. Below is a description of how the **end product ideally should work**.  

Upon first access, users must **log in via SSO**, accept **terms and conditions**, and **consent to data collection**. Once authenticated, users can **interact with the chat interface**, submit queries, and receive **AI-generated responses**.  

### **Main Objectives of the System**
- Provide a **unified, user-friendly chat interface** with modular features for diverse use cases.  
- Enable **secure logging** of all queries, responses, and user evaluations for system improvement.  
- Ensure **GDPR compliance** by obtaining **user consent** for data collection and system usage.  

The system provides **distinct functionalities** for different projects but is designed to be **modular**, allowing for **expansion and hybridization** as future use cases are added.  

---

## **🎓 AAU CONCIERGE**
- The **AAU Concierge** is a chatbot designed to assist **students and staff at AAU**.  
- It **integrates with Moodle** to provide tailored responses based on user-specific context (e.g., **courses, rank, department**).  
- Users **can evaluate responses**, but this is **not mandatory** for continued interaction.  
- The focus is on providing **quick access to Moodle-related information** based on individual user data (e.g., courses, departments).  

---

## **📝 ABUNDANT FEEDBACK MODEL (AFM)**
- The **AFM system** focuses on providing **detailed evaluation** for student assignments, based on expert feedback.  
- Users are **required** to submit **mandatory evaluations** of the AI-generated responses **before proceeding** with additional queries.  
- This **improves the system’s learning capabilities** and ensures that the model continuously enhances its accuracy.  
- The main goal is to **deliver detailed feedback** on student work to foster **learning and improvement**.  



Check out the full documentation for full list of requirements.
---

## 📂 File Structure

### 🛠️ Root Directory
- **`docker-compose.yml`** → Defines the containers for frontend, backend, and vLLM.
- **`install_dependencies.sh`** → Installs vLLM and dependencies on the server.
- **`.env`** → Stores environment variables, including the Hugging Face Hub token.

---

### 🖥️ Backend (`/backend`)
Handles API routes, scripts, and services.

- 📂 `routes/` → Defines API endpoints.
- 📂 `scripts/` → Backend-related scripts.
- 📂 `services/` → Manages API communication and backend logic.

---

### 💻 Frontend (`/frontend`)

#### **• Public**
- 📂 `assets/` → Stores static files (e.g., images, icons).

#### **• Src**
- 📂 `app/`  
  - **`layout.jsx`** → Determines the overall layout of the web app, combining the **HeaderProvider** (from contexts) and the **Frame** (from layouts).
  - **Subfolders**:  
    Each subfolder represents a **new route**, and each contains a file named **`page.jsx`**, which serves as the main page for that route.
    - 📂 `chat/` → Main chat page (`page.jsx`).
    - 📂 `demographics/` → User demographics page (`page.jsx`).
    - 📂 `landing/` → Landing page (`page.jsx`).

- 📂 `components/`  
  - This folder contains all the **different reusable components** that make up the pages, such as buttons, message bubbles, etc.

- 📂 `layouts/`  
  - Contains **one file: `Frame.jsx`**.
  - Since the website is designed as a **“window within a window,”** this layout frames all the content of the page within a smaller window.
  - This file also **manages content that remains consistent across all pages**.

- 📂 `services/`  
  - **`chatService.js`** → Handles **sending requests to vLLM and receiving responses**.

- 📂 `styles/`  
  - **`global.css`** → Imports **Tailwind styles and fonts** for global use.

---

### ⚙️ Configuration & Utilities
- **`tailwind.config.js`** → Defines styles for the project, including **colors and typography**.
- **`interfaceConfig.js`** → Handles **modular functionality** for different use cases (e.g., defining titles, evaluation modes).
- **`.env`** → Stores **URLs** referring to other parts of the project for modular access.

---

## 🔍 System Architecture & Deployment
The system consists of **frontend, backend, vLLM API, and a database** (to be implemented).  

- **Frontend (Next.js)** → Sends user queries to the backend and handles UI interactions.
- **Backend (Express.js)** → Processes requests, interacts with the vLLM API, and will manage the database once integrated.
- **vLLM API** → Handles AI model inference and generates responses.
- **Database (Planned)** → Will store user data, chat logs, and evaluations.

All components are **containerized using Docker** and deployed on an **Ubuntu server**.

---

## 📌 Future Work

The next stage of development should focus on **backend integration and database implementation**, as these components are critical for enabling **secure data storage, user authentication, and session management**. 

Currently, while the frontend is functional, the system **lacks the ability to store chat history, manage authentication, and securely handle user data**. To enhance system **scalability, security, and compliance**, future work should prioritize **backend and database integration**, **robust error handling mechanisms**, and **performance optimization**.

---

### 🔧 Unimplemented Features

| **Feature Area**         | **Description**                                                    | **Requirement References** |
|-------------------------|----------------------------------------------------------------|---------------------------|
| **Backend & Database**  | Implement **database storage** for chat logs, user authentication, and consent tracking. | FR-09, FR-10, FR-15, FR-23, FR-25, FR-36, FR-37 |
| **User Authentication & Session Management** | Integrate **Single Sign-On (SSO)** and session management to improve security and compliance. | FR-01, FR-04, FR-05, NFR-06 |
| **Chat Features & Storage** | Enable **chat history, file uploads, and secure retrieval** of past interactions. | FR-18, FR-35, FR-36 |
| **Evaluation & Feedback Mechanisms** | Store and analyze **AI response evaluations** for future improvement. | FR-30, FR-33 |
| **Security & Compliance** | Ensure **GDPR compliance** by implementing data deletion policies and encryption. | FR-40, FR-41, NFR-04, NFR-09, NFR-12 |
| **Performance & Optimization** | Conduct **performance testing, implement failover mechanisms, and optimize system scaling**. | NFR-08, NFR-13, NFR-16 |
| **Scalability & Infrastructure** | Improve **system reliability** with multi-server deployment and optimized API load balancing. | NFR-17 |

---

## ✅ Key Priorities for Next Steps

1. **Backend and Database Implementation** – Enables chat logs, user sessions, and secure data handling.
2. **User Authentication and Session Management** – Ensures secure login and compliance with regulations.
3. **Performance Testing & Optimization** – Guarantees the system can handle high user loads.
4. **Security & Compliance Enhancements** – Implements encryption, user consent tracking, and deletion mechanisms.
5. **Scalability Improvements** – Introduces multi-server deployments, caching strategies, and load balancing.

By addressing these areas, the system will transition from a **frontend-based interface** to a **scalable, secure, and fully integrated solution**. 🚀
