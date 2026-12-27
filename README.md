<div align="center">

<h3><code>icey@github ~ $ ./boot.sh</code></h3>

<img src="./assets/boot.svg" width="100%" alt="Aaditya Nath · Backend engineering and ML systems · Python, FastAPI, Django, PostgreSQL, Redis, PyTorch, ONNX Runtime, TypeScript and Kotlin. Open to remote and Summer 2027 internships." />

<p>
  <a href="https://icey-portfolio.vercel.app/"><strong>Portfolio</strong></a> &nbsp; / &nbsp;
  <a href="https://icey-portfolio.vercel.app/Aaditya-Nath-Resume.pdf"><strong>Résumé</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/icey07/"><strong>LinkedIn</strong></a> &nbsp; / &nbsp;
  <a href="mailto:aaditya006nath@gmail.com"><strong>Email</strong></a>
</p>

<h3><code>icey@github ~ $ whoami</code></h3>

<img src="./assets/identity.svg" width="100%" alt="Aaditya Nath (Icey067) · New Delhi, India · B.Tech in Computer Science (AI and Data Science), SRM University Delhi-NCR, class of 2028. A pixel-art sports car overlooks a mountain lake." />

</div>

I'm **Aaditya**. I build Python APIs and ML systems. I like figuring out what happens when two writes race, a model gets an unexpected input, or a service slows down under load.

I also work on motorsport software. My teammates and I built a prototype that pairs race radio with simulated telemetry. In TrackShift, I explore how tyre wear changes the best time to pit.

### `icey@github ~ $ cat upstream.log`

<a href="https://icey-portfolio.vercel.app/opensource"><img src="./assets/merges.svg" width="100%" alt="15 merged pull requests in 12 external repositories as of December 27, 2026. One mint square per merged PR." /></a>

**Selected contributions**

- **[Smart Attendance #571](https://github.com/nem-web/smart-attendance/pull/571)** · A failed write could erase a teacher's schedule. I validated the replacement first, wrapped the writes in a MongoDB transaction and serialized updates for the same teacher. Eight regression tests cover rollback and concurrent writes.
- **[PyCode Intelligence #251](https://github.com/KartikeyG-world/pycode-intelligence-workbench/pull/251)** · I taught a Python control-flow analyzer how `contextlib.suppress` handles exceptions and failed assertions. If an import may have been replaced, the analyzer keeps the possible exception path. The regression suite covers 131 cases.
- **[DineOS #93](https://github.com/bhav-17/DineOS/pull/93)** · I built an audit log that lets restaurant owners review staff actions. Queries and PostgreSQL row-level security isolate each restaurant's records. I added 16 unit tests and 5 API integration tests.

<details>
<summary><strong>See the other 12 merged PRs</strong></summary>

| Repository | What changed |
|:---|:---|
| [LeadOrbit #902](https://github.com/Kuldeeep18/LeadOrbit/pull/902) | Preserved stored fields on partial CSV re-imports and enforced each organization's domain blocklist. Added 15 tests. |
| [Smart Link #104](https://github.com/Kuldeeep18/Smart-Link-Intelligence/pull/104) and [#144](https://github.com/Kuldeeep18/Smart-Link-Intelligence/pull/144) | Validated Flask request bodies and IDs, then aligned chart dates and handled missing totals. Added 8 and 10 tests respectively. |
| [fullstack-audit-skill #86](https://github.com/Kuldeeep18/fullstack-audit-skill/pull/86) | Fixed multiline frontmatter parsing and package filtering. Added checks for SARIF reports and local links across 32 regression cases. |
| [MDC-Audit #74](https://github.com/likhitha827/MDC-Audit/pull/74) | Detected silence at both ends of audio clips using a configurable threshold, with 30 test cases. |
| [Zor #27](https://github.com/ishaanvaish06/Zor/pull/27) | Fixed sliced byte arrays and error propagation when loading WebAssembly modules. Added 4 tests. |
| [ResumeBuilder #7](https://github.com/vaibhav-z-coder/ResumeBuilder_Ver1.0/pull/7) | Returned HTTP 400 for invalid inputs and resolved Gemini keys per request. Added 7 tests. |
| [SIH26 #4](https://github.com/Parth4210/SIH26-prototype/pull/4), [#1](https://github.com/Parth4210/SIH26-prototype/pull/1) and [#3](https://github.com/Parth4210/SIH26-prototype/pull/3) | Batched SQLAlchemy lookups and collected telemetry concurrently. PR #3 reapplied the change from #1. |
| [Face Security System #1](https://github.com/radheybansal06/Face-Security-System/pull/1) | Documented installation, data collection and the recognition workflow. |
| [Grin #1](https://github.com/ObstructiveParty72/Grin/pull/1) | Improved the Pygame interface and wrote setup instructions. |

As of December 27, 2026, the 15 external merges represent 14 distinct changes. [Full merged history](https://github.com/search?q=author%3AIcey067+is%3Apr+is%3Amerged&type=pullrequests) also includes PRs in my own repositories.

</details>

### `icey@github ~ $ cat sentinel/README.md`

**[Sentinel](https://github.com/Icey067/realtime-mlops-anomaly-detection)** detects unusual transactions. I trained a PyTorch autoencoder and served the quantized model through FastAPI and ONNX Runtime. A separate Redis Streams consumer checks incoming events, isolates malformed messages and monitors feature drift.

| Local HTTP load test | Held-out model evaluation |
|:---|:---|
| **542.8 requests/s** · **2.09 ms** p95 latency | **0.9377** ROC-AUC · **80.69%** recall · **25.73%** precision |

The precision figure is the trade-off. At this threshold, roughly one in four flagged transactions was fraudulent. [See the evaluation and architecture](https://icey-portfolio.vercel.app/projects/sentinel).

### `icey@github ~ $ ls projects/`

| Project | What it does |
|:---|:---|
| [Lumina](https://github.com/Icey067/Lumina) | Matches campus lost-and-found reports using photos, descriptions and map pins. [Firebase rules and documentation](https://github.com/Icey067/Lumina/pull/1). |
| [Silent Co-Driver](https://github.com/Icey067/Silent-Co-Driver-Prototype) | Combines radio audio features, Gemini analysis and simulated race telemetry in a pit-wall dashboard. |
| [TrackShift](https://icey-portfolio.vercel.app/projects/trackshift) | Models tyre degradation and estimates pit windows from lap data. |
| [SkillScopia](https://icey-portfolio.vercel.app/projects/skillscopia) | Runs local interview practice with Ollama and streams feedback over WebSockets. |
| [Clipclean](https://github.com/Icey067/Clipclean) | Cleans pasted text locally while preserving lists, tables and code. |
| [KOrunner](https://github.com/Icey067/KOrunner-Android) | Runs an Android game loop with custom collision detection in Kotlin. |
| [Focus Monitor](https://github.com/Icey067/Focus-Monitor) | Experiments with attention estimation using OpenCV and MediaPipe. |

[All project case studies ↗](https://icey-portfolio.vercel.app/projects)

### `icey@github ~ $ tail -n 2 results.log`

- **1st place · GDG TechSprint 2026** — Team EDTA won with [Lumina](https://icey-portfolio.vercel.app/projects/lumina) at SRM University, Delhi-NCR.
- **4th of 15 finalists · AI Race Month GrandPrix Finals** — Team EDTA built [Silent Co-Driver](https://icey-portfolio.vercel.app/projects/silent-co-driver) and advanced from a qualifying round with over 200 teams judged.

### `icey@github ~ $ cat stack.toml`

```toml
languages = ["Python", "TypeScript", "JavaScript", "Kotlin", "C++", "SQL", "Bash"]
backend   = ["FastAPI", "Django", "Flask", "Node.js", "Express", "SQLAlchemy"]
data      = ["PostgreSQL", "Redis Streams", "MongoDB", "SQLite", "Firebase"]
ml        = ["PyTorch", "ONNX Runtime", "MLflow", "scikit-learn", "OpenCV"]
clients   = ["React", "Next.js", "Tailwind CSS", "Android SDK", "Jetpack Compose"]
tooling   = ["GitHub Actions", "Docker", "Linux", "pytest", "Prometheus", "Grafana"]
```

<div align="center">

<h3><code>icey@github ~ $ ./connect.sh</code></h3>

Open to remote and Summer 2027 internships in backend engineering, ML systems and applied AI.

<a href="mailto:aaditya006nath@gmail.com"><strong>Get in touch</strong></a> &nbsp; / &nbsp; <a href="https://icey-portfolio.vercel.app/"><strong>Portfolio</strong></a> &nbsp; / &nbsp; <a href="https://icey-portfolio.vercel.app/Aaditya-Nath-Resume.pdf"><strong>Résumé</strong></a>

</div>
