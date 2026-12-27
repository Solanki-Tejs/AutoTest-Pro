<a id="autotest-pro"></a>
<p align="center">
  <img src="frontend/public/full_logo.png" alt="AutoTest Pro Logo" width="420" />
</p>

<h3 align="center">AI-Powered Exam Creation, Grading &amp; Proctoring Platform</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/AI-Gemini_%7C_Ollama-4285F4" alt="Gemini and Ollama" />
  <img src="https://img.shields.io/badge/Proctoring-MediaPipe_%7C_OpenCV-0097A7" alt="MediaPipe and OpenCV" />
</p>

---

**AutoTest Pro** is an online exam platform built for teachers and students. Teachers can upload a syllabus PDF, automatically generate question papers and answer keys, run monitored online exams, review AI-assisted grading, and publish results. Students can join classes with a code, take timed exams safely, and view their scores once released.

---

## Index

- [Screenshots](#screenshots)
- [Core Features](#core-features)
  - [For Teachers](#for-teachers)
  - [For Students](#for-students)
  - [Platform Highlights](#platform-highlights)
- [Anti-Cheat & AI Proctoring](#anti-cheat--ai-proctoring)
- [How Exams Are Generated & Graded](#how-exams-are-generated--graded)
- [Tech Stack](#tech-stack)
- [Running Locally](#running-locally)
- [Contributing](#contributing)
- [Contributors](#contributors)

---

## Screenshots

### Landing Page
![AutoTest Pro Landing Page](docs/screenshots/landing.png)

### Role Portals
| Educator Portal | Student Portal |
| :---: | :---: |
| ![Educator Login](docs/screenshots/teacher-login.png) | ![Student Login](docs/screenshots/student-login.png) |

---

## Core Features

![Core Modules & Features](docs/screenshots/platform-overview.png)

### For Teachers
- **Class Management** — create classes, share invite codes, approve or reject student requests, and manage class rosters.
- **Syllabus Upload** — upload course syllabus PDFs so the platform can understand topics and build relevant questions.
- **Step-by-Step Exam Builder** — set up exam details, select syllabus material, plan marks distribution, review questions, and approve answer keys before publishing.
- **AI Question & Answer Generation** — create, edit, regenerate, and approve exam questions and model answers automatically.
- **Grading & Result Control** — objective questions are graded automatically, subjective answers receive AI scoring and feedback, and teachers can adjust marks before publishing results to students.

### For Students
- **Simple Class Joining** — join any class using a teacher's invite code or link.
- **Exam Dashboard** — see upcoming, active, and completed exams in one place.
- **Secure Online Exams** — take timed exams with automatic answer saving and a unique sampled paper for each attempt.
- **Clear Results** — view scores and feedback as soon as the teacher releases them.

### Platform Highlights
- **Flexible AI Support** — works with Google Gemini (with automatic key switching) or local AI models through Ollama.
- **Safe Sign-In** — separate accounts for teachers, students, and admins with email OTP verification for sign-up and password resets.
- **Notifications & Admin Controls** — built-in notification bell for updates and a global admin panel to manage exam security rules.

---

## Anti-Cheat &amp; AI Proctoring

![Multi-Layer Anti-Cheat & AI Proctoring](docs/screenshots/anti-cheat-system.png)

AutoTest Pro helps keep exams fair using three layers of protection that admins can turn on or off as needed:

1. **Browser Lockdown**
   - Requires fullscreen mode during the exam.
   - Detects tab switching, minimizing, or leaving the exam window.
   - Blocks right-clicking, text selection, copying, cutting, pasting, and common keyboard shortcuts (such as print and developer tools).
2. **Webcam & Head-Pose Monitoring**
   - Periodically checks the webcam feed to confirm the student is present.
   - Flags when no face is visible for several checks in a row or when multiple people appear on camera.
   - Detects when a student looks left, right, up, or down and saves photo evidence for teacher review.
3. **Sound Detection**
   - Monitors microphone volume during the exam to spot speaking or loud background noise.
   - Records a short audio clip whenever noise crosses the threshold and attaches it to the attempt for the teacher to review.

---

## How Exams Are Generated &amp; Graded

![AI Exam Generation & Grading Pipeline](docs/screenshots/ai-exam-pipeline.png)

1. **Upload Syllabus** — a teacher uploads a PDF syllabus, and the system reads and indexes the content for search.
2. **Plan & Generate** — based on the teacher's blueprint (topics, difficulty, and marks), AI generates exam questions and matching answer keys.
3. **Take the Exam** — students complete a timed, proctored attempt with answers saved automatically as they go.
4. **Evaluate & Release** — objective answers are scored immediately, subjective answers are evaluated by AI with clear feedback, and teachers can review or override any mark before releasing final results.

---

## Tech Stack

| Area | Tools Used |
| :--- | :--- |
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS |
| **Backend** | FastAPI, Python, SQLAlchemy |
| **Databases** | PostgreSQL (with vector search), MongoDB |
| **AI & Document Processing** | Google Gemini, Ollama, PyMuPDF |
| **Proctoring** | MediaPipe Face Landmarker, OpenCV, Web Audio |
| **PDF Export & Alerts** | jsPDF, html2pdf.js, Sonner |

---

## Running Locally

### What You Need
- Node.js and npm
- Python
- Docker (or a local PostgreSQL database with vector search support)
- MongoDB
- Ollama (for syllabus indexing and optional local AI)
- A Google Gemini API key (optional if using Ollama)

### 1. Download the project
```bash
git clone https://github.com/Solanki-Tejs/AutoTest-Pro.git
cd AutoTest-Pro
```

### 2. Start the Backend
Add your database, email, and AI settings in `backend/.env`, then start PostgreSQL and the backend server:

```bash
cd backend
docker compose up -d
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

You can also load sample demo users, classes, and exams if you want to explore the app right away:
```bash
python scripts/seed_demo_data.py
```

### 3. Start the Frontend
```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

---

## Contributing

1. Fork the repository.
2. Create a new branch for your changes.
3. Commit and push your work.
4. Open a Pull Request.

---

<div align="center">

<a id="contributors"></a>
<h2>Contributors</h2>

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/viren1023">
        <img src="https://github.com/viren1023.png" width="80px;" alt="viren1023"/><br />
        <sub><b>viren1023</b></sub>
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/Solanki-Tejs">
        <img src="https://github.com/Solanki-Tejs.png" width="80px;" alt="Solanki-Tejs"/><br />
        <sub><b>Solanki-Tejs</b></sub>
      </a>
    </td>
  </tr>
</table>

<br/>

<a href="#autotest-pro">⬆️ Back to Top</a>

</div>
