# Bryan Thomas

B.S. Computer Engineering, University of Cincinnati. Software engineer open to full-time roles.

[bryanthomas.site](https://bryanthomas.site) · [LinkedIn](https://www.linkedin.com/in/bryanthomas543/) · [thoma3ba@mail.uc.edu](mailto:thoma3ba@mail.uc.edu)

---

## Projects

### [Vault Ledger](https://github.com/bryanthomaas/Vault-Ledger)
Personal finance platform built around an immutable double-entry accounting ledger, automated savings rules, monthly budgets, and 6-month cash flow forecasting.

- **Ledger core:** Stores every transaction as balanced debit/credit postings in integer cents (`bigint` in PostgreSQL) where `sum(postings.amountCents) === 0`, deriving balances from posting history instead of mutable balance columns.
- **Automation & forecasting:** Transactional outbox worker runs idempotent transfer rules (Round-Up, Percent-of-Income, Balance Sweep), detects recurring charge intervals, and runs 1,000 simulation paths to project `p10` / `p50` / `p90` net worth bands.
- **Stack:** TypeScript, Fastify 5, PostgreSQL 17, Drizzle ORM, pg-boss, Zod, Argon2id, Expo Router, React Native Web, TanStack Query, Zustand, Vitest, Playwright, Docker Compose.

### [Auto-Documenter](https://github.com/bryanthomaas/Auto-Documenter)
Web app that takes a public GitHub repository URL and generates module documentation, interactive Mermaid architecture diagrams, and downloadable Markdown `.zip` bundles.

- **Two analysis modes:** Works without an API key by cloning the repo locally and parsing manifest files (`package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, `Cargo.toml`) into a structural preview and dependency graph; with a Gemini API key, synthesizes full module internals and API references (`gemini-3.8-flash` with fallback to `gemini-3.5-flash-lite`).
- **Workspace:** Streams progress over Server-Sent Events (SSE), supports `Ctrl+K` full-text search across generated docs, and includes a pan/zoom Mermaid viewer.
- **Stack:** Python, FastAPI, GitPython, Google GenAI SDK, SSE, AWS S3 (`boto3`), React 18, Vite, Tailwind CSS, Mermaid.js, GSAP, Docker Compose.

### [AlgoVision 2.0](https://github.com/bryanthomaas/Algo-Visualizer)
Browser-based visualizer for pathfinding, sorting, graph, and binary search tree algorithms.

- **Deterministic playback:** Algorithms execute synchronously once and emit immutable snapshots using row-level structural sharing (`snapshotHelper.ts`), allowing 60fps `requestAnimationFrame` playback, backward stepping, timeline scrubbing, and synced pseudocode highlighting without deep-cloning the grid.
- **Coverage:** 8 pathfinding algorithms on a 20×20 weighted isometric grid (walls, `5×` swamps, `10×` mountains) with 4 connectivity-verified maze generators and live Dijkstra optimality benchmarking; 5 sorting algorithms; Kruskal's/Prim's MST, Dijkstra, and BST traversals with live heap/DSU state and optional Web Audio API synthesis.
- **Stack:** React 19, TypeScript, Tailwind CSS v4, Vite 8, Framer Motion, Oxlint.

### [Portfolio Website](https://github.com/bryanthomaas/portfolio-website) — [bryanthomas.site](https://bryanthomas.site)
Personal engineering portfolio with an embedded interactive 3D pathfinding sandbox, project breakdowns, and a procedural canvas ASCII sky background (`ascii-magic-art`).

- **Stack:** React 19, TypeScript, Vite 6, GSAP (`ScrollTrigger`, `Flip`), Lenis, Vercel Analytics.

### [ToF Distance Measurement](https://github.com/bryanthomaas/Wearable-Strain-Sensor)
Senior design RF Time-of-Flight (ToF) research repository and hardware post-mortem investigating nanosecond-scale spatial positioning between a LimeSDR base station and a passive wearable antenna.

- **Findings:** Documents two physical constraints that blocked short-range ToF: half-duplex TX→RX PLL/USB switching latency (microseconds to milliseconds vs ~6.67 ns round-trip at 1 m) and human-body dielectric detuning of the wearable antenna.
- **Stack:** Python, NumPy, SoapySDR, LimeSDR.

---

## Technical Stack

Technologies used across the repositories above:

| Area | Stack |
| :--- | :--- |
| **Languages** | TypeScript, Python, JavaScript, SQL |
| **Frontend & Mobile** | React 19, React Native, Expo Router, Vite, Tailwind CSS, TanStack Query, Zustand, Framer Motion, GSAP |
| **Backend & Data** | Fastify, FastAPI, Node.js, PostgreSQL, Drizzle ORM, pg-boss, Zod, Pydantic, Server-Sent Events |
| **AI, Cloud & Testing** | Google GenAI SDK, Docker Compose, AWS S3, Vercel, Playwright, Vitest, Oxlint, NumPy, SoapySDR |

---

## GitHub Activity

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=bryanthomaas&show_icons=true&theme=tokyonight&hide_border=true&bg_color=1a1b27" alt="GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=bryanthomaas&layout=compact&theme=tokyonight&hide_border=true&bg_color=1a1b27" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=bryanthomaas&theme=tokyonight&hide_border=true&background=1a1b27" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=bryanthomaas&theme=tokyo-night&bg_color=1a1b27&color=7aa2f7&line=7dcfff&point=bb9af7&area=true&hide_border=true" alt="GitHub Activity Graph" width="98%" />
</p>
