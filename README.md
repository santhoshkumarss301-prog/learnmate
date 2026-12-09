# LearnMate — Advanced Study Workspace

A responsive, browser-based student learning workspace with a dashboard, topic guides, revision tools, quizzes, study planning, analytics, themes, and local data backup.

## Features

- Responsive desktop, tablet, and mobile navigation.
- Light and dark themes.
- Topic explorer with structured learning guides and built-in examples for C programming, algorithms, physics, chemistry, and mathematics.
- Notes studio with saved notes, plain-text import, local summaries, flashcards, and text export.
- Subject-based practice quizzes with instant explanations and score history.
- Study planner with due dates, subjects, completion tracking, and task filters.
- Focus timer with 25-minute, 45-minute, and short-break presets.
- Learning analytics, subject performance summaries, and quiz history export.
- Global page search (Ctrl+K / Cmd+K).
- JSON backup and restore for locally stored study data.

## Live demo

After GitHub Pages is enabled and deployment succeeds:
https://santhoshkumarss301-prog.github.io/learnmate/

## Run locally

Open `index.html` in a modern browser. No build step or package manager is required.

## GitHub Pages deployment

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** if using the included workflow, or **Deploy from a branch** and choose `main` / `/(root)`.
3. Save and wait for the deployment workflow to finish.
4. Open the Pages URL shown in repository settings.

## Data and privacy notes

- LearnMate is currently a static front-end application. There is no account system or cloud sync.
- Notes, tasks, preferences, and quiz history are stored in the browser's local storage.
- Use **Settings & data → Export all data** to create a JSON backup before switching browsers or clearing site data.
- Topic explanations and quizzes use built-in sample content. No live AI service is connected.
- Notes summarisation is a lightweight local extractive helper; it is not an AI-generated summary.
- Do not put API keys or other secrets in `index.html`. A future AI tutor needs a secure server-side endpoint and environment variables.
