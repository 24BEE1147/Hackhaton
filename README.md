# CAREEROS

CAREEROS is an AI-powered career operating system for students. It brings skill assessment, adaptive daily planning, practice, opportunities, calendar events, resumes and interview preparation into one coherent student experience.

## Included MVP

- Student and admin sign-in entry points, followed by role-appropriate profile setup
- Year-aware initial assessment: first years receive Coding + Aptitude; second through fourth years also receive an optional camera/mic-assisted Interview round
- Premium responsive student dashboard with the immediate “what should I do next?” answer
- Five-step student onboarding for education, goals, language and availability
- Adaptive roadmap and daily task completion state
- Coding practice workspace with practice-mode guidance and a safe mock evaluation state
- Skill intelligence profile that separates demonstrated and self-reported skills
- Learning-resource, opportunity, calendar, interview-studio and resume/ATS views
- Separate college-scoped admin workspace with clearly labelled demo data
- Provider-neutral `src/services/careerAI.ts` interface with deterministic fallbacks

This demo intentionally labels opportunity and price information as sample data. It does not claim live recruiting data, verified skills, live AI responses, or real code execution.

## Tech

React, TypeScript, Vite, CSS design system and Lucide icons. The app is static-host/Vercel ready today. The structure leaves the AI, Supabase and safe-code-runner integrations behind a server-side adapter for a full production deployment.

## Run locally

Install Node.js 20+ first, then:

```bash
npm install
npm run dev
```

Create `.env` from `.env.example` before adding external integrations. Never put `OPENAI_API_KEY` in client-side code.

## Demo flow

The app opens at the login page. Choose **Student** to complete the five-step career profile, then take the year-aware initial assessment. Choose **Admin** to complete a college profile and open the VIT Chennai demo workspace.

In student mode, Practice includes a 20-question local queue, a resettable timer, editable code, compiler-language selection, safe mock test results and similar questions. Learn tabs open public YouTube search links. Profile is editable and accepts GitHub, LinkedIn and portfolio links.

The interview assessment and Interview Studio request camera/microphone permission only after the student selects **Allow access**. Access is optional, the browser stream is stopped immediately after permission is checked in this prototype, and text answers remain available.

## Integration architecture

`src/services/careerAI.ts` defines the contract for daily planning, roadmaps, coding feedback and ATS scoring. In production, call a protected Next/Vercel server route from this adapter, validate structured JSON responses, then persist role-scoped data in Supabase/PostgreSQL.

Suggested tables: `users`, `student_profiles`, `admin_profiles`, `colleges`, `student_skills`, `assessments`, `roadmaps`, `roadmap_tasks`, `coding_attempts`, `opportunities`, `applications`, `calendar_events`, `resumes`, and `announcements`.

## Security roadmap

Use Supabase Auth, Row Level Security keyed to `user_id`, and college-scoped admin authorization before enabling persistence. Keep OpenAI and code-runner credentials exclusively in server environments. The current practice evaluation is deterministic and therefore does not execute user code.
