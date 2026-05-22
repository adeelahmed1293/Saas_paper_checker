# 📄 Software Requirements Specification (SRS)

## 0. Document Control

- **Project Name:** Paper Checking SaaS
- **Document Title:** Software Requirements Specification
- **Author:** Project Team
- **Version:** 1.0
- **Date:** 2026-05-09
- **Status:** Draft

> **Note:** Screenshots will be added later at the placeholder sections.

---

## 1. Introduction

### 1.1 Purpose

The purpose of this SRS document is to describe the functional and non-functional requirements for the Paper Checking SaaS project. This document covers both the frontend and backend systems, including user authentication, billing, assessment workflows, and AI-enabled processing.

### 1.2 Scope

This application is a SaaS platform for paper checking and assessment management. It supports:

- User registration, login, and account management
- Teacher and student roles
- Billing using Stripe and points-based purchases
- Assessment submission and management
- Supabase-based backend services
- AI/NLP-related integration tools for future scoring or processing

The system includes a React frontend and a FastAPI backend.

### 1.3 Definitions, Acronyms, and Abbreviations

- **SRS:** Software Requirements Specification
- **SaaS:** Software as a Service
- **UI:** User Interface
- **API:** Application Programming Interface
- **JWT:** JSON Web Token
- **CORS:** Cross-Origin Resource Sharing
- **Supabase:** Backend as a Service platform used for auth and database
- **Stripe:** Payment processing service
- **AI/NLP:** Artificial Intelligence / Natural Language Processing

### 1.4 References

- Project repository structure
- `backend/pyproject.toml`
- `frontend/package.json`
- `backend/main.py`
- Existing `README.md`

---

## 2. Overall Description

### 2.1 Product Perspective

The product is a web-based application with a React frontend (`frontend/`) and a FastAPI backend (`backend/`). The frontend consumes REST APIs exposed by the backend.

The backend handles business logic, authentication, data storage, billing, and Supabase integration.

### 2.2 User Classes and Characteristics

- **End User / Student**: Registers, logs in, purchases points, submits papers, and views results.
- **Teacher**: Creates and manages assessments, reviews submissions, monitors student progress.
- **Administrator / Developer**: Installs, configures, and deploys the system.

### 2.3 Operating Environment

- **Frontend**: Browser-based, running on `http://localhost:5173` during development.
- **Backend**: Python 3.12+ with FastAPI, running on `http://localhost:8000` during development.
- **Services**: Supabase for auth and database, Stripe for payments.

### 2.4 Design and Implementation Constraints

- The backend must use environment variables for secrets and configuration.
- The frontend and backend must use CORS to communicate safely.
- Sensitive data such as `.env` values and API keys must not be committed to Git.
- The application should support React 19 and current FastAPI dependencies.

### 2.5 Assumptions and Dependencies

- Supabase account and proper tables are configured.
- Stripe account with price IDs and webhook endpoint configuration.
- User devices have modern web browsers.
- The backend environment can install required Python packages.

---

## 3. Functional Requirements

### 3.1 Registration and Authentication

- **FR1:** Users must be able to register using email, username, and password.
- **FR2:** Users must be able to log in with email and password.
- **FR3:** JWT or session tokens are used for authenticated API calls.
- **FR4:** Users must be able to request password reset via email.
- **FR5:** Password reset must update the user password securely.
- **FR6:** The system must provide token refresh and logout flows.

### 3.2 User Account Management

- **FR7:** The frontend should display authenticated user details.
- **FR8:** The backend should return user profile and points balance.
- **FR9:** The system must store additional user metadata like username.

### 3.3 Billing and Payments

- **FR10:** Users must be able to purchase points through Stripe checkout.
- **FR11:** Checkout sessions must be created via a backend API.
- **FR12:** Stripe webhook events must be validated and processed.
- **FR13:** On payment success, billing history and user points must update.
- **FR14:** Users must be able to view their billing history.

### 3.4 Assessments

- **FR15:** Teachers must be able to create and manage assessments.
- **FR16:** Students must be able to access and submit assessments.
- **FR17:** The system should support assessment storage in Supabase tables.
- **FR18:** The backend must provide endpoints for assessment CRUD operations.

### 3.5 Teacher/Student Workflows

- **FR19:** Teacher and student routes must be separated in the backend.
- **FR20:** Teachers should be able to view student activity.
- **FR21:** Students should be able to view results or status updates.

### 3.6 AI and Data Processing

- **FR22:** Backend dependencies include AI/NLP libraries for future scoring.
- **FR23:** The system should support future integration with LangChain and embeddings.

---

## 4. Non-functional Requirements

### 4.1 Performance

- **NFR1:** API responses should be delivered within acceptable time for interactive use.
- **NFR2:** Frontend should remain responsive during data loading.

### 4.2 Security

- **NFR3:** All secrets must be stored in environment variables.
- **NFR4:** Backend must validate Stripe webhook signatures.
- **NFR5:** Authentication tokens should be protected and not exposed.

### 4.3 Usability

- **NFR6:** The frontend should provide clear login, registration, and billing flows.
- **NFR7:** Errors and notifications should be displayed with user-friendly messages.

### 4.4 Reliability

- **NFR8:** The system should handle failed payment or auth events gracefully.
- **NFR9:** The backend should log important billing and auth operations.

### 4.5 Maintainability

- **NFR10:** Code should be organized into frontend, backend, controller, routes, and schema modules.
- **NFR11:** README and SRS documentation should be kept updated.

---

## 5. External Interfaces

### 5.1 User Interface

- Login page
- Registration page
- Forgot password page
- Reset password page
- Dashboard and history views
- Billing page
- Landing page sections

### 5.2 Backend API

- `GET /` — health check endpoint
- Authentication routes
- Billing routes
- Teacher routes
- Student routes
- Assessment routes
- Stripe webhook endpoint

### 5.3 Third-party Services

- Supabase: authentication, database, user profiles
- Stripe: checkout session and webhook processing
- Email/notification providers via Supabase or API services
- AI libraries used in backend dependencies

---

## 6. System Architecture

### 6.1 Frontend Architecture

- Built with React and Vite
- Uses client-side routing via React Router DOM
- Uses Tailwind CSS for styling
- Uses Axios for backend API communication

### 6.2 Backend Architecture

- FastAPI application entrypoint: `backend/main.py`
- Uses routers from `backend/routes/`
- Uses controllers from `backend/controller/`
- Uses Supabase client configuration in `backend/db/`
- Uses Pydantic schemas in `backend/schemas/`

### 6.3 Database and Storage

- Supabase is used as the primary backend service.
- User authentication uses Supabase Auth.
- Data tables support user profiles, billing history, assessments, and student records.

---

## 7. Technology Stack

### Frontend

- React 19
- Vite
- Tailwind CSS
- React Router DOM
- Axios
- React Hot Toast
- React Toastify

### Backend

- Python 3.12+
- FastAPI
- Uvicorn
- Supabase Python client
- Stripe Python SDK
- Passlib bcrypt
- Python-JOSE
- python-dotenv
- argon2-cffi
- mailtrap
- resend
- mpi4py
- llama-cloud
- sentence-transformers
- langchain-core
- langchain-groq
- langgraph
- python-multipart
- langchain
- ipykernel

---

## 8. Deployment and Setup

### 8.1 Backend Setup

1. Navigate to `backend/`.
2. Create a Python virtual environment.
3. Activate the environment.
4. Install dependencies.
5. Set environment variables in `backend/.env`.
6. Run `uvicorn main:app --reload --host 0.0.0.0 --port 8000`.

### 8.2 Frontend Setup

1. Navigate to `frontend/`.
2. Run `npm install`.
3. Start the development server with `npm run dev`.

### 8.3 Git Setup

- Use `.gitignore` to exclude `node_modules`, `.env`, `.venv`, `__pycache__`, and local editor files.

---

## 9. Environment Variables

Required variables for `backend/.env`:

- `SUPABASE_URL`
- `SUPABASE_KEY` or `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `FRONTEND_URL` (e.g. `http://localhost:5173`)
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`

---

## 10. Screenshots and Placeholder Sections

Add visual proof and screen captures in these locations after the document is finalized.

- **Screenshot 1:** Login page
- **Screenshot 2:** Registration page
- **Screenshot 3:** Password reset flow
- **Screenshot 4:** Billing checkout page
- **Screenshot 5:** Dashboard / assessment overview


---

## 11. Appendices

### 11.1 Important Files

- `README.md`
- `SRS.md`
- `.gitignore`
- `frontend/package.json`
- `backend/pyproject.toml`
- `backend/main.py`

### 11.2 Notes

- The SRS is based on the current codebase and README.
- Any future code changes should update the SRS accordingly.
- This SRS is suitable for conversion into PDF format.
