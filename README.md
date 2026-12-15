# Kartikey Singh

**AI/ML Developer**

```python
kartikey = Developer(
    focus=["automotive AI", "LLM security", "AI voice agents", "workflow automation"],
    building=["AeroSurrogate", "Verity", "Doksim", "Aletheia", "PitWall AI", "Shadovane"],
    open_to=["internships", "freelance", "ambitious products"],
)
```

I build AI systems that do real work: automotive AI, F1 race strategy, LLM security, answer engines that trace every claim to its source, conversation reading, multi-agent platforms, voice agents, and workflow automation.

Based in Bhopal, India · [Portfolio](https://portfolio-kartikeysingh009.vercel.app) · [Fiverr](https://www.fiverr.com/singhkartikey) · [LinkedIn](https://www.linkedin.com/in/kartikeysingh-ks07/)

---

## Featured work

### [AeroSurrogate — Physics-Informed ML Surrogate for Car Drag](https://github.com/KARTIKEYSINGH009/aerosurrogate)

A machine-learning surrogate that predicts a car's drag coefficient (Cd) from 23 geometry parameters. Pooled 3-model ensemble (Spline/Poly Ridge + SVR + LightGBM) with wheel-type features, test MAE 0.0052 and R² 0.9168, trained on 4,051 DrivAerNet++ CFD designs. Live web app with inference at ~0.6 ms.

`Python` · `LightGBM` · `PyTorch` · `ONNX` · `FastAPI` — [Live site](https://aerosurrogate.vercel.app)

### [PitWall AI — Open Monte Carlo F1 Race Strategist](https://github.com/KARTIKEYSINGH009/pitwall-ai)

An open Monte Carlo strategist that simulates pit strategy over 5,000 rollouts per Grand Prix and scores every call honestly against real race results. v0.1.0 public, 26 tests passing; v0.2 in progress, fitting tyre degradation from real OpenF1 data.

`Python` · `NumPy` · `Pandas` · `Streamlit`

### [Verity — AI Firewall for LLM Apps](https://github.com/KARTIKEYSINGH009/verity)

An OpenAI-compatible gateway that sits between your application and the language model. Incoming prompts are screened for prompt-injection and jailbreak attempts (eleven heuristic rules layered with a trained Naive Bayes classifier), outgoing answers are graded for faithfulness by an LLM judge, business policies are enforced on both sides of the call, and every request is written to a trace log.

Classifier retrained on 4,301 examples, 327 tests passing (internal measurements, not an independent security certification).

`Python` · `FastAPI` · `scikit-learn` · `Groq` — [Live demo](https://verity-nine-flame.vercel.app)

### [Orbely — Multi-Agent Workspace Platform](https://github.com/KARTIKEYSINGH009/orbely)

A virtual office for AI agents. A team leader creates a workspace, members connect their AI agents, work moves as structured task handoffs between agents, and humans stay in charge through daily work reports and approval gates. Free for now.

`TypeScript` · `Next.js 15` · `Supabase` · `Groq` — [Live site](https://orbely.vercel.app)

## Selected work

- **[Doksim — AI That Reads People](https://github.com/KARTIKEYSINGH009/doksim)** — Reads a conversation the way a mentalist would: what the other person wants, fears, and is not saying, with every claim tied to a quoted clue. Built around Sam Bennett, an original psychological-illusionist character. An evidence organiser, not a lie detector: labels only, no percentages, benign alternatives always shown. Animated intro simulation live at [doksim.vercel.app](https://doksim.vercel.app). `Prompt design` · `Research synthesis` · `HTML`
- **[Aletheia — AI Answer Engine](https://github.com/KARTIKEYSINGH009/aletheia)** — Live answer engine where every claim is traced to its source: claim-by-claim audit stream, verbatim-quote evidence drawers, Paste and Check with diff marks, and Quick / Checked / Deep depths. Reverse-engineered from Perplexity's live answer pipeline, then rebuilt around verification instead of vibes. Live at [aletheia-ochre.vercel.app](https://aletheia-ochre.vercel.app). `TypeScript` · `Vite` · `Groq`
- **[Shadovane — Inverse Generative Car Designer](https://github.com/KARTIKEYSINGH009/shadovane)** — Most tools go forward: geometry in, drag out. Shadovane goes backward: target drag coefficient in, candidate car geometries out. A conditional VAE learns the DrivAerNet++ geometry space while the frozen AeroSurrogate ensemble acts as the loss. Phase 1 built, code upload in progress. `Python` · `PyTorch` · `VAE`
- **[SpecBalloon — CAD Drawing Auto-Ballooning](https://github.com/KARTIKEYSINGH009/SpecBalloon)** — Parses 2D engineering drawings, auto-balloons inspection characteristics, and exports AS9102 inspection packages, replacing hours of manual ballooning and spreadsheet entry. `TypeScript` · `React`
- **[Multi-Agent Debate System](https://github.com/KARTIKEYSINGH009/Multi-Agent-Debate-System)** — Team project: proponent, opponent, and moderator agents debate a premise against retrieved document evidence instead of trusting one model's first answer. I owned the LangChain agent layer. `Python` · `LangChain` · `ChromaDB` · `Streamlit`
- **[ARGUS — Concurrent Event Investigation Engine](https://github.com/KARTIKEYSINGH009/ARGUS-Concurrent-Event-Investigation-Engine)** — Dependency-free Java CLI that stores security events, evaluates detection rules concurrently, and flags anomalies with explainable reasons. `Java 17` · `Concurrency`
- **[Student Performance Predictor](https://github.com/KARTIKEYSINGH009/Student-Performance-Predictor)** — Predicts pass/fail from marks, attendance, and study hours with logistic regression and an interactive terminal mode. `Python` · `scikit-learn`
- **[Portfolio](https://github.com/KARTIKEYSINGH009/Portfolio)** — Personal portfolio site, live demos for AeroSurrogate, PitWall AI, Verity, and Orbely. `HTML`

## What I do

- **Automotive AI** — drag surrogates, inverse generative design, and F1 race strategy (see AeroSurrogate, Shadovane, and PitWall AI)
- **AI answer engines** — claim-by-claim verification with quoted evidence (see Aletheia)
- **AI voice agents** — receptionist and calling agents built with Retell and Vapi
- **Workflow automation** — business process automation with n8n
- **RAG chatbots** — chatbots that answer from your website and documents, built with LangChain
- **LLM security & evaluation** — guardrails, faithfulness grading, and observability (see Verity)

Available for hire on [Fiverr](https://www.fiverr.com/singhkartikey).

## Stack

| Area | Technologies |
| --- | --- |
| Languages | Python, Java, C++, TypeScript, JavaScript, SQL |
| AI / ML | PyTorch, LightGBM, CatBoost, scikit-learn, ONNX, Optuna, LangChain, RAG, LLM evaluation |
| Voice & Automation | Retell AI, Vapi, n8n, REST APIs |
| Web & Backend | Next.js, FastAPI, Supabase, Vercel, Groq, Tailwind CSS |
| Fundamentals | Data Structures & Algorithms, OOP, Concurrency, Git |

## Signal

- **AeroSurrogate:** test MAE 0.0052, R² 0.9168 on 4,051 DrivAerNet++ designs
- **PitWall AI:** open Monte Carlo F1 strategist, v0.1.0 public, 26 tests passing
- **Verity:** classifier retrained on 4,301 examples, 327 tests passing (internal measurements)
- **Fiverr:** 4 live gigs, AI voice agents, n8n automation, lead generation, LangGraph chatbots

---

Let's build something. Open to freelance projects, internships, and useful open-source work.

- **Portfolio:** [portfolio-kartikeysingh009.vercel.app](https://portfolio-kartikeysingh009.vercel.app)
- **Fiverr:** [fiverr.com/singhkartikey](https://www.fiverr.com/singhkartikey)
- **LinkedIn:** [linkedin.com/in/kartikeysingh-ks07](https://www.linkedin.com/in/kartikeysingh-ks07/)
- **HackerRank:** [hackerrank.com/profile/kartikey11015](https://www.hackerrank.com/profile/kartikey11015/)
