# Inter-College website

Single-page website for Inter-College, a test-prep academy in Hyderabad offering JEE Advanced, JEE Main, NEET and a long-term foundation course.

**Live:** https://intercollege-website.vercel.app

## What's in it

- One page covering results, programs, faculty, campus and counselling
- **FutureMap AI**: a chat advisor powered by Groq
- **Voice**: a voice assistant and text-to-speech using ElevenLabs

## Stack

Next.js, TypeScript, Tailwind CSS, Framer Motion, Groq, ElevenLabs.

## Run locally

```bash
npm install
npm run dev
```

Create `.env.local`:

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Chat advisor |
| `NEXT_PUBLIC_GROQ_MODEL` | Groq model for the chat |
| `ELEVENLABS_API_KEY` | Voice features (server only, never commit it) |
| `NEXT_PUBLIC_ELEVENLABS_AGENT_ID` | Voice assistant agent |
| `NEXT_PUBLIC_ELEVENLABS_VOICE_ID` | Text-to-speech voice |
