# Fort St. George: AI Museum Guide

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

An interactive web guide to the **Fort St. George Museum in Chennai**, housed in India's first British fortress (1644). Visitors can chat with an AI guide, explore exhibits on a map and follow the fort's history on a timeline.

## Highlights

- **Answers visitor questions in real time** by streaming responses from a large language model through a Supabase Edge Function, so text appears as it is generated.
- **Keeps answers on topic** with a dedicated system prompt that focuses the guide on the fort, its collections and visitor information.
- **Covers 370+ years of history** in an interactive timeline of 14 key events, starting with the fort's founding in 1644.
- **Lets visitors explore the museum visually** with a clickable map of exhibit hotspots.
- **Supports light and dark mode** and a responsive layout built with Tailwind CSS and shadcn/ui components.

## Architecture

```text
React + TypeScript front end (Vite)
   │  user message
   ▼
Supabase Edge Function: museum-guide (Deno)
   │  system prompt + conversation history
   ▼
LLM chat completions API (streaming)
   │  server-sent events
   ▼
Chat UI renders tokens as they arrive
```

## Main components

| Component | Purpose |
|---|---|
| `ChatInterface` | Conversation UI with streaming responses and a typing indicator |
| `MuseumMap` / `ExhibitHotspot` | Interactive map of museum exhibits |
| `VirtualTimeline` | Timeline of key events in the fort's history |
| `HeroSection` | Landing section and introduction |
| `ThemeToggle` | Light / dark mode switch |
| `supabase/functions/museum-guide` | Serverless function that calls the LLM and streams the reply |

## Getting started

```bash
git clone https://github.com/itzRahulanand/fort-george-stories.git
cd fort-george-stories
npm install
```

Create a `.env` file with your Supabase project details:

```bash
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_PUBLISHABLE_KEY=your-publishable-key
VITE_SUPABASE_PROJECT_ID=your-project-id
```

Then start the development server:

```bash
npm run dev
```

Other scripts: `npm run build` (production build), `npm run lint`, `npm test` (Vitest).

## Tech stack

React · TypeScript · Vite · Tailwind CSS · shadcn/ui · Supabase Edge Functions (Deno) · Vitest

## About the museum

Fort St. George Museum displays colonial-era coins, weapons, uniforms, paintings and manuscripts. It is located on Rajaji Road, Chennai, and is closed on Mondays. Check the [official website](https://chennaimuseum.tn.gov.in) for current timings and ticket prices.
