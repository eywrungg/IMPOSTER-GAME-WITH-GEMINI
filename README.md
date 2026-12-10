# Imposter — Gemini Word Game

A browser-based social deduction game in which most players know a secret word and the imposters receive only a hint. Players discuss their clues and vote to identify the imposters.

## Features
- Player entry and configurable game settings.
- Category selection and AI-generated custom word packs.
- Private role reveal, timed discussion and voting.
- Gemini-generated words, descriptions and hints, with fallback words for supported packs.
- Screen-based game flow and end-of-round results.

The source includes local, online and AI mode identifiers; networked multiplayer is not verified and is not advertised as a supported feature.

## Technology
React 19, TypeScript, Vite, Tailwind CSS 4 and Google Gemini API.

## Getting started
```bash
cd my-app
npm install
npm run dev
```

AI generation reads `VITE_GEMINI_API_KEY` from Vite environment configuration. This value is exposed to browser code; use a server-side proxy for a publicly deployed app instead of placing a private key in the client. Gemini model availability may change. Supported fallback packs can work without AI access.

## Scripts
```bash
npm run lint
npm run build
npm run preview
```

## Source structure
`my-app/src/App.tsx` coordinates the game screens. The role assignment, timer, voting and word selection components implement the round flow; `geminiService.ts` handles word generation.

**Author:** [Charles Alcebar](https://github.com/eywrungg)
