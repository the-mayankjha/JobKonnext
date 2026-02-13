# JobKonnect - Connecting Talent with Opportunity

JobKonnect is a modern web application designed to bridge the gap between job seekers and employers. It features a robust job search engine, an Applicant Tracking System (ATS) with resume scoring, and distinct portals for different user roles.

## 🚀 Key Features

- **Job Seeker Portal**:
  - Search and filter jobs by title, location, and type.
  - Apply to jobs with a single click.
  - Track application status (Applied, Interviewing, Hired, etc.).
  - Manage profile and resume.
- **Employer Portal**:
  - Post and manage job listings.
  - View applicant profiles and resumes.
  - Update application statuses.
- **ATS Analysis**:
  - **Resume Scoring**: Automatically analyzes uploaded resumes against job descriptions to provide a compatibility score.
  - **Keyword Matching**: Identifies missing keywords and suggestions for improvement.
- **Authentication**:
  - Secure login via **Firebase** (Social Auth) and **Local** (Email/Password) strategies.
  - Role-based access control (RBAC) securely managed via JWT.

## 🛠️ Tech Stack

### Frontend

- **Framework**: [React](https://react.dev/) (via [Vite](https://vitejs.dev/))
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) with [Shadcn UI](https://ui.shadcn.com/)
- **State Management**: React Context & Hooks
- **HTTP Client**: Axios
- **Authentication**: Firebase Client SDK

### Backend

- **Runtime**: [Node.js](https://nodejs.org/)
- **Framework**: [Express.js](https://expressjs.com/)
- **Database**: [MongoDB](https://www.mongodb.com/) (with Mongoose ODM)
- **Authentication**: Firebase Admin SDK & JWT (JSON Web Tokens)
- **Review Parsing**: `pdfjs-dist` for PDF text extraction

## 🏗️ System Architecture

```mermaid
graph TD
    User((User))

    subgraph Client ["Frontend (Vite + React)"]
        UI[User Interface]
        AuthLib[Firebase Auth SDK]
        Store[State Store]
    end

    subgraph Server ["Backend (Express + Node.js)"]
        API[REST API Gateway]
        AuthService[Auth Controller]
        ATSService[ATS Controller]
        JobService[Job Controller]
        ProfileService[Profile Controller]
        Middleware[Auth Middleware]
    end

    subgraph Data ["Persistence"]
        DB[(MongoDB)]
    end

    subgraph External ["Services"]
        FirebaseAuth[Firebase Identity Platform]
    end

    %% User Interactions
    User -->|Interacts| UI

    %% Frontend Internal
    UI --> AuthLib
    UI --> Store

    %% Authentication Flow
    AuthLib -->|Authenticate| FirebaseAuth
    FirebaseAuth -->|Token| AuthLib
    AuthLib -->|Token| UI

    %% API Calls
    UI -->|HTTPS Request + Token| API

    %% Backend Logic
    API --> Middleware
    Middleware -->|Verify Token| FirebaseAuth

    API --> AuthService
    API --> ATSService
    API --> JobService
    API --> ProfileService

    %% Service Interactions
    AuthService -->|Read/Write User Data| DB
    JobService -->|CRUD Jobs| DB
    ProfileService -->|Manage Profiles| DB
    ATSService -->|Parse Resume PDF| Server
    ATSService -->|Store Results| DB
```

## 🏁 Getting Started

Follow these steps to set up the project locally.

### Prerequisites

- **Node.js** (v18+ recommended)
- **npm** or **bun**
- **MongoDB**: Local instance or MongoDB Atlas URI.
- **Firebase Project**: Set up a project in the [Firebase Console](https://console.firebase.google.com/).

### Environment Variables

You need to create `.env` files in both `frontend` and `backend` directories.

#### Backend (`/backend/.env`)

```env
PORT=8080
MONGO_URI=your_mongodb_connection_string
JWT_ACCESS_SECRET=your_jwt_secret_key
FIREBASE_ADMIN_KEY={"type": "service_account", ...} # Your full service account JSON
```

#### Frontend (`/frontend/.env`)

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id
VITE_API_URL=http://localhost:8080/api
```

### Installation

1.  **Clone the repository**:

    ```bash
    git clone https://github.com/the-mayankjha/JobKonnext.git
    cd JobKonnext
    ```

2.  **Install dependencies** (from root):
    ```bash
    npm install
    ```
    _This will install dependencies for both frontend and backend workspaces._

### Running the Application

1.  **Start both Frontend and Backend concurrently**:

    ```bash
    npm run dev
    ```

    - Frontend will run on: `http://localhost:5173` (default Vite port)
    - Backend will run on: `http://localhost:8080`

2.  **Run individually**:
    - **Backend**:
      ```bash
      npm run dev:backend
      ```
    - **Frontend**:
      ```bash
      npm run dev:frontend
      ```

## 📄 License

This project is licensed under the ISC License.
