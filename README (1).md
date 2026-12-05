# Divya Nambur G – AI Portfolio

**Live site: [divyanamburg.github.io](https://divyanamburg.github.io)**

An interactive portfolio you can talk to. Instead of scrolling through sections, visitors ask questions ("What projects have you built?", "Have you used Spring Boot?") and a small retrieval-augmented generation (RAG) assistant answers from my real experience, projects and skills.

![Portfolio home page](screenshot.png)

## Features

- **AI assistant grounded in my content.** Answers come only from the facts on the site. The model is told to copy numbers exactly, never invent experience, and say so when something isn't covered.
- **Rich answer cards.** Quick questions (Me, Projects, Experience, Skills, Fun, Contact) show visual cards, with an AI-written answer underneath.
- **Graceful fallback.** If the AI is unavailable, a built-in intent router and keyword retriever still answer common questions from the same content.
- **Model fallback.** The backend tries several Groq models in order and uses the first one the account can access.
- **Interactive design.** WebGL fluid-simulation cursor effect, word-by-word answer reveal, touch support on phones, responsive down to phone screens, and support for "reduce motion".
- **Shareable questions.** Links like `?query=Projects` open straight into a specific answer.

## How it works

```
Browser (GitHub Pages)                         Cloudflare Worker                   Groq
index.html ── question + retrieved context ──▶ worker/worker.js ── prompt ──▶ LLM (Llama / GPT-OSS)
   ▲                                             • API key kept server-side          │
   │                                             • origin allow-list                 │
   └──────────────── grounded answer ◀────────── • input and size limits ◀──────────┘
                                                 • grounding system prompt
```

1. **Knowledge base:** the site turns its own content (projects, experience, skills, education, interests) into small text chunks.
2. **Retrieval:** while the knowledge base is small, every chunk is sent as context. Past about 7,000 characters, a keyword retriever picks the most relevant chunks for each question.
3. **Generation:** a Cloudflare Worker adds a strict system prompt and calls Groq. Only the Worker holds the API key; the browser never sees it.
4. **Safety:** the Worker accepts requests only from this site, caps message count and length, limits answer length, and tells the model to ignore prompt-injection attempts.

## Tech stack

| Layer | Tools |
|---|---|
| Front end | HTML, CSS, vanilla JavaScript, WebGL (GLSL shaders) |
| AI backend | Cloudflare Workers (serverless JavaScript) |
| LLM | Groq API (Llama 3.3 70B, with GPT-OSS and Llama 3.1 fallbacks) |
| Hosting | GitHub Pages |

There's no framework or build step: the site is a single `index.html`, which keeps it fast and easy to read.

## Repository contents

| File | Purpose |
|---|---|
| `index.html` | The whole site: content, layout, chat logic, retriever and fluid effect |
| `worker/worker.js` | Cloudflare Worker that calls the LLM securely |
| `resume.pdf` | My resume |
| `photo.jpg`, `memoji.png` | Profile images |
| `og.png` | Preview image for link sharing |
| `screenshot.png` | Screenshot used in this README |

## Run your own

1. **Front end:** fork this repo, edit the `SITE` object in `index.html` (between `EDIT YOUR CONTENT HERE` and `END OF CONTENT`), and turn on GitHub Pages under **Settings → Pages** (deploy from the `main` branch).
2. **Backend:** create a Worker in Cloudflare, paste in `worker/worker.js`, and add a secret named `GROQ_API_KEY` with a key from [console.groq.com](https://console.groq.com). Optional variables are `ALLOWED_ORIGINS` (comma-separated site addresses) and `MODEL` (a Groq model to try first).
3. **Connect them:** put the Worker URL in `chatEndpoint` inside `index.html`.

Both Groq and Cloudflare Workers have free tiers that cover a personal portfolio.

## Contact

- **Email:** dgovinda@mail.yu.edu
- **LinkedIn:** [linkedin.com/in/divyanamburg](https://www.linkedin.com/in/divyanamburg/)
- **GitHub:** [github.com/DivyaNamburG](https://github.com/DivyaNamburG)
