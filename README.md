# Divya Nambur G – AI Portfolio

A personal portfolio with an AI assistant: visitors ask questions ("What projects have you built?", "Have you used Spring Boot?") and get answers written by an LLM from the content of the site.

**How it works**

```
Browser (GitHub Pages)                       Cloudflare Worker                 Groq
index.html ── question + page content ──▶  worker/worker.js  ── prompt ──▶  Llama model
   ▲          (retrieval, in the browser)    keeps API key secret,             │
   └──────────── answer ◀─────────────────── grounding rules, limits ◀────────┘
```

- **Retrieval:** the page turns its own content (projects, experience, skills, education, facts) into chunks. While the site is small, it sends all of them; once it grows past ~7,000 characters, a keyword retriever picks the most relevant chunks for each question.
- **Generation:** the Worker adds a system prompt that only allows answers from that content, then calls Groq.
- **Safety:** the API key lives only in the Worker. The Worker only accepts requests from your site, caps message and context size, limits answer length and tells the model to ignore prompt-injection attempts.
- **Fallback:** if the Worker isn't set up or is down, the chat still answers with built-in responses from the page content.

## Step 1: Put the site on GitHub Pages

1. On GitHub, create a **public** repository named exactly `DivyaNamburG.github.io`.
2. Upload everything in this folder: `index.html`, `resume.pdf`, `photo.jpg`, `memoji.png`, `og.png`, `README.md` and the `worker` folder.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. In a minute or two the site is live at `https://divyanamburg.github.io`.

The chat already works at this point, using the built-in answers.

## Step 2: Turn on the AI (free)

1. **Get a Groq API key:** sign up at [console.groq.com](https://console.groq.com), open **API Keys**, create a key and copy it. Never paste it into `index.html` or commit it to GitHub.
2. **Create the Worker:** sign up at [dash.cloudflare.com](https://dash.cloudflare.com), go to **Workers & Pages → Create → Create Worker**, give it a name such as `divya-portfolio-chat`, and deploy the starter.
3. **Add the code:** click **Edit code**, replace everything with the contents of `worker/worker.js`, and click **Deploy**.
4. **Add the key:** in the Worker, go to **Settings → Variables and Secrets → Add**, choose type **Secret**, name `GROQ_API_KEY`, paste the key, and save.
5. **Connect the site:** copy the Worker's URL (like `https://divya-portfolio-chat.<your-name>.workers.dev`) and paste it into `chatEndpoint` in `index.html`:

   ```js
   chatEndpoint: "https://divya-portfolio-chat.your-name.workers.dev",
   ```

   Commit the change. The note under the chat changes to say answers are AI-written.

**If the model is retired:** Groq occasionally retires models. If chat answers stop and the Worker logs show a "model" error, pick a current model from [console.groq.com/docs/models](https://console.groq.com/docs/models) and add a variable named `MODEL` with that ID.

**Testing locally:** the Worker only accepts requests from `https://divyanamburg.github.io`. To test from another address, add a variable `ALLOWED_ORIGINS` with both addresses separated by a comma.

## The colorful cursor effect

Moving the mouse paints soft pastel swirls using a small WebGL fluid simulation. It sleeps a few seconds after the mouse stops, and it's switched off on phones, on devices without WebGL, and for visitors who turn on "reduce motion". To tune it, edit `CFG` near the bottom of `index.html` (`OPACITY` for strength, `CURL` for swirliness, `DENSITY_DISSIPATION` for how fast colors fade).

## Add or change content

Everything lives in the `SITE` object in `index.html`, between `EDIT YOUR CONTENT HERE` and `END OF CONTENT`. The page and the AI both read from it, so the assistant can talk about anything you add.

### Add a project

Copy one block inside `projects: [ ... ]`, paste it at the top (newest first) and edit it. It shows up as a card in the chat's **Projects** carousel, and clicking the card opens the details.

```js
{
  title: "Multi-Agent Financial Research Assistant",
  short: "Research Agent",            // big name on the card
  category: "AI Agents",              // small label above it
  summary: "Agents that plan, retrieve from SEC filings and check their own answers.",
  status: "In progress",              // optional; delete when finished
  bullets: [
    "Built ...",
    "Improved answer accuracy from X% to Y% on a Z-question eval set ..."
  ],
  tags: ["LangGraph", "FastAPI", "Qdrant", "Agents"],   // first four appear on the card
  repo: "https://github.com/DivyaNamburG/your-repo",
  demo: "",
  // gradient: "linear-gradient(165deg,#07122b 0%,#1d4ed8 100%)"   // optional custom card color
},
```

### How the chat works

- The first question or button opens the full-screen chat. Each new answer **replaces** the previous one, like the reference site.
- **Me, Projects, Experience, Skills, Contact** ask a question for you ("What projects have you built?"), then show the matching cards. Once the AI is connected, an AI-written answer appears under the cards too.
- **Typed questions** about a topic ("How can I reach you?", "What's your GPA?") open the matching cards. Specific questions ("Have you used Spring Boot?") get a written answer: from the AI once it's connected, and from your site content until then.
- The **…** button shows extra questions; edit them in `moreQuestions`.
- Clicking your small avatar at the top goes back to the home page.
- Links like `https://divyanamburg.github.io/?query=Projects` or `?query=Do%20you%20know%20Python` open straight into the chat. Use them in emails or on LinkedIn.

### Teach the assistant more about you

Add true sentences to `facts`, for example what you're learning now or the kind of team you want to join. The assistant won't answer questions about anything that isn't written down.

### Add your Memoji and photo

- **Memoji** (home page and small avatar in the chat): upload a PNG with a transparent background, e.g. `memoji.png`, and set `avatar: "memoji.png"`.
- **Photo** (the big picture on the "Me" card): upload e.g. `photo.jpg` and set `photo: "photo.jpg"`.

Until you add them, your initials are shown.

### Update the resume

Replace `resume.pdf` with the new file, keeping the same name.
