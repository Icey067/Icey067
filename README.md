<p align="center">
  <picture><source media="(max-width: 760px)" srcset="./assets/hero-sm.svg"><img src="./assets/hero.svg" width="100%" alt="Aaditya Nath · Python backend and ML systems · SRM Delhi-NCR, class of 2028 · Open to remote internships"></picture>
</p>

<p align="center">
  <a href="https://icey-portfolio.vercel.app/"><picture><source media="(max-width: 760px)" srcset="./assets/portfolio-sm.svg"><img src="./assets/portfolio.svg" alt="Portfolio"></picture></a>&nbsp;<a href="https://icey-portfolio.vercel.app/Aaditya-Nath-Resume.pdf"><picture><source media="(max-width: 760px)" srcset="./assets/resume-sm.svg"><img src="./assets/resume.svg" alt="Résumé"></picture></a>
  <a href="https://www.linkedin.com/in/icey07/"><picture><source media="(max-width: 760px)" srcset="./assets/linkedin-sm.svg"><img src="./assets/linkedin.svg" alt="LinkedIn"></picture></a>&nbsp;<a href="mailto:aaditya006nath@gmail.com"><picture><source media="(max-width: 760px)" srcset="./assets/email-sm.svg"><img src="./assets/email.svg" alt="Email"></picture></a>
</p>

I'm **Aaditya**, a computer science student at SRM University, Delhi-NCR, graduating in 2028. I build Python APIs and ML systems. I like tracking down what happens when two writes race, a model gets an unexpected input, or a service slows down under load.

## `~/` Open source maintainership

**Open Source Maintainer · December 2026 – Present**

- **[fullstack-audit](https://github.com/Kuldeeep18/fullstack-audit-skill)** — AI coding-agent tooling for web application audits and development. Improved CI validation, packaging, frontmatter parsing, SARIF and local file checks in [PR #86](https://github.com/Kuldeeep18/fullstack-audit-skill/pull/86), with 32 regression tests.
- **[NextHire AI](https://github.com/Kuldeeep18/NextHireAi)** — Flask-based career intelligence project for résumé analysis, role matching and interview preparation. Supporting repository maintenance and ongoing development.

## `~/` Featured projects

### [Sentinel](https://github.com/Icey067/realtime-mlops-anomaly-detection) · Transaction anomaly detection

I trained a PyTorch autoencoder on 199,020 normal card transactions and served it with FastAPI and ONNX Runtime. A Redis Streams consumer validates events and triggers retraining on drift. A validation gate rejects models with higher error.

<picture><source media="(max-width: 760px)" srcset="./assets/metrics-sm.svg"><img src="./assets/metrics.svg" width="100%" alt="Local single-worker load test with 10 concurrent users and no failures. 1,982 requests per second at 3 ms p95 latency. Held-out ROC-AUC 0.94, recall 81.7%, precision 32.1%."></picture>

On a test set of 42,648 normal and 492 fraudulent transactions, Sentinel caught **402 of 492 fraud cases**. About **one in three alerts** was a true positive. In a local test with **10 concurrent users and one worker**, Sentinel handled **1,982 req/s** with no failures. [Explore the evaluation and architecture →](https://icey-portfolio.vercel.app/projects/sentinel)

### [Lumina](https://github.com/Icey067/Lumina) · Campus lost and found

My teammates and I built Lumina to match lost items with reports using photos, descriptions and map pins. Team EDTA won **1st place at GDG TechSprint 2026** at SRM Delhi-NCR.

[Project walkthrough](https://icey-portfolio.vercel.app/projects/lumina) · [Firebase rules and documentation](https://github.com/Icey067/Lumina/pull/1)

### [Silent Co-Driver](https://github.com/Icey067/Silent-Co-Driver-Prototype) · Motorsport analytics

I built the Express backend, Librosa audio processing and Gemini integration for our [pit-wall prototype](https://icey-portfolio.vercel.app/projects/silent-co-driver). It combines energy and pitch variation with Gemini audio analysis to estimate driver stress experimentally and suggest tactics. Team EDTA placed **4th among 15 finalists** at the AI Race Month GrandPrix Finals after a qualifying round with over 200 teams judged.

<details>
<summary><strong>Five more projects</strong> · TrackShift, SkillScopia, Clipclean, KOrunner and Focus Monitor</summary>

- **[TrackShift](https://icey-portfolio.vercel.app/projects/trackshift)** · Models tyre degradation and estimates pit windows from lap data.
- **[SkillScopia](https://icey-portfolio.vercel.app/projects/skillscopia)** · Runs local interview practice with Ollama and streams feedback over WebSockets.
- **[Clipclean](https://github.com/Icey067/Clipclean)** · Cleans pasted text locally while preserving lists, tables and code.
- **[KOrunner](https://github.com/Icey067/KOrunner-Android)** · Runs an Android game loop with custom collision detection in Kotlin.
- **[Focus Monitor](https://github.com/Icey067/Focus-Monitor)** · Experiments with attention estimation using OpenCV and MediaPipe.

[All project case studies →](https://icey-portfolio.vercel.app/projects)

</details>

## `~/` Open source

<a href="https://icey-portfolio.vercel.app/opensource"><picture><source media="(max-width: 760px)" srcset="./assets/merges-sm-2027-01-02-23.svg"><img src="./assets/merges-2027-01-02-23.svg" width="100%" alt="23 merged changes across 17 external repositories as of January 2, 2027. One mint square per merged change."></picture></a>

**[Smart Attendance #571](https://github.com/nem-web/smart-attendance/pull/571) · Concurrent writes**<br>
A failed update could erase a teacher’s schedule. I validated replacements before saving, wrapped writes in a MongoDB transaction and serialized updates for each teacher. Eight tests cover rollback and concurrency.

**[PyCode Intelligence #251](https://github.com/KartikeyG-world/pycode-intelligence-workbench/pull/251) · Python control flow**<br>
I updated the analyzer to track exceptions and failed assertions through `contextlib.suppress`. It keeps the possible exception path when an import may have been replaced. The regression suite covers 131 cases.

**[DineOS #183](https://github.com/bhav-17/DineOS/pull/183) · Shift handovers**<br>
I built handover notes for restaurant teams. Managers can acknowledge and resolve each note, and simultaneous updates preserve the first person’s acknowledgement.

**[DineOS #93](https://github.com/bhav-17/DineOS/pull/93) · Audit logs**<br>
I built a staff activity log with PostgreSQL row-level security to keep each restaurant’s records separate. I added 16 unit tests and 5 API integration tests.

<details>
<summary><strong>View the other 19 merged changes</strong></summary>

- **[DineOS #184](https://github.com/bhav-17/DineOS/pull/184)** · Added restaurant-local date-specific closures and exceptional opening hours, with consistent order and reservation validation, stale-update protection and customer-facing notices.
- **[LeadOrbit #1022](https://github.com/Kuldeeep18/LeadOrbit/pull/1022)** · Enforced organization-level blocked domains during API lead creation and updates, with shared IDNA normalization across API, CSV imports and scraping. Added regression tests for blocked requests and Unicode domains.
- **[ViLok #402](https://github.com/sazid63/ViLok/pull/402)** · Compared exact histogram boundary and outlier policies, and added Rust tests for count conservation across 8,403 datasets.
- **[GrowthSent #103](https://github.com/kunalraha-ai/GrowthSent/pull/103)** · Kept the card visible, preserved genuine zero values and added a keyboard-accessible retry that reloads storage alone.
- **[ViLok #336](https://github.com/sazid63/ViLok/pull/336)** · Added previous-match navigation, Shift+Enter and a current/total counter with an explicit no-match state.
- **[AI-Context-Companion #194](https://github.com/vib3withsimran/AI-Context-Companion/pull/194)** · Limited versioning to the merge target so the remaining files retain their order and metadata.
- **[Annapurna #480](https://github.com/ShashankS1011/Annapurna/pull/480)** · Tested ingredient and nutrition scaling when the requested serving count is zero or negative, including invalid base counts.
- **[wirecheck #525](https://github.com/NAMAN-VERMA-02/wirecheck/pull/525)** · Extended WC201 to check calls to single-assignment lambdas and skip ambiguous reassignments.
- **[LeadOrbit #902](https://github.com/Kuldeeep18/LeadOrbit/pull/902)** · Preserved stored fields on partial CSV re-imports and enforced each organization's domain blocklist. Added 15 tests.
- **[Smart Link #104](https://github.com/Kuldeeep18/Smart-Link-Intelligence/pull/104) and [#144](https://github.com/Kuldeeep18/Smart-Link-Intelligence/pull/144)** · Validated Flask request bodies and IDs, then aligned chart dates and handled missing totals. Added 8 and 10 tests respectively.
- **[fullstack-audit-skill #86](https://github.com/Kuldeeep18/fullstack-audit-skill/pull/86)** · Fixed multiline frontmatter parsing and package filtering. Added checks for SARIF reports and local links across 32 regression cases.
- **[MDC-Audit #74](https://github.com/likhitha827/MDC-Audit/pull/74)** · Detected silence at both ends of audio clips using a configurable threshold, with 30 test cases.
- **[Zor #27](https://github.com/ishaanvaish06/Zor/pull/27)** · Fixed sliced byte arrays and error propagation when loading WebAssembly modules. Added 4 tests.
- **[ResumeBuilder #7](https://github.com/vaibhav-z-coder/ResumeBuilder_Ver1.0/pull/7)** · Returned HTTP 400 for invalid inputs and resolved Gemini keys per request. Added 7 tests.
- **[SIH26 PR #1](https://github.com/Parth4210/SIH26-prototype/pull/1) and [PR #4](https://github.com/Parth4210/SIH26-prototype/pull/4)** · Batched SQLAlchemy lookups and collected telemetry concurrently.
- **[Face Security System #1](https://github.com/radheybansal06/Face-Security-System/pull/1)** · Documented installation, data collection and the recognition workflow.
- **[Grin #1](https://github.com/ObstructiveParty72/Grin/pull/1)** · Improved the Pygame interface and wrote setup instructions.

These 23 merged changes span 17 external repositories as of January 2, 2027. I count PRs with file changes and exclude one empty reapplication. [Full merged history](https://github.com/search?q=author%3AIcey067+is%3Apr+is%3Amerged&type=pullrequests) also includes PRs in my own repositories.

<p align="center">
  <a href="https://icey-portfolio.vercel.app/opensource"><img src="./assets/open-source-link.svg" alt="Explore contributions"></a>
</p>

</details>

## `~/` Tools I use

- **Languages** · Python, TypeScript, JavaScript, Kotlin, C++, SQL, Bash
- **Backend** · FastAPI, Django, Flask, Node.js, Express, SQLAlchemy
- **Data** · PostgreSQL, Redis Streams, MongoDB, SQLite, Firebase
- **Machine learning** · PyTorch, ONNX Runtime, MLflow, scikit-learn, OpenCV
- **Web and mobile** · React, Next.js, Tailwind CSS, Android SDK, Jetpack Compose
- **Testing and operations** · pytest, Docker, Linux, GitHub Actions, Prometheus, Grafana

---

<p align="center"><strong>Open to remote and Summer 2027 internships</strong><br>
Backend engineering · ML systems · Applied AI</p>

<p align="center">
  <a href="https://icey-portfolio.vercel.app/"><picture><source media="(max-width: 760px)" srcset="./assets/portfolio-sm.svg"><img src="./assets/portfolio.svg" alt="Portfolio"></picture></a>&nbsp;<a href="https://icey-portfolio.vercel.app/Aaditya-Nath-Resume.pdf"><picture><source media="(max-width: 760px)" srcset="./assets/resume-sm.svg"><img src="./assets/resume.svg" alt="Résumé"></picture></a>
  <a href="https://www.linkedin.com/in/icey07/"><picture><source media="(max-width: 760px)" srcset="./assets/linkedin-sm.svg"><img src="./assets/linkedin.svg" alt="LinkedIn"></picture></a>&nbsp;<a href="mailto:aaditya006nath@gmail.com"><picture><source media="(max-width: 760px)" srcset="./assets/email-sm.svg"><img src="./assets/email.svg" alt="Email"></picture></a>
</p>
