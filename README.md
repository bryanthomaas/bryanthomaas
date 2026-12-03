# Bryan Thomas

**B.S. Computer Engineering, University of Cincinnati** · Software engineer building full-stack TypeScript systems, developer tools, and interactive visualizations. Open to full-time roles.

<p>
  <a href="https://bryanthomas.site"><img src="https://img.shields.io/badge/Portfolio-bryanthomas.site-7aa2f7?style=flat-square&logo=vercel&logoColor=1a1b27" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/bryanthomas543/"><img src="https://img.shields.io/badge/LinkedIn-bryanthomas543-1a1b27?style=flat-square&logo=linkedin&logoColor=c0caf5" alt="LinkedIn" /></a>
  <a href="mailto:bryanthomas0033@gmail.com"><img src="https://img.shields.io/badge/Email-thoma3ba%40mail.uc.edu-1a1b27?style=flat-square&logo=gmail&logoColor=c0caf5" alt="Email" /></a>
</p>

> For interactive demos, architecture deep-dives, and experience details, visit **[bryanthomas.site](https://bryanthomas.site)**.

---

## Selected Work

<table>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/bryanthomaas/Vault-Ledger">
        <img src="https://raw.githubusercontent.com/bryanthomaas/Vault-Ledger/main/screenshots/dashboard-screen.png" alt="Vault Ledger Dashboard" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <h3><a href="https://github.com/bryanthomaas/Vault-Ledger">Vault Ledger</a></h3>
      <p>Personal finance platform backed by an immutable double-entry accounting ledger, automated transfer rules, monthly budgets, and 6-month cash flow projections.</p>
      <ul>
        <li><strong>Zero-sum integer ledger:</strong> Stores debit/credit postings in signed integer cents (<code>bigint</code> in PostgreSQL) where <code>sum(amountCents) === 0</code>, deriving balances from history instead of mutable columns.</li>
        <li><strong>Outbox & forecasting:</strong> Transactional outbox worker runs idempotent Round-Up, Percent-of-Income, and Balance Sweep rules, detects recurring intervals, and simulates 1,000 paths for <code>p10</code>/<code>p50</code>/<code>p90</code> net worth bands.</li>
      </ul>
      <p><code>TypeScript</code> <code>Fastify 5</code> <code>PostgreSQL 17</code> <code>Drizzle ORM</code> <code>pg-boss</code> <code>Expo Router</code> <code>Playwright</code></p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/bryanthomaas/Algo-Visualizer">
        <img src="https://raw.githubusercontent.com/bryanthomaas/Algo-Visualizer/main/docs/screenshots/pathfinder.png" alt="AlgoVision 2.0 Pathfinder" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <h3><a href="https://github.com/bryanthomaas/Algo-Visualizer">AlgoVision 2.0</a></h3>
      <p>Deterministic 60fps visualizer for pathfinding, sorting, minimum spanning trees, and binary search trees.</p>
      <ul>
        <li><strong>Snapshot engine:</strong> Algorithms run synchronously once and emit immutable snapshots using row-level structural sharing (<code>snapshotHelper.ts</code>), enabling instant backward stepping, timeline scrubbing, and synced pseudocode without deep-cloning the grid.</li>
        <li><strong>Coverage:</strong> 8 pathfinding algorithms on a 20×20 weighted isometric grid with 4 connectivity-verified maze generators and live Dijkstra benchmarking; 5 sorting algorithms; Kruskal/Prim MST, BST traversals, and optional Web Audio synthesis.</li>
      </ul>
      <p><code>React 19</code> <code>TypeScript</code> <code>Tailwind CSS v4</code> <code>Vite 8</code> <code>Framer Motion</code> <code>Oxlint</code></p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/bryanthomaas/Auto-Documenter">
        <img src="https://raw.githubusercontent.com/bryanthomaas/Auto-Documenter/main/docs/assets/workspace-architecture.png" alt="Auto-Documenter Architecture Workspace" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <h3><a href="https://github.com/bryanthomaas/Auto-Documenter">Auto-Documenter</a></h3>
      <p>Repository documentation generator that turns any public GitHub URL into interactive Mermaid architecture diagrams, module breakdowns, and downloadable Markdown bundles.</p>
      <ul>
        <li><strong>Keyless & Gemini modes:</strong> Without an API key, clones locally and parses manifest files (<code>package.json</code>, <code>requirements.txt</code>, <code>pyproject.toml</code>, <code>go.mod</code>, <code>Cargo.toml</code>) into a dependency graph; with a Gemini key, synthesizes full module docs (<code>gemini-3.8-flash</code> with <code>gemini-3.5-flash-lite</code> fallback).</li>
        <li><strong>Workspace:</strong> Streams job progress over Server-Sent Events (SSE) with <code>Ctrl+K</code> full-text search, pan/zoom diagrams, and <code>.zip</code> export.</li>
      </ul>
      <p><code>Python</code> <code>FastAPI</code> <code>Google GenAI SDK</code> <code>SSE</code> <code>AWS S3</code> <code>React</code> <code>Mermaid.js</code> <code>Docker</code></p>
    </td>
  </tr>
  <tr>
    <td width="46%" valign="top">
      <a href="https://github.com/bryanthomaas/spike-hub">
        <img src="https://raw.githubusercontent.com/bryanthomaas/spike-hub/main/assets/banner.svg" alt="Spike Hub Banner and Map Veto Preview" width="100%" />
      </a>
      <br /><br />
      <a href="https://github.com/bryanthomaas/spike-hub">
        <img src="https://raw.githubusercontent.com/bryanthomaas/spike-hub/main/assets/screens.svg" alt="Spike Hub Match Result and Profile Previews" width="100%" />
      </a>
    </td>
    <td width="54%" valign="top">
      <h3><a href="https://github.com/bryanthomaas/spike-hub">Spike Hub</a></h3>
      <p>Discord bot for running 10-man Valorant custom lobbies and pulling live competitive or custom match stats, running each lobby on a single live-updating Discord message.</p>
      <ul>
        <li><strong>Role-aware 5v5 balancer &amp; FSM:</strong> Exhaustively evaluates all <code>C(9, 4) = 126</code> unique splits in under 1ms against a weighted Elo + role-coverage objective (<code>Duelist</code>, <code>Initiator</code>, <code>Controller</code>, <code>Sentinel</code>, and <code>Flex</code>), followed by alternating captain map vetoes, VCT-style side selection, and 60s/30s AFK watchdogs.</li>
        <li><strong>Atomic Elo &amp; Riot sync:</strong> Settles matches inside a single <code>prisma.$transaction</code> via captain confirmation, 6+ votes, or <code>/sync</code> custom-game import (round score &amp; Match MVP), archives seasonal soft-compressed Elo standings, and caches Zod-validated HenrikDev API responses in an LRU cache.</li>
      </ul>
      <p><code>TypeScript</code> <code>discord.js v14</code> <code>PostgreSQL 16</code> <code>Prisma</code> <code>Zod</code> <code>Vitest</code> <code>Docker</code></p>
    </td>
  </tr>
</table>

### More Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/bryanthomaas/portfolio-website">Portfolio Website</a> · <a href="https://bryanthomas.site">Live Site ↗</a></h4>
      <p>Personal engineering site featuring an embedded 3D pathfinding sandbox, filterable project deep-dives, and a procedural canvas ASCII sky background (<code>ascii-magic-art</code>).</p>
      <p><code>React 19</code> <code>TypeScript</code> <code>Vite 6</code> <code>GSAP</code> <code>Lenis</code> <code>Vercel</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/bryanthomaas/Wearable-Strain-Sensor">ToF Distance Measurement (Post-Mortem)</a></h4>
      <p>Senior design RF Time-of-Flight research with LimeSDR and a passive wearable antenna. Documents two physical bottlenecks: half-duplex TX→RX switching latency (µs–ms vs ~6.67 ns round-trip at 1 m) and human-body dielectric antenna detuning.</p>
      <p><code>Python</code> <code>NumPy</code> <code>SoapySDR</code> <code>LimeSDR</code></p>
    </td>
  </tr>
</table>

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-1a1b27?style=flat-square&logo=typescript&logoColor=7aa2f7) ![Python](https://img.shields.io/badge/Python-1a1b27?style=flat-square&logo=python&logoColor=c0caf5) ![JavaScript](https://img.shields.io/badge/JavaScript-1a1b27?style=flat-square&logo=javascript&logoColor=c0caf5) ![SQL](https://img.shields.io/badge/SQL-1a1b27?style=flat-square&logo=postgresql&logoColor=c0caf5) |
| **Frontend & Mobile** | ![React 19](https://img.shields.io/badge/React_19-1a1b27?style=flat-square&logo=react&logoColor=7dcfff) ![React Native](https://img.shields.io/badge/React_Native-1a1b27?style=flat-square&logo=react&logoColor=c0caf5) ![Expo Router](https://img.shields.io/badge/Expo_Router-1a1b27?style=flat-square&logo=expo&logoColor=c0caf5) ![Vite](https://img.shields.io/badge/Vite-1a1b27?style=flat-square&logo=vite&logoColor=c0caf5) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1a1b27?style=flat-square&logo=tailwindcss&logoColor=c0caf5) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-1a1b27?style=flat-square&logo=reactquery&logoColor=c0caf5) ![Zustand](https://img.shields.io/badge/Zustand-1a1b27?style=flat-square&logoColor=c0caf5) ![GSAP](https://img.shields.io/badge/GSAP-1a1b27?style=flat-square&logo=greensock&logoColor=c0caf5) ![Framer Motion](https://img.shields.io/badge/Framer_Motion-1a1b27?style=flat-square&logo=framer&logoColor=c0caf5) |
| **Backend & Data** | ![Fastify](https://img.shields.io/badge/Fastify-1a1b27?style=flat-square&logo=fastify&logoColor=c0caf5) ![FastAPI](https://img.shields.io/badge/FastAPI-1a1b27?style=flat-square&logo=fastapi&logoColor=c0caf5) ![Node.js](https://img.shields.io/badge/Node.js-1a1b27?style=flat-square&logo=nodedotjs&logoColor=c0caf5) ![discord.js](https://img.shields.io/badge/discord.js-1a1b27?style=flat-square&logo=discord&logoColor=c0caf5) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1a1b27?style=flat-square&logo=postgresql&logoColor=7aa2f7) ![Prisma](https://img.shields.io/badge/Prisma-1a1b27?style=flat-square&logo=prisma&logoColor=c0caf5) ![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-1a1b27?style=flat-square&logo=drizzle&logoColor=c0caf5) ![pg-boss](https://img.shields.io/badge/pg--boss-1a1b27?style=flat-square&logoColor=c0caf5) ![Zod](https://img.shields.io/badge/Zod-1a1b27?style=flat-square&logo=zod&logoColor=c0caf5) ![Pydantic](https://img.shields.io/badge/Pydantic-1a1b27?style=flat-square&logo=pydantic&logoColor=c0caf5) |
| **AI, Cloud & Testing** | ![Google GenAI](https://img.shields.io/badge/Google_GenAI-1a1b27?style=flat-square&logo=googlegemini&logoColor=7aa2f7) ![Docker](https://img.shields.io/badge/Docker-1a1b27?style=flat-square&logo=docker&logoColor=c0caf5) ![AWS S3](https://img.shields.io/badge/AWS_S3-1a1b27?style=flat-square&logo=amazonwebservices&logoColor=c0caf5) ![Vercel](https://img.shields.io/badge/Vercel-1a1b27?style=flat-square&logo=vercel&logoColor=c0caf5) ![Playwright](https://img.shields.io/badge/Playwright-1a1b27?style=flat-square&logo=playwright&logoColor=c0caf5) ![Vitest](https://img.shields.io/badge/Vitest-1a1b27?style=flat-square&logo=vitest&logoColor=c0caf5) ![Mermaid](https://img.shields.io/badge/Mermaid.js-1a1b27?style=flat-square&logo=mermaid&logoColor=c0caf5) ![NumPy](https://img.shields.io/badge/NumPy-1a1b27?style=flat-square&logo=numpy&logoColor=c0caf5) |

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
