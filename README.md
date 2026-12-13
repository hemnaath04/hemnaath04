<a href="https://www.hemnaath.tech"><img src="assets/skyline-2026-10.svg" width="100%" alt="Hemnaath Balasubramani, AI/ML engineer in Boston. An ASCII drawing of the Back Bay skyline across the Charles River at night, with lit windows, blinking aviation lights, a Red Line train on the Longfellow Bridge and lights shimmering on the water." /></a>

**AI/ML engineer. I build LLM systems and then try to break them.**

<p>
  <a href="https://www.hemnaath.tech"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-e3b341?style=flat-square&logo=safari&logoColor=0d1117" /></a>
  <a href="https://linkedin.com/in/hemnaath04"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-30363d?style=flat-square&logo=linkedin&logoColor=e6edf3" /></a>
  <a href="mailto:balasubramani.h@northeastern.edu"><img alt="Email" src="https://img.shields.io/badge/Email-30363d?style=flat-square&logo=gmail&logoColor=e6edf3" /></a>
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=hemnaath04&label=Profile+views&color=30363d&style=flat-square" />
</p>

> [!NOTE]
> **Looking for a Spring 2027 co-op, January to June.** Applied AI, LLM engineering, evals and reliability.
> Boston, MA · MS CS @ Northeastern Khoury · Co-op runs on CPT, so no sponsorship needed.

### Hey, I'm Hemnaath

I got into AI sideways. I spent about a year and a half at EPAM writing test automation for a ride-hailing fares engine, and near the end of it I moved onto a team building internal agents that wrote test cases from requirements docs. It was the first thing I'd worked on that *wrote* the artifacts instead of checking mine, and I couldn't stop thinking about it. So I moved into AI/ML full time.

The testing instinct came with me, and honestly it's the most useful thing I brought. Most LLM products put "be accurate" in the system prompt and hope for the best. I don't trust that. I'd rather write the check in code and let it fail loudly.

That's most of what I build now: agents that do real work, plus the scaffolding that catches them when they make things up. Everything below is deployed and running somewhere, not sitting in a notebook.

**Lately**
- 🏆 Winner, AssemblyAI TTS Hackathon (Nov 2026) with [Over the Phone](#-over-the-phone), a 4,400-transcript test of whether a voice agent's numbers survive a phone line.
- 🎓 TA for PHIL 5110 Responsible AI at Northeastern (Fall 2026): a 100+ student section, weekly grading and office hours.

**Jump to a project** → [job-os](#-job-os) · [Over the Phone](#-over-the-phone) · [RoleReveal](#-rolereveal) · [ClaimFarm](#-claimfarm) · [BedRocked](#%EF%B8%8F-bedrocked) · [evals and smaller builds](#-evals-and-smaller-builds)

## 💼 [job-os](https://jobs.hemnaath.tech)

> **A job tracker whose resume agent isn't allowed to lie about you.**

It finds the jobs, ranks them, then tailors your resume for the one you pick. It keeps a list of about 20,900 company boards on Greenhouse, Lever, Ashby and BambooHR, and an hourly scheduler rechecks the ones that are due and stores what it finds. A search reads that index in one query, usually under 300 ms. The live fan-out it replaced took 8 to 60 seconds and could download over 100 MB per search. Each posting gets scored against skills you've actually verified, so the list leads with what fits instead of what's newest. It also reads each posting for the things a fit score won't tell you: sponsorship, citizenship, clearance and export-control requirements, which is the difference between a role you might get and one you can't.

The tailoring is the part with teeth. Every claim the agent writes has to trace back to something you already verified. After generation, unverified numbers get stripped, entities that never appeared in your source facts get rejected outright, and a version can't be finalized until it clears a deterministic score with zero blocking issues.

**The part I'd talk about in an interview:** prompting the model to stay grounded didn't work reliably, so grounding became a validation pass the output has to survive. Same idea as a test suite gating a deploy, just pointed at a model. The scoring taught me the opposite lesson: my first version divided matched skills by the skills a posting named, which quietly gave a perfect score to any posting vague enough to name almost nothing. A mechanical engineering internship ranked above every AI role on the page. Cheap metrics fail in the direction that flatters them.

`Python` `FastAPI` `PostgreSQL` `Appwrite` `Claude` `Typst / LaTeX` `Docker`

[![Live](https://img.shields.io/badge/▶%20Try%20it%20live-e3b341?style=for-the-badge&logoColor=0d1117)](https://jobs.hemnaath.tech) &nbsp;[![Source](https://img.shields.io/badge/Source-30363d?style=for-the-badge&logo=github&logoColor=e6edf3)](https://github.com/hemnaath04/job-os)

## 📞 [Over the Phone](https://github.com/hemnaath04/over-the-phone)

> **Does a text-to-speech voice still say the hard parts right once the audio goes down a phone line?**

Winner at the AssemblyAI TTS Hackathon, solo. Voice agents talk to callers through 8 kHz phone audio, not the 24 kHz a TTS benchmark is usually heard at. I built 880 agent sentences, each around one hard entity (phone numbers, UK postcodes, prices, dates, emails), spoke them in four voices and ran them through five channel conditions: 4,400 transcripts, each traceable to its TTS and STT request.

**The part I'd talk about in an interview:** the phone line caused 0 of 880 failures. The text did. A UK date gets read as an American one even by British voices, and the transcriber turned 7,900.99 into 7,999.99, which a second, independent listener confirmed. A small rewrite layer, Speakable, raised intact entities from 96.8% to 99.1%. One rule from the official prompting guide made things worse, so I measured it and took it out.

`Python` `AssemblyAI TTS + STT` `Whisper` `G.711 mu-law`

[![Source](https://img.shields.io/badge/Source-30363d?style=for-the-badge&logo=github&logoColor=e6edf3)](https://github.com/hemnaath04/over-the-phone)

## 🔍 [RoleReveal](https://chromewebstore.google.com/detail/oplfnlcnahoijcflpjjncplkoakdpobb)

> **Chrome extension that scores any job posting against your resume, inline.**

Open a posting, see a fit score and a breakdown without leaving the page. Your name, email, phone and links get masked out before anything is sent to the model, so the scoring happens on skills and experience only. Calls go through a small proxy I run on Vercel Edge, so no API key ships inside the extension.

**The part I'd talk about in an interview:** the privacy layer wasn't a feature request, it was the constraint that made me redesign what actually gets sent. Your resumes stay in the browser's local storage, and only the masked text needed for scoring ever leaves the device.

`TypeScript` `Chrome MV3` `Vercel Edge` `LLM APIs`

[![Install](https://img.shields.io/badge/▶%20Install%20it-e3b341?style=for-the-badge&logoColor=0d1117)](https://chromewebstore.google.com/detail/oplfnlcnahoijcflpjjncplkoakdpobb) &nbsp;[![Source](https://img.shields.io/badge/Source-30363d?style=for-the-badge&logo=github&logoColor=e6edf3)](https://github.com/hemnaath04/rolereveal)

## 🌾 [ClaimFarm](https://claimfarm-dashboard.vercel.app)

> **A farmer sends a photo of a damaged crop on WhatsApp. It comes out the other end as a filed insurance claim.**

Built with a team for the Qwen Cloud hackathon (Track 4). The pipeline cross-checks the claim against weather data for that location and date, runs photo forensics to catch reused or edited images, and hands a human adjuster a scored case instead of a raw photo.

**The part I'd talk about in an interview:** the whole thing is a fraud-detection problem wearing a UX costume. The interesting work was deciding what the model is allowed to decide versus what a deterministic check has to settle before a human ever sees it.

`Python` `Qwen-VL` `vector search` `Open-Meteo` `Vercel`

[![Live](https://img.shields.io/badge/▶%20See%20it%20live-e3b341?style=for-the-badge&logoColor=0d1117)](https://claimfarm-dashboard.vercel.app) &nbsp;[![Source](https://img.shields.io/badge/Source-30363d?style=for-the-badge&logo=github&logoColor=e6edf3)](https://github.com/hemnaath04/claimfarm)

## 🗺️ [BedRocked](https://sewershed-bedrocked.vercel.app)

> **Which of Somerville's 2,404 combined-sewer segments should the city dig up first?**

Joins municipal GIS sewer data to street-scan road-condition data, then scores every segment for dig-readiness so the city can sequence repaving and sewer work together instead of tearing up the same street twice. Built with a team at the Cyvl x Autodesk x NVIDIA x City of Boston Physical-AI Hackathon, June 2026.

**The part I'd talk about in an interview:** two datasets that don't share a key. Getting a defensible spatial join between them was 80% of the work, and the scoring was the easy part after that.

`Python` `shapely` `GeoJSON` `MapLibre` `Vercel`

[![Live](https://img.shields.io/badge/▶%20See%20it%20live-e3b341?style=for-the-badge&logoColor=0d1117)](https://sewershed-bedrocked.vercel.app) &nbsp;[![Source](https://img.shields.io/badge/Source-30363d?style=for-the-badge&logo=github&logoColor=e6edf3)](https://github.com/hemnaath04/bedrocked)

## 📦 Evals and smaller builds

Each one is live or has its code and numbers public.

**[RecordRoute evaluation](https://github.com/hemnaath04/recordroute-eval)** · AI for Impact · Nov 2026<br>
Can software route a public records request to the right city department, and how many could it sort with no person involved? Tested on 10,398 New Orleans and 31,651 Vermont requests, split by date with test answers sealed. Always guessing "Fire Department" already scores 76.4% in New Orleans, so the results are split by request mix: routine requests sort safely (87 to 97% at under 1% error), varied ones don't yet. The whole-office simulation failed its own pre-set check, so I dropped that claim.<br>
`Python` `scikit-learn` `fine-tuned open models` `Claude`

**[Early-Signal Radar](https://hemnaath04.github.io/early-signal-radar/)** · Dec 2026<br>
Finds big home projects in public records before a building permit exists, and measures whether each AI step is worth paying for. On 400 real Boston permits scored against the City's own declared cost, a cheap model beat the SQL rules (F1 about 0.70 vs 0.62) for $0.06 per 1,000 permits. An agent writes each lead's brief, and code then checks every number in it against what the tools returned. [Source ↗](https://github.com/hemnaath04/longfellow-early-signal-radar)<br>
`Python` `FastAPI` `SQLite` `MapLibre`

**[LecRec](https://github.com/hemnaath04/LecRec)** · macOS menu bar app · Sep 2026<br>
One button records a lecture, transcribes it on the Mac and writes a cross-checked note to Notion through a sandboxed agent run. On a 72-minute lecture where Whisper small marked 97% of the audio as non-English, the on-device model I switched to recovered 6,147 words at a third of the size. [Release v0.1.0 ↗](https://github.com/hemnaath04/LecRec/releases/tag/v0.1.0)<br>
`Swift` `AppKit` `on-device speech` `Notion MCP`

**[Site Safety Watch](https://site-safety-watch.vercel.app)** · Dell x NVIDIA local-AI hackathon, team lead · Oct 2026<br>
An always-on agent that watches site cameras for blocked fire exits and posts Slack alerts citing the OSHA rule, with every model running on one Dell Pro Max GB10. Under load it kept 24 cameras checked about every seven seconds. [Source ↗](https://github.com/hemnaath04/site-safety-watch)<br>
`Python` `vLLM` `Qwen3.6` `RT-DETR` `NemoClaw` `Slack`

**[Canary Pact](https://canary-pact-web.vercel.app)** · Glasswing Ventures Test Flight, team of four · Sep 2026<br>
A company modeled as a graph, so LLM department agents and a challenger can stress-test a proposed cost cut while deterministic code does every calculation and a person signs off. I owned the backend: contracts, LangGraph orchestration, the eval harness and the FastAPI service. [Source ↗](https://github.com/all3n2601/glasswing-canary-pact)<br>
`Python` `LangGraph` `FastAPI` `Postgres`

**[RxGene](https://github.com/hemnaath04/rxgene)** · Hackachusetts 2026, team · Oct 2026<br>
A check that runs before a prescription is written: it rereads a patient's genetic test results against CPIC guidelines and their current medications, so it catches a normal metabolizer who behaves like a poor one because of another drug. The LLM extracts and explains; a rule engine decides. Synthetic data only.<br>
`CPIC rules` `CDS Hooks` `LLM extraction`

**[Binder](https://binder-care.vercel.app)** · built for the WebMCP Challenge · Aug 2026<br>
A caregiver workspace that reads four separate patient portals over cross-origin WebMCP and flags drug conflicts none of them can see alone. Every write is staged and waits for a person to approve it. All patient data is invented. [Source ↗](https://github.com/hemnaath04/binder)<br>
`WebMCP` `JavaScript` `Vercel`

---

### What I actually use

**Every day** Python · FastAPI · LangGraph · PostgreSQL · Docker
**Languages** Python · Java · Go · SQL · Bash
**AI/ML** LLM orchestration · agentic systems · MCP · RAG and vector retrieval · evaluation harnesses · vLLM · speech (TTS / STT)
**Comfortable with** MongoDB · async SQLAlchemy · Appwrite · Supabase (hosted Postgres) · Cloudflare R2 · Vercel / Heroku · Sentry

### Before this

**EPAM Systems.** Software engineer on test automation, Jul 2024 to Dec 2025. On a global ride-hailing fares platform I wrote Java and then Go test suites against mostly gRPC services, kept the CI pipelines green, fixed 20+ flaky tests running below 95% stability, and took an on-call shift every 15 days. Then, with a team, I designed and built agents, pipelines and MCP components on EPAM's ELITEA platform that cut writing a feature's test cases from 2 to 3 days by hand to about 3 hours.

**Northeastern University.** MS Computer Science, Khoury College, Jan 2026 to May 2028. This fall: NLP (CS 6120) and information retrieval (CS 6200), plus a TA role in PHIL 5110 Responsible AI.

### Talk to me

I'm after a **Spring 2027 co-op** in applied AI or LLM evaluation. If that's something you're hiring for, or you just want to argue about whether prompt-based guardrails count as guardrails, email me.

📧 **balasubramani.h@northeastern.edu** · [LinkedIn ↗](https://linkedin.com/in/hemnaath04) · [hemnaath.tech ↗](https://www.hemnaath.tech)
