# Roast My Resume/Code

An AI tool that gives blunt, personality-driven critique instead of generic scoring — built for virality and genuine usefulness.

## Components

Input Handler – Accepts resumes (PDF/DOCX), code files, pasted code, or GitHub links.

Parser – Extracts text from resumes and analyzes code structure.

AI Critique Engine – Generates funny and personalized roast-style feedback using an LLM.

Scoring Module – Assigns a humorous score based on predefined rules and AI analysis.

Frontend – Provides a simple interface for uploading files and viewing results.

## Architecture

- Build the upload interface accepting resume files or code snippets/GitHub repo links.

- Build the parser layer: extract raw text from resumes, extract code structure (functions, variable names, comments) for code roasts.

- Design the "roast persona" prompt — a carefully engineered system prompt that makes the LLM blunt, funny, and specific rather than generic.

- Integrate an LLM API (GPT/Claude/Gemini) to generate the critique based on parsed content.

- Add a satirical scoring mechanic (e.g., "Corporate Cringe Score: 8/10") using simple heuristics combined with LLM output.

- Build a shareable output card (image or styled text) so users can post their roast on social media — this drives the virality angle.

- Add a "constructive mode" toggle that gives genuinely useful feedback alongside the roast, so it's not just entertainment.

- Deploy as a simple web app with a clean, meme-friendly UI.
