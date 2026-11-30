# 🤖 Customer Support AI Triage

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-black?style=for-the-badge&logo=vercel)](https://ai-support-triage-one.vercel.app/)
[![Backend](https://img.shields.io/badge/Backend-Render-informational?style=for-the-badge&logo=render)](https://customer-support-triage.onrender.com)

> 🚀 **Live Demo:** [https://ai-support-triage-one.vercel.app/](https://ai-support-triage-one.vercel.app/)

An AI-assisted support ticket triage tool that helps agents review incoming messages by suggesting categories, severity levels, summaries, and draft replies. Built with React, Express, and the Google Gemini API.

![Customer Support AI Dashboard](./frontend/public/dashboard-demo.png)

## Why This Project

Support teams spend significant time manually triaging incoming tickets. This project explores how AI can structure incoming messages and prepare reply drafts for agent review.

It's a practical demonstration of:
- AI integration in a support triage workflow
- Real-time classification and content generation
- Full-stack rapid development using AI-assisted coding

## How It Works

1. **Customer Input** — A support agent pastes a customer message into the React dashboard
2. **AI Processing** — The Express backend sends the message to the Google Gemini API.
3. **Structured Output** — The AI returns:
   - Category (e.g., "Account Access", "Billing", "Technical Issue")
   - Severity (low, medium, high, critical)
   - Summary (one-line description)
   - Draft reply for agent review
4. **Results Display** — Results appear in the dashboard for review.

## Tech Stack

**Frontend**
- React + Vite (fast build, modern tooling)
- TypeScript (type safety)
- Responsive UI for quick triage review

**Backend**
- Express.js on Node.js
- TypeScript for maintainability
- Google Gemini API integration

**AI**
- Google Gemini API (tested)
- Structured JSON responses for reliable parsing

## Development Approach

This project was built using **AI-assisted rapid development** with GitHub Copilot, emphasizing quick iteration and pragmatic architecture over premature optimization. The workflow:

1. Define the user flow and API contract
2. Use Copilot for boilerplate and implementation hints
3. Validate with end-to-end testing
4. Refine based on actual execution

This mirrors real-world startup and scaleup development where speed and AI leverage are competitive advantages.

## Project Structure

```text
customer-support-ai/
├── frontend/                  # React + Vite UI
│   └── src/
│       ├── App.tsx            # Main dashboard
│       ├── api/
│       │   └── triage.ts      # Backend API client
│       └── index.css          # Styling
│   └── package.json
├── backend/                   # Express API
│   └── src/
│       ├── server.ts          # Entry point
│       ├── triage.ts          # AI triage logic
│       └── types.ts           # Shared types
│   └── package.json
├── db/                        # Database layer (reserved)
└── README.md
```
## Quick Start

### Prerequisites
- Node.js 18+
- Gemini API key (from Google AI Studio)

### Backend

```bash
cd backend
npm install

# Create .env from .env.example
cp .env.example .env
# Add your GEMINI_API_KEY to .env

npm run dev
# Server runs on http://localhost:3001
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# UI runs on http://localhost:5173
```

## Example Workflow

### Input

**Customer message:** 
"I can't log in to my account and I need access right now."

### AI Output

```json
{
  "category": "Account Access",
  "severity": "high",
  "summary": "Customer unable to authenticate; urgent access required.",
  "draftEmail": "Hello,\n\nThank you for reaching out. We understand how frustrating login issues can be. Our team is looking into this immediately.\n\nIn the meantime, try resetting your password...",
  "provider": "gemini"
}
```

### Dashboard Display

- Category badge: Account Access
- Severity indicator: HIGH (red)
- Suggested reply visible for agent review and editing

## Limitations and Safe Use

- AI-generated categories, severity levels, summaries, and replies may be inaccurate or incomplete. Review the results and edit the draft reply before using it.
- If a Gemini request fails, the backend returns a fallback result with `"provider": "fallback"`. Verify fallback results manually; they are not Gemini-generated.
- Submitted messages are sent to the Google Gemini API for processing. Use sample data in the demo. Do not enter real customer, personal, confidential, or sensitive information unless permitted by the relevant policies.

## Configuration

### Create backend/.env

```bash
PORT=3001
AI_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.5-flash-lite
```

## Key Features 

- Google Gemini AI integration
- Type-safe end-to-end — TypeScript on both frontend and backend
- Structured outputs — Structured JSON responses for frontend parsing
- Fallback handling — Returns a labeled fallback triage result (`provider: "fallback"`) if a Gemini request fails
- Fast dev iteration — Hot reload on both frontend and backend

## Roadmap

- [ ] Ticket persistence (PostgreSQL)
- [ ] Agent authentication and audit logs
- [ ] Ticket history and analytics dashboard
- [ ] Multi-language support
- [ ] Custom triage rules engine
- [x] Production deployment (Vercel + Render)
- [ ] Fine-tuned model option for higher accuracy

## Performance & Cost Notes

- Model selection: `gemini-3.5-flash-lite` is used as the default model for lightweight AI-powered ticket classification and response generation.
- Gemini API usage and response times depend on network conditions and applicable usage limits.
- The Render free instance may spin down after inactivity, which can increase the initial response time.

## What This Demonstrates

### For a Support Engineer / AI Engineer role

- Hands-on Gemini API integration
- Full-stack thinking (frontend, backend, AI layer)
- Pragmatic architecture decisions
- Real-time workflow automation
- Type safety and developer experience
- Fast prototyping mindset

## License

MIT


Built with ❤️ and GitHub Copilot