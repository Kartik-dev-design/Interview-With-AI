<div align="center">

# InterviewIQ.AI

### Practice smarter. Interview with confidence.

An AI-powered mock interview platform that helps candidates prepare for technical and role-based interviews through adaptive questions, voice interaction, resume-aware prompts, and performance feedback.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20App-10b981?style=for-the-badge)](https://interview-with-ai-client.onrender.com)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Database](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)

</div>

---

## Overview

**InterviewIQ.AI** is a full-stack mock interview application built to make interview practice more structured and measurable. Candidates can choose a role, experience level, and interview mode, then practise with AI-generated questions and spoken prompts. The platform can also analyse an uploaded PDF resume to tailor interview preparation around the candidate's skills and projects.

After an interview, users can review their performance, explore previous sessions, and download a PDF report.

## Live Application

- **Frontend:** [https://interview-with-ai-client.onrender.com](https://interview-with-ai-client.onrender.com)
- **Backend API:** [https://interview-with-ai-c363.onrender.com](https://interview-with-ai-c363.onrender.com)

> The application uses hosted services. Availability and response time may vary depending on the hosting provider and configured API quotas.

## Screenshots

### Home page

The landing page introduces the platform and provides entry points to start an interview or view previous sessions.

<p align="center">
  <img src="./screenshots/home-dashboard.webp" alt="InterviewIQ.AI home page" width="92%">
</p>

### Live interview experience

The interview interface presents the current question, captures the candidate's response, and provides a timed practice flow.

<p align="center">
  <img src="./screenshots/live-interview.webp" alt="InterviewIQ.AI live interview interface" width="92%">
</p>

### AI-powered capabilities

The platform highlights answer evaluation, resume-based interview preparation, downloadable reports, and interview history analytics.

<p align="center">
  <img src="./screenshots/ai-capabilities.webp" alt="InterviewIQ.AI advanced AI capabilities section" width="92%">
</p>

## Key Features

- **Role-based mock interviews:** Generate interview questions based on the selected job role, experience, and interview mode.
- **Resume-aware preparation:** Upload a PDF resume; the backend extracts its text and uses AI to identify role, experience, skills, and projects for tailored questions.
- **AI-generated questions:** Generate a five-question interview set using the configured OpenRouter chat model.
- **Voice-assisted interview:** Uses browser speech capabilities for spoken questions and microphone-based answer input where supported by the browser.
- **Timed responses:** Practice answering within a time limit.
- **Answer evaluation:** Evaluate responses and provide scores and feedback across confidence, communication, and correctness.
- **Performance report:** Review the overall score and question-wise feedback.
- **PDF export:** Download an interview performance report.
- **Interview history:** Revisit completed interview sessions and their reports.
- **Authentication:** Google sign-in through Firebase Authentication, with server-managed user sessions.
- **Credit and checkout flow:** Credit-based usage with Razorpay order creation and a payment callback endpoint. The current payment-verification implementation needs security hardening before production use.

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript |
| Styling & UI | Tailwind CSS, Motion, React Icons |
| State management | Redux Toolkit, React Redux |
| Routing & API calls | React Router, Axios |
| Charts & reports | Recharts, React Circular Progressbar, jsPDF, jsPDF-AutoTable |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Authentication | Firebase Authentication, JSON Web Tokens, HTTP-only cookies |
| AI integration | OpenRouter API |
| Resume processing | Multer, PDF.js |
| Payments | Razorpay |
| Deployment | Render |

## How It Works

1. **Sign in:** Authenticate using Google sign-in.
2. **Set up an interview:** Select a role, experience level, and interview mode.
3. **Optionally upload a resume:** The server extracts text from the PDF and asks the AI service to identify relevant candidate details.
4. **Generate questions:** The backend sends the interview context to the configured AI model and creates the question set.
5. **Complete the interview:** Respond to questions using the interview interface, speech features, and timer.
6. **Get feedback:** Answers are evaluated and saved with scores and feedback.
7. **Review progress:** View the report, download it as a PDF, or return to interview history.

## Project Structure

```text
Interview-With-AI/
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── redux/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── index.js
├── screenshots/
│   ├── home-dashboard.webp
│   ├── live-interview.webp
│   └── ai-capabilities.webp
└── README.md
```

## Run Locally

### Prerequisites

- Node.js (LTS recommended)
- npm
- MongoDB database (local MongoDB or MongoDB Atlas)
- Firebase project with Google Authentication configured
- OpenRouter API key
- Razorpay test or live API keys (only if testing payments)

### 1. Clone the repository

```bash
git clone https://github.com/Kartik-dev-design/Interview-With-AI.git
cd Interview-With-AI
```

### 2. Configure the backend

```bash
cd server
npm install
```

Create a `.env` file inside `server/`:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_long_random_jwt_secret
OPENROUTER_API_KEY=your_openrouter_api_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

Start the backend:

```bash
npm run dev
```

The backend starts on `http://localhost:5000` by default.

### 3. Configure the frontend

Open a second terminal:

```bash
cd client
npm install
```

Create a `.env` file inside `client/`:

```env
VITE_FIREBASE_API_KEY=your_firebase_web_api_key
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
```

The frontend's API base URL is currently configured in `client/src/App.jsx` as `serverUrl`. For local development, change it to:

```js
export const serverUrl = "http://localhost:5000";
```

Start the frontend:

```bash
npm run dev
```

Vite will print the local development URL in the terminal (usually `http://localhost:5173`).

## Environment Variables

| Variable | Location | Purpose |
|---|---|---|
| `PORT` | Server | Port used by the Express server |
| `MONGO_URL` | Server | MongoDB connection string |
| `JWT_SECRET` | Server | Secret used to sign authentication tokens |
| `OPENROUTER_API_KEY` | Server | Authenticates requests to OpenRouter |
| `RAZORPAY_KEY_ID` | Server | Razorpay key ID used by the payment service |
| `RAZORPAY_KEY_SECRET` | Server | Razorpay secret used for payment verification |
| `VITE_FIREBASE_API_KEY` | Client | Firebase web app API key |
| `VITE_RAZORPAY_KEY_ID` | Client | Razorpay key ID used by the checkout UI |

**Security:** Never commit `.env` files, private API keys, database credentials, or payment secrets. Keep server secrets on the backend and use test credentials while developing payment flows. The current server code has Razorpay signature comparison commented out; do not enable live payments until signature verification and idempotent credit updates are correctly implemented.

## API Overview

The backend exposes the following routes. Interview, user, and payment routes are protected by the authentication middleware unless noted.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/google` | Authenticate with Google |
| `GET` | `/api/auth/logout` | Log out |
| `GET` | `/api/user/current-user` | Get the authenticated user |
| `POST` | `/api/interview/resume` | Upload and analyse a PDF resume |
| `POST` | `/api/interview/generate-questions` | Generate interview questions |
| `POST` | `/api/interview/submit-answer` | Submit an answer for evaluation |
| `POST` | `/api/interview/finish` | Finish an interview and calculate summary scores |
| `GET` | `/api/interview/get-interview` | Get the user's interview history |
| `GET` | `/api/interview/get-interview/:id` | Get a specific interview report |
| `POST` | `/api/payment/order` | Create a Razorpay order |
| `POST` | `/api/payment/verify` | Handle the payment callback and update credits (review implementation before production) |

## Browser Compatibility Notes

- Voice input depends on browser support for the Web Speech recognition API. Support can differ between browsers and operating systems.
- Spoken questions use the browser's speech synthesis capability and available system voices.
- Microphone access requires user permission and is generally available on HTTPS or localhost.
- AI responses and resume analysis require a valid OpenRouter API key and available model quota.

## Current Scope & Future Improvements

Potential next steps for the project include:

- Add automated tests for API routes and interview flows.
- Improve validation and error handling across client and server.
- Implement Razorpay signature verification and idempotent payment/credit updates before enabling production payments.
- Move the frontend API base URL to environment-based configuration.
- Add richer interview analytics and progress comparisons.
- Improve accessibility and cross-browser voice support.
- Add CI checks for linting, tests, and production builds.

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a Pull Request describing the change.

## Author

**Kartik**  
GitHub: [@Kartik-dev-design](https://github.com/Kartik-dev-design)

---

<div align="center">

If you find this project useful, consider giving the repository a ⭐.

**Built to make interview preparation more practical and accessible.**

</div>
