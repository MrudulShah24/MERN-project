# ⚡ EduForge: Advanced MERN E-Learning Platform

<p align="center">
  <img src="https://img.shields.io/badge/MERN-Stack-blue.svg" alt="MERN Stack" />
  <img src="https://img.shields.io/badge/AI--Copilot-Gemini%202.5-orange.svg" alt="AI Copilot" />
  <img src="https://img.shields.io/badge/Sandbox-V8%20VM-emerald.svg" alt="Code Sandbox" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License" />
</p>

EduForge is a high-performance, feature-rich MERN stack educational platform modeled after Coursera and Udemy. It is built to offer a premium, interactive learning journey featuring personalized AI study partners, a secure sandboxed coding playground for practice, timezone-aligned metrics, and automated cryptographic certificates.

---

## 🚀 Key Modules & Capabilities

### 💻 1. Interactive Coding Sandbox
* **Real-time V8 Compilation:** Run JavaScript and Python solutions directly in the browser. JavaScript execution occurs inside secure Node.js `vm` contexts.
* **Cheating Prevention:** Automatically strips single-line and multi-line comments from student submissions to prevent bypasses of keyword checks.
* **Piped Inputs (`stdin`):** Supports Python program execution with custom inputs and stdout capture.
* **Detailed Assertions:** Gives students detailed feedback (e.g., mismatch of stdout vs. return values).

### 🤖 2. Dual-Mode AI Study Buddy
* **Gemini 2.5 Flash API:** Acts as an intelligent tutor mapping course modules, current lesson context, and user progress.
* **Local NLP Fallback:** Uses a custom TF-IDF keyword scorer to index and match course materials offline.
* **Smart Search:** Seamlessly resolves course detail lookups using exact title matches and 24-character hexadecimal MongoDB ObjectIds.

### 📈 3. Timezone-Aligned Student Analytics
* **Calendar-Day Syncing:** Dashboard charts and learning velocity graphs are aligned to the user's local timezone calendar days to guarantee accurate activity logging.

### 📜 4. Automated Certificates & Verification
* **Verification Portal:** Public verification portal to cryptographically verify certificate credentials.

---

## 🛠️ Architecture

```mermaid
graph TD
    Client[React Client] <--> |REST API / JSON| Server[Node/Express Server]
    Server <--> Database[(MongoDB)]
    Server <--> |REST HTTP| Gemini[Google Gemini 2.5 API]
    Server --> |Isolated V8 Context| JSVM[Node VM Module]
    Server --> |Child Process| Python[Python Sandbox]
```

---

## 🔧 Installation & Setup

### Prerequisites
* Node.js (v18+)
* MongoDB (Local instance or MongoDB Atlas)
* Python 3 (For Python exercises)

### 1. Backend Setup
1. Navigate to the server directory:
   ```bash
   cd eduforge-server
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the root of `eduforge-server`:
   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/eduforgeDB
   JWT_SECRET=your_jwt_secret
   GEMINI_API_KEY=your_gemini_api_key_here  # Optional: Falls back to local NLP if not specified
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

### 2. Frontend Setup
1. Navigate to the client directory:
   ```bash
   cd eduforge-client
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm start
   ```

---

## 📚 API Architecture

| Category | Method | Endpoint | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | `POST` | `/api/auth/register` | Register a new account |
| **Auth** | `POST` | `/api/auth/login` | Authenticate and obtain JWT token |
| **Courses** | `GET` | `/api/courses` | List all published courses |
| **Courses** | `GET` | `/api/courses/:id` | Retrieve course details & syllabus |
| **AI Copilot** | `POST` | `/api/courses/ask-assistant` | Query global AI advisor |
| **AI Copilot** | `POST` | `/api/courses/:courseId/ask-assistant` | Contextual chatbot inside active course |
| **Sandbox** | `POST` | `/api/lessons/code/run` | Execute scratch code in VM |
| **Sandbox** | `POST` | `/api/lessons/courses/:cId/modules/:mId/lessons/:lId/code/submit` | Grade coding exercise |
| **Sandbox** | `POST` | `/api/lessons/courses/:cId/modules/:mId/lessons/:lId/code/save` | Save draft code |
| **Sandbox** | `GET` | `/api/lessons/courses/:cId/modules/:mId/lessons/:lId/code` | Retrieve saved code |

---

## 🔒 Security Features
* JWT-based authentication
* Password hashing with bcrypt
* Role-based access control (Admin, Instructor, Student)
* Input validation and NoSQL query injection sanitization

---

## 🧪 Testing & Verification
```bash
# Backend tests
cd eduforge-server
npm test

# Frontend tests
cd eduforge-client
npm test
```