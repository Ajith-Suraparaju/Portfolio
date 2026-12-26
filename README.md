<p align="center">
  <a href="https://ajithraju.com"><img src="og-image.png" alt="Ajith Raju, Agentic AI Engineer: AI agents that do real work, in production." width="820"></a>
</p>

<h1 align="center">ajithraju.com</h1>

<p align="center">
  Personal portfolio of <b>Ajith Raju</b>, Agentic AI Engineer.<br>
  Case studies, a live AI Playground and an AI assistant, in one fast HTML page.
</p>

<p align="center">
  <a href="https://ajithraju.com"><b>Visit the site</b></a> ·
  <a href="https://ai.ajithraju.com/chat"><b>Try the live AI Playground</b></a> ·
  <a href="https://www.linkedin.com/in/rajus75/">LinkedIn</a> ·
  <a href="https://github.com/Ajith-Suraparaju/ai-ecommerce">AI Playground code</a>
</p>

---

## About

I build agentic AI and LLM systems for finance and healthcare teams, where answers have to be accurate, secure and fast. This site shows that work: what I built, how I built it and the results.

| | |
|---|---|
| **Experience** | 6+ years in ML, data and AI engineering; 2.5 years in LLMs and agentic AI |
| **Current role** | Agentic AI Engineer, Cognizant |
| **Highlights** | 12 analyst workflows automated (~4 hours → under 20 minutes) · answer groundedness 72% → 91% · AI agents serving 400+ users |
| **Education** | PhD in Artificial Intelligence (in progress) · MS, Information Systems · BTech, Computer Science |
| **Certification** | Oracle Cloud Infrastructure Generative AI Professional |

## What's on the site

- **Selected work.** Three case studies, each with the problem, my role, an architecture diagram, how it was built, results and tech stack:
  - An enterprise agentic AI and RAG platform for a financial-services client
  - **Marketplace AI**, my PhD research project: LangGraph agents over 1M e-commerce orders
  - A fraud-detection ML platform
- **AI Playground.** Links to the live app plus step-by-step previews: a 3D vector-space view of retrieval, text-to-SQL and agent answers with their sources.
- **AI assistant.** A chat window that answers recruiter questions from my profile.
- **Experience, About, Skills, Education and Contact.** A contact form sends messages straight to my inbox.

## Marketplace AI, the live AI Playground

<p align="center">
  <a href="https://ai.ajithraju.com/chat"><img src="app-overview.jpg" alt="E-commerce AI Playground overview and architecture" width="820"></a>
</p>

An agentic assistant over a marketplace dataset of 1M orders across 8 tables. Ask a business question in plain English and it queries the data, searches store policies and runs ML models, then shows every step it took.

| | |
|---|---|
| <img src="app-chat.jpg" alt="An answer with real numbers and the 3D vector view" width="400"> | <img src="app-langgraph.jpg" alt="LangGraph multi-agent workflow with a human-approval path" width="400"> |
| An answer with real numbers and a 3D vector view | LangGraph multi-agent workflow with human approval |
| <img src="app-ml.jpg" alt="Delivery-time regression results and feature importance" width="400"> | <img src="app-finetuning.jpg" alt="LoRA fine-tuning results" width="400"> |
| Delivery-time model: 0.255-day error vs 2.51-day baseline | LoRA fine-tuning that trains only 0.54% of the weights |

**Stack:** LangGraph · LangChain · RAG (Chroma, FAISS) · DuckDB · scikit-learn · PyTorch · FastAPI (JWT) · MCP · LoRA / QLoRA · Gemini · OpenRouter · Streamlit · Docker

Code: [Ajith-Suraparaju/ai-ecommerce](https://github.com/Ajith-Suraparaju/ai-ecommerce)

## How this site is built

- **One self-contained `index.html`.** Plain HTML, CSS and JavaScript with no framework and no build step. Fonts come from Google Fonts.
- **Interactive pieces drawn in the browser.** The 3D vector view and snowfall are drawn on `<canvas>`, and the architecture diagrams are generated as SVG.
- **Fast on phones.** Animations run at 30 fps on screen-sized canvases and pause when off screen or when the tab is hidden.
- **Accessible.** Keyboard navigation, visible focus, a skip link and checked colour contrast. All motion stops for visitors who choose "reduce motion".
- **Search and sharing.** Open Graph and Twitter preview image, Person structured data, `sitemap.xml` and `robots.txt`.
- **Hosting.** GitHub Pages with a custom domain (`CNAME`) and DNS at GoDaddy.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole website |
| `app-*.jpg` | Screenshots of the live AI Playground |
| `og-image.png` | Link preview image for LinkedIn, X and messaging apps |
| `sitemap.xml`, `robots.txt` | Search engine files |
| `CNAME` | Connects the custom domain ajithraju.com to GitHub Pages |

## Run locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Settings

Settings sit at the top of the main `<script>` in `index.html`:

| Setting | What it does |
|---|---|
| `APP` | Link to the live AI Playground |
| `REPO` | Link to the AI Playground source code |
| `GH_USER` | GitHub username for the repo cards |
| `FORM_KEY` | Web3Forms access key for the contact form (public by design) |
| `ASSISTANT_API` | Optional address of a server-side assistant that keeps the LLM key off the page |
| `CF_BEACON` | Optional Cloudflare Web Analytics token |
| `QUOTES` | Testimonials (real quotes only) |

## Contact

Email **ajith1997raju@gmail.com**, connect on [LinkedIn](https://www.linkedin.com/in/rajus75/), or use the form at [ajithraju.com](https://ajithraju.com/#contact).
