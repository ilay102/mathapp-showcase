# MathPad — Handwritten Math Practice

MathPad is a tablet first web notebook for working through university math problems by hand. A student writes a problem and their solution, submits it for checking, and receives feedback aimed at the first incorrect step with progressive hints.

## Features

- Stylus canvas built with `perfect-freehand`, Pointer Events, and pressure aware strokes.
- AI assisted work checking and hint generation through server routes.
- OCR through configured Claude or Gemini providers or a Python Pix2Text sidecar.
- A SymPy post-check that can recognize algebraically equivalent final answers after AI grading.
- Notebook and page views with authentication and storage integration.
- A labeled evaluation harness for checking feedback behavior.

The project also includes practice, exam, and dashboard routes.

## Tech stack

Next.js 15, React 19, TypeScript, Tailwind CSS, `perfect-freehand`, configured Claude or Gemini OCR providers, a Python Pix2Text sidecar, and Supabase for authentication and notebook data. The app also includes model provider integrations for AI feedback.

## Architecture

```mermaid
flowchart LR
  A[Tablet canvas] --> B[Next.js application]
  B --> C[Work checking API]
  C --> D[OCR service when needed]
  C --> E[Model provider]
  B --> F[Supabase auth and notebooks]
  C --> G[Feedback and progressive hints]
```

The OCR route selects a configured provider, while Supabase supports authenticated notebooks and pages.

Public showcase repository. Source code is maintained privately.
