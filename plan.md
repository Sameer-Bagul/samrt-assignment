# Secure Assignment Submission Platform — Detailed Project Specification & Tech Stack

---

## 1. **Project Overview**

A secure, AI-powered platform for assignment submission where:

* Teachers create and launch assignments with solution keys.
* Students submit answers either by voice-to-text or typed input, with strict anti-cheat measures (no copy-paste allowed).
* AI microservice grades assignments by comparing student submissions against teacher-provided solution keys.
* Teachers can review AI grades, manually adjust if needed, and send results.
* Admins manage users, system health, AI models, and security.
* The system ensures integrity, privacy, and detailed audit logging.

---

## 2. **Tech Stack & Library Recommendations**

| Layer                      | Tech / Libraries                         | Purpose & Notes                             |
| -------------------------- | ---------------------------------------- | ------------------------------------------- |
| **Frontend**               | React.js (+ Next.js optional)            | Student, Teacher, Admin portals             |
|                            | Tailwind CSS                             | Fast, responsive styling                    |
|                            | React Hook Form / Formik                 | Form validation                             |
|                            | JWT Decode / OAuth                       | Authentication token management             |
|                            | React Router / Next.js Routing           | Navigation                                  |
|                            | React Query / SWR                        | Data fetching and cache management          |
|                            | React Testing Library + Jest             | Unit testing UI components                  |
| **Backend (Node.js)**      | Node.js + Express.js                     | RESTful API server                          |
|                            | TypeScript                               | Static typing, better maintainability       |
|                            | Multer                                   | Secure file upload handling                 |
|                            | Bull / RabbitMQ                          | Async job queue for AI grading              |
|                            | AWS SDK (S3)                             | Storing audio and submission files          |
|                            | JSON Web Token (jsonwebtoken)            | Auth & authorization                        |
|                            | Bcrypt                                   | Password hashing                            |
|                            | Joi / Yup                                | Request data validation                     |
|                            | Nodemailer                               | Email notifications                         |
|                            | Twilio / Firebase Cloud Messaging        | SMS and push notifications                  |
|                            | Winston / Pino                           | Logging and audit trails                    |
|                            | Swagger / OpenAPI                        | API documentation                           |
|                            | Jest + Supertest                         | Backend testing                             |
| **Python AI Microservice** | Python 3.9+                              | AI microservice language                    |
|                            | FastAPI / Flask                          | Lightweight REST API framework              |
|                            | Google Speech-to-Text API / Whisper      | Voice-to-text transcription                 |
|                            | HuggingFace Transformers (Sentence-BERT) | Semantic similarity NLP grading             |
|                            | PyTorch / TensorFlow                     | Model frameworks                            |
|                            | Celery + Redis (optional)                | Task queue / retry management               |
|                            | Pydantic                                 | Data parsing and validation                 |
|                            | Loguru / Standard Logging                | Logging                                     |
|                            | Prometheus + Grafana                     | Monitoring and health checks                |
| **Database & Storage**     | PostgreSQL / MongoDB                     | User, assignment, submission, audit data    |
|                            | Prisma (PostgreSQL) / Mongoose (Mongo)   | ORM/ODM                                     |
|                            | AWS S3 (or equivalent)                   | Storage for audio and text submission files |
| **Infrastructure**         | Docker                                   | Containerization                            |
|                            | Kubernetes (optional)                    | Container orchestration                     |
|                            | GitHub Actions / GitLab CI               | Continuous Integration / Deployment         |
|                            | AWS / Azure / GCP                        | Cloud hosting                               |

---

## 3. **Core Modules & Responsibilities**

### 3.1 Frontend Applications

* **Student Portal**

  * Secure login/signup with JWT and optional OAuth providers.
  * View available assignments with deadlines.
  * Submit answers via recommended voice-to-text input or typing with copy-paste disabled.
  * View submission history, grades, and detailed AI feedback.
  * Notification center for assignment updates and grading results.

* **Teacher Portal**

  * Role-based authentication.
  * Create and configure assignments: questions, deadlines, grading rules.
  * Upload and version solution keys.
  * Launch assignments to students.
  * Review AI-graded submissions, manually adjust grades and feedback.
  * Export results and send notifications.
  * Access audit logs for grading actions.

* **Admin Portal**

  * Manage users, roles, permissions.
  * Monitor job queues, system health, AI microservice status.
  * Manage AI models including updates and rollback.
  * Enforce security policies and compliance audits.

---

### 3.2 Backend APIs (Node.js + TypeScript)

* **Authentication API**

  * Login, signup, logout, token refresh endpoints.
  * RBAC middleware enforcing role permissions.

* **Assignment Management API**

  * Create, update, delete, and fetch assignments.
  * Handle solution key uploads and versioning.

* **Submission API**

  * Receive, store, and validate student submissions (audio/text).
  * Enforce anti-copy-paste and input restrictions.
  * Queue submissions for AI grading.

* **Grading Job Queue**

  * Manage async jobs for AI grading.
  * Handle retries, failures, dead-letter jobs.

* **Result Management API**

  * Store AI and manual grades, detailed feedback.
  * Fetch results for student and teacher portals.

* **Notification API**

  * Send notifications via email, SMS, and push.

* **Audit Logging Service**

  * Track all grading, submission, and system activities.

* **AI Microservice Proxy API**

  * Forward grading jobs and receive results reliably.

---

### 3.3 Python AI Microservice

* **Voice-to-Text Module**

  * Convert audio submissions to text using speech recognition APIs or models.

* **NLP Grading Module**

  * Compare student answers to solution keys using semantic similarity (Sentence-BERT).
  * Generate detailed scores and feedback.

* **Anti-Cheat Analyzer**

  * Detect suspicious patterns, multiple submissions, or copy attempts.

* **Error Handling & Monitoring**

  * Retry failed grading tasks; log errors.
  * Health endpoints for system monitoring.

---

### 3.4 Database & Storage

* Design tables/collections for users, roles, assignments, questions, submissions, grades, notifications, and audit logs.
* Use cloud storage for audio/text files with encryption and access control.

---

## 4. **Data Flow**

1. User logs in via frontend → backend authenticates and issues tokens.
2. Teacher creates assignment → uploads solution key → backend stores and versions data.
3. Assignment is launched → students fetch active assignments.
4. Student submits answers (voice or text) → anti-cheat checks applied → backend stores submissions → submits grading job to queue.
5. Worker sends job to AI microservice → voice-to-text transcribes audio → NLP grading scores answers.
6. AI microservice returns results → backend stores grades and feedback → sends notifications.
7. Teachers review submissions, adjust grades if needed → send final results to students.
8. Admin monitors system health, users, and AI models.

---

## 5. **API Contracts (High-level)**

### Authentication

* `POST /api/auth/login` – returns JWT tokens
* `POST /api/auth/register` – user signup
* `POST /api/auth/refresh` – refresh token

### Assignments

* `POST /api/assignments` – create assignment
* `GET /api/assignments` – list assignments
* `POST /api/assignments/:id/solution-key` – upload solution key
* `PATCH /api/assignments/:id` – update assignment
* `DELETE /api/assignments/:id` – delete assignment

### Submissions

* `POST /api/submissions` – upload student submission (audio/text)
* `GET /api/submissions/:id` – fetch submission + grading status
* `PATCH /api/submissions/:id/grade` – manual grade adjustment

### Results

* `GET /api/results/:assignmentId/student/:studentId` – get result

### Notifications

* `POST /api/notifications/send` – send notifications

### Audit Logs

* `GET /api/audit-logs` – query logs (admin only)

### AI Microservice

* `POST /api/ai/grade` – send submission data for grading
* `GET /api/ai/health` – health check

---

## 6. **Instructions for AI Coding Agents**

* **Frontend:** Use React with Tailwind. Implement JWT auth flows, form validations, submission restrictions (disable copy-paste). Implement voice recording and playback UI, integrate with backend APIs.
* **Backend:** Modular Express app with TypeScript. Implement authentication, RBAC, file uploads, job queue integration (Bull). Secure endpoints with validation and sanitize inputs. Include audit logging. Use Swagger for API docs.
* **AI Microservice:** Build FastAPI with endpoints for grading. Integrate speech-to-text (Google API or Whisper). Use Sentence-BERT for NLP similarity. Implement retry logic and expose health endpoints.
* **Database:** Design normalized schemas, optimize for query speed and audit logging.
* **DevOps:** Containerize all services with Docker. Setup CI/CD pipelines and monitoring with Prometheus/Grafana.

---

## 7. **Future Enhancements**

* Add handwriting recognition for handwritten assignments.
* Multi-language support for voice and text.
* Offline mode for student submissions with later sync.
* Plagiarism detection integrations.
* Real-time proctoring for voice submissions.

