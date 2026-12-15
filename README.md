<p align="center">
  <a href="https://alyn.dev"><img src=".github/cover.jpg" alt="Alyn: AI skills to superpower your agents" width="100%"></a>
</p>

<h1 align="center">Alyn</h1>

<p align="center"><b>The right skill for every task, in every agent.</b></p>

<p align="center">
  <a href="https://www.npmjs.com/package/alyn-cli"><img src="https://img.shields.io/npm/v/alyn-cli?color=0297de&label=alyn-cli" alt="npm version"></a>
  <a href="https://github.com/tammo1007/alyn/actions/workflows/ci.yml"><img src="https://github.com/tammo1007/alyn/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="mcp/README.md"><img src="https://img.shields.io/badge/MCP-alyn.dev%2Fmcp-0297de" alt="Alyn MCP"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0297de" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://alyn.dev">Website</a> ·
  <a href="#connect-alyn-mcp">Connect</a> ·
  <a href="#alyn-cli">CLI</a> ·
  <a href="#alyn-skills">Skills</a> ·
  <a href="#top-10-ai-skills-this-week">This week</a>
</p>

<br>

There are thousands of agent skills on GitHub, and most agents never use the right one. **Alyn fixes that.** Connect it once to Claude Code, Cursor, Codex or any MCP client. For every task, your agent asks Alyn which skill fits, loads it and follows it. No browsing, no copying folders around.

Alyn knows **6,415 open source skills** by **461 creators** and ranks them by GitHub stars, real installs and the quality of each SKILL.md. The data refreshes every night, and this README every Monday.

## Why skills matter

> **A small model with the right skill beats a big model without one.**
> On [SkillsBench](https://arxiv.org/abs/2602.12670), Claude Haiku 4.5 with skills solved 27.7% of tasks. Claude Opus 4.5 without skills solved 22.0%. Given skills, Opus itself jumped to 45.3%. Curated skills added 16.2 points on average.

So the skill matters as much as the model. Alyn makes sure your agent has the best one for the job, and lets you run cheaper models for more of your work.

## Connect Alyn MCP

One remote MCP server, no account, no API key.

```bash
claude mcp add --transport http alyn-mcp https://alyn.dev/mcp
```

| Agent | How |
| --- | --- |
| Claude Code | The command above |
| Claude (web, desktop, mobile) | Settings › Connectors › Add custom connector › `https://alyn.dev/mcp` |
| Cursor | Add `"alyn-mcp": { "url": "https://alyn.dev/mcp" }` to `~/.cursor/mcp.json` |
| Codex | `codex mcp add alyn-mcp --url https://alyn.dev/mcp` |
| VS Code, Windsurf, any MCP client | [Setup for every client](mcp/README.md) |

Then just work as usual:

> *Make this pricing page look less AI-generated.*

<p align="center"><code>your task</code> → <code>find_skills</code> → <code>best skill</code> → <code>load_skill</code> → <b>done</b></p>

The agent calls `find_skills`, picks the best match and loads it for the current session. To keep a skill for good, it calls `install_skill`. [All tools →](mcp/README.md#tools)

## Alyn CLI

Install skills, bundles or whole packs into any agent in one line.

```bash
npx alyn-cli find "write a PRD"      # the best skills for a task
npx alyn-cli add unslop              # one skill
npx alyn-cli add bundle:design       # a complete setup
npx alyn-cli add obra/superpowers    # every skill in a pack
```

Detects Claude Code, Cursor, Codex and 70+ other agents. [CLI docs →](cli/README.md)

## Alyn skills

Two skills that make any agent better at using skills.

| Skill | What it does |
| --- | --- |
| [**find-skill**](skills/find-skill/SKILL.md) | Before improvising, the agent asks Alyn for the best existing skill for the task. |
| [**alyn-setup**](skills/alyn-setup/SKILL.md) | Sets up a complete skill stack for your kind of work with one of the bundles below. |

```bash
npx skills add tammo1007/alyn
```

## Bundles

Complete setups for one kind of work, curated by Alyn.

| Bundle | For | Skills | Install |
| --- | --- | :-: | --- |
| [**Design setup**](https://alyn.dev/bundles/design) | Taste, polish and zero AI slop for every UI your agent builds. | 6 | `npx alyn-cli add bundle:design` |
| [**Engineering workflow**](https://alyn.dev/bundles/engineering) | Brainstorm, plan, test first, debug systematically, review, ship. | 8 | `npx alyn-cli add bundle:engineering` |
| [**Startup founder setup**](https://alyn.dev/bundles/founder) | From idea to PRD to launch, with an opinionated CEO review in between. | 8 | `npx alyn-cli add bundle:founder` |
| [**Human writing**](https://alyn.dev/bundles/writer) | Text that does not read like a chatbot wrote it. | 5 | `npx alyn-cli add bundle:writer` |
| [**SEO and GEO**](https://alyn.dev/bundles/seo-geo) | Rank on Google and get cited by ChatGPT and Perplexity. | 7 | `npx alyn-cli add bundle:seo-geo` |
| [**Marketing team**](https://alyn.dev/bundles/marketing) | CRO, copy, launches, emails and ads, from the most installed marketing pack. | 8 | `npx alyn-cli add bundle:marketing` |
| [**Office documents**](https://alyn.dev/bundles/documents) | Real PDF, Word, Excel and PowerPoint files from your agent. | 5 | `npx alyn-cli add bundle:documents` |
| [**Video studio**](https://alyn.dev/bundles/video) | Launch videos, explainers and captions, as editable Remotion code. | 5 | `npx alyn-cli add bundle:video` |
| [**Token saver**](https://alyn.dev/bundles/lean) | Shorter answers, fewer tokens, less over-engineering. | 5 | `npx alyn-cli add bundle:lean` |

## Top 10 AI skills this week

<sub>Week of December 14, 2026. Ranked by new GitHub stars, installs through Alyn and the Alyn Score, one skill per pack. [Live ranking →](https://alyn.dev/top-10-ai-skills-this-week)</sub>

| # | Skill | By | Stars | Install |
| :-: | --- | --- | --- | --- |
| 1 | [**Impeccable**](https://alyn.dev/skills/impeccable)<br><sub>Use when the user wants to design, redesign, shape, critique, audit, polish, simplify,…</sub> | Paul Bakaus | ★ 126k<br><sub>+1.8k this week</sub> | `npx alyn-cli add impeccable` |
| 2 | [**Ponytail**](https://alyn.dev/skills/ponytail)<br><sub>Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy…</sub> | DietrichGebert<br><sub>Ponytail</sub> | ★ 210k<br><sub>+3.3k this week</sub> | `npx alyn-cli add ponytail` |
| 3 | [**Hallmark**](https://alyn.dev/skills/hallmark)<br><sub>Design skill for websites and new pages that look designed, not generated. Use when the…</sub> | Hassan El Mghari | ★ 69.7k<br><sub>+1.2k this week</sub> | `npx alyn-cli add hallmark` |
| 4 | [**Code Review**](https://alyn.dev/skills/code-review)<br><sub>Review the changes since a fixed point (commit, branch, tag, or merge-base) along two…</sub> | Matt Pocock<br><sub>Matt Pocock</sub> | ★ 346k<br><sub>+2.9k this week</sub> | `npx alyn-cli add code-review` |
| 5 | [**UI UX Pro Max**](https://alyn.dev/skills/ui-ux-pro-max)<br><sub>UI/UX design intelligence for web, mobile, and desktop. This skill should be used when…</sub> | nextlevelbuilder<br><sub>Ui Ux Pro Max Skill</sub> | ★ 163k<br><sub>+1.9k this week</sub> | `npx alyn-cli add ui-ux-pro-max` |
| 6 | [**Analytics**](https://alyn.dev/skills/analytics)<br><sub>When the user wants to set up or audit analytics, or asks whether a metric or number is…</sub> | Corey Haines<br><sub>Marketingskills</sub> | ★ 65.9k<br><sub>+783 this week</sub> | `npx alyn-cli add analytics` |
| 7 | [**Agent Harness Construction**](https://alyn.dev/skills/agent-harness-construction)<br><sub>Design and optimize AI agent action spaces, tool definitions, and observation formatting…</sub> | affaan-m<br><sub>ECC</sub> | ★ 322k<br><sub>+2.6k this week</sub> | `npx alyn-cli add agent-harness-construction` |
| 8 | [**Reverse Engineer Anything**](https://alyn.dev/skills/reverse-engineer-anything)<br><sub>Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser…</sub> | morluto<br><sub>REA</sub> | ★ 497k<br><sub>+4k this week</sub> | `npx alyn-cli add reverse-engineer-anything` |
| 9 | [**Academy Guide**](https://alyn.dev/skills/academy-guide)<br><sub>Stop and check this skill before finishing any reply to a question about how to use…</sub> | Anthropic<br><sub>Anthropic</sub> | ★ 207k<br><sub>+1.6k this week</sub> | `npx alyn-cli add academy-guide` |
| 10 | [**Accessibility Engineering**](https://alyn.dev/skills/accessibility-engineering)<br><sub>Audits existing interfaces for WCAG 2.2 AA conformance and remediates the violations…</sub> | Addy Osmani<br><sub>Addy Osmani</sub> | ★ 124k<br><sub>+860 this week</sub> | `npx alyn-cli add accessibility-engineering` |

## Best AI skills by category

<sub>The three highest-scoring skills in every category. Click to open.</sub>

<details>
<summary><b>Anti-slop</b> · Design Taste Frontend, Anti UI Slop, Avoid AI Writing</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Design Taste Frontend**](https://alyn.dev/skills/design-taste-frontend) | tasteskill 2.5.1, the anti-slop frontend skill. Builds professional company websites at the level… | Leonxlnx | ★ 129k | `npx alyn-cli add design-taste-frontend` |
| [**Anti UI Slop**](https://alyn.dev/skills/anti-ui-slop) | Stop coding agents from shipping generic UI. Use UIZZE's 800,000+ real web and iOS screens to build… | GitHub | ★ 42.1k | `npx alyn-cli add anti-ui-slop` |
| [**Avoid AI Writing**](https://alyn.dev/skills/avoid-ai-writing) | Audit and rewrite prose so it stops reading as machine-generated. Use this skill when asked to… | wshobson | ★ 43.5k | `npx alyn-cli add avoid-ai-writing` |

[All anti-slop skills on Alyn →](https://alyn.dev/best-claude-skills/anti-slop)

</details>
<details>
<summary><b>Design</b> · Prototype, Brand Discovery, Changelog Video</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Prototype**](https://alyn.dev/skills/prototype) | Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check… | Matt Pocock | ★ 346k | `npx alyn-cli add prototype` |
| [**Brand Discovery**](https://alyn.dev/skills/brand-discovery) | Run a structured, resumable multi-session brand identity interview across 8 modules (purpose,… | affaan-m | ★ 322k | `npx alyn-cli add brand-discovery` |
| [**Changelog Video**](https://alyn.dev/skills/changelog-video) | Turn a weekly changelog .md into a finished branded changelog video (square 1080, ~45-60s, Annie… | heygen-com | ★ 99k | `npx alyn-cli add changelog-video` |

[All design skills on Alyn →](https://alyn.dev/best-claude-skills/design)

</details>
<details>
<summary><b>Design systems</b> · Design Consultation, Stitch::Extract Design Md, Design Md</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Design Consultation**](https://alyn.dev/skills/design-consultation) | Design consultation: researches your space, proposes a complete design system, and previews fonts… | Garry Tan | ★ 144k | `npx alyn-cli add design-consultation` |
| [**Stitch::Extract Design Md**](https://alyn.dev/skills/stitch-extract-design-md) | Extract a comprehensive design system (DESIGN.md) directly from frontend source code, React, Vue,… | Google Labs | ★ 17.9k | `npx alyn-cli add stitch-extract-design-md` |
| [**Design Md**](https://alyn.dev/skills/design-md) | Analyze Stitch projects and synthesize a semantic design system into DESIGN.md files | Google Labs | ★ 17.9k | `npx alyn-cli add design-md` |

[All design systems skills on Alyn →](https://alyn.dev/best-claude-skills/design-systems)

</details>
<details>
<summary><b>Frontend</b> · Angular Developer, Figma, Remotion To Hyperframes</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Angular Developer**](https://alyn.dev/skills/angular-developer) | Generates Angular code and provides architectural guidance. Trigger when creating projects,… | affaan-m | ★ 322k | `npx alyn-cli add angular-developer` |
| [**Figma**](https://alyn.dev/skills/figma) | Bring Figma into a HyperFrames video - rendered assets, brand tokens, components, storyboard frames… | heygen-com | ★ 99k | `npx alyn-cli add figma` |
| [**Remotion To Hyperframes**](https://alyn.dev/skills/remotion-to-hyperframes) | Bring existing video code or footage into HyperFrames and verify it frame by frame against the… | heygen-com | ★ 99k | `npx alyn-cli add remotion-to-hyperframes` |

[All frontend skills on Alyn →](https://alyn.dev/best-claude-skills/frontend)

</details>
<details>
<summary><b>Web development</b> · Backend Patterns, Vercel Composition Patterns, Vercel React Best Practices</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Backend Patterns**](https://alyn.dev/skills/backend-patterns) | Backend architecture patterns, API design, database optimization, and server-side best practices… | affaan-m | ★ 322k | `npx alyn-cli add backend-patterns` |
| [**Vercel Composition Patterns**](https://alyn.dev/skills/vercel-composition-patterns) | React composition patterns that scale. Use when refactoring components with boolean prop… | Vercel | ★ 35.8k | `npx alyn-cli add vercel-composition-patterns` |
| [**Vercel React Best Practices**](https://alyn.dev/skills/vercel-react-best-practices) | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be… | Vercel | ★ 35.8k | `npx alyn-cli add vercel-react-best-practices` |

[All web development skills on Alyn →](https://alyn.dev/best-claude-skills/web-development)

</details>
<details>
<summary><b>Backend</b> · MCP Builder, Landing Report, API And Interface Design</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**MCP Builder**](https://alyn.dev/skills/mcp-builder) | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact… | Anthropic | ★ 207k | `npx alyn-cli add mcp-builder` |
| [**Landing Report**](https://alyn.dev/skills/landing-report) | Read-only queue dashboard for workspace-aware ship. Use for: landing report, version queue, ship… | Garry Tan | ★ 144k | `npx alyn-cli add landing-report` |
| [**API And Interface Design**](https://alyn.dev/skills/api-and-interface-design) | Guides stable API and interface design. Use when designing APIs, module boundaries, or any public… | Addy Osmani | ★ 124k | `npx alyn-cli add api-and-interface-design` |

[All backend skills on Alyn →](https://alyn.dev/best-claude-skills/backend)

</details>
<details>
<summary><b>Coding</b> · Codebase Design, Diagnosing Bugs, Brainstorming</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Codebase Design**](https://alyn.dev/skills/codebase-design) | Shared vocabulary for designing deep modules. Use when the user wants to design or improve a… | Matt Pocock | ★ 346k | `npx alyn-cli add codebase-design` |
| [**Diagnosing Bugs**](https://alyn.dev/skills/diagnosing-bugs) | Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug… | Matt Pocock | ★ 346k | `npx alyn-cli add diagnosing-bugs` |
| [**Brainstorming**](https://alyn.dev/skills/brainstorming) | You MUST use this before any creative work - creating features, building components, adding… | Jesse Vincent | ★ 337k | `npx alyn-cli add brainstorming` |

[All coding skills on Alyn →](https://alyn.dev/best-claude-skills/coding)

</details>
<details>
<summary><b>Code review</b> · Setup Pre Commit, Requesting Code Review, Caveman Review</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Setup Pre Commit**](https://alyn.dev/skills/setup-pre-commit) | Set up Husky pre-commit hooks with lint-staged (Prettier), type checking, and tests in the current… | Matt Pocock | ★ 346k | `npx alyn-cli add setup-pre-commit` |
| [**Requesting Code Review**](https://alyn.dev/skills/requesting-code-review) | Use when completing tasks, implementing major features, or before merging to verify work meets… | Jesse Vincent | ★ 337k | `npx alyn-cli add requesting-code-review` |
| [**Caveman Review**](https://alyn.dev/skills/caveman-review) | Compressed code review - one line per finding with location, problem and fix. Use for… | JuliusBrussee | ★ 126k | `npx alyn-cli add caveman-review` |

[All code review skills on Alyn →](https://alyn.dev/best-claude-skills/code-review)

</details>
<details>
<summary><b>Testing</b> · Migrate To Shoehorn, TDD, Benchmark Optimization Loop</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Migrate To Shoehorn**](https://alyn.dev/skills/migrate-to-shoehorn) | Migrate test files from `as` type assertions to @total-typescript/shoehorn. Use when user mentions… | Matt Pocock | ★ 346k | `npx alyn-cli add migrate-to-shoehorn` |
| [**TDD**](https://alyn.dev/skills/tdd) | Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions… | Matt Pocock | ★ 346k | `npx alyn-cli add tdd` |
| [**Benchmark Optimization Loop**](https://alyn.dev/skills/benchmark-optimization-loop) | Turn a user's improvement goal into a bounded benchmark-guided loop: define success and hard… | affaan-m | ★ 322k | `npx alyn-cli add benchmark-optimization-loop` |

[All testing skills on Alyn →](https://alyn.dev/best-claude-skills/testing)

</details>
<details>
<summary><b>DevOps</b> · Launch, Observability And Instrumentation, Shipping And Launch</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Launch**](https://alyn.dev/skills/launch) | When the user wants to plan a product or feature launch, or asks whether it's ready, when to… | Corey Haines | ★ 65.9k | `npx alyn-cli add launch` |
| [**Observability And Instrumentation**](https://alyn.dev/skills/observability-and-instrumentation) | Instruments code so production behavior is visible and diagnosable. Use when adding logging,… | Addy Osmani | ★ 124k | `npx alyn-cli add observability-and-instrumentation` |
| [**Shipping And Launch**](https://alyn.dev/skills/shipping-and-launch) | Prepares production launches. Use when preparing to deploy to production, or when asking what needs… | Addy Osmani | ★ 124k | `npx alyn-cli add shipping-and-launch` |

[All devops skills on Alyn →](https://alyn.dev/best-claude-skills/devops)

</details>
<details>
<summary><b>Security</b> · Rea Analysis Optimization, Rea Bug Fix, Rea CI Tests Audit</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Rea Analysis Optimization**](https://alyn.dev/skills/rea-analysis-optimization) | Optimize REA providers and shared analysis workflows for agent context, latency, CPU, and memory… | morluto | ★ 497k | `npx alyn-cli add rea-analysis-optimization` |
| [**Rea Bug Fix**](https://alyn.dev/skills/rea-bug-fix) | Fix a reproduced REA defect at its owning boundary; use when a tool, contract, recovery, lifecycle,… | morluto | ★ 497k | `npx alyn-cli add rea-bug-fix` |
| [**Rea CI Tests Audit**](https://alyn.dev/skills/rea-ci-tests-audit) | Audit REA CI and test suites for correctness, fixture drift, false passes, and measured… | morluto | ★ 497k | `npx alyn-cli add rea-ci-tests-audit` |

[All security skills on Alyn →](https://alyn.dev/best-claude-skills/security)

</details>
<details>
<summary><b>Data analysis</b> · Hyperframes Registry, Ab Testing, Attribution</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Hyperframes Registry**](https://alyn.dev/skills/hyperframes-registry) | About 450 ready-made HyperFrames blocks and components installed as editable source - transitions,… | heygen-com | ★ 99k | `npx alyn-cli add hyperframes-registry` |
| [**Ab Testing**](https://alyn.dev/skills/ab-testing) | When the user wants to plan, run, or read A/B tests, or asks a judgement call on one: is the result… | Corey Haines | ★ 65.9k | `npx alyn-cli add ab-testing` |
| [**Attribution**](https://alyn.dev/skills/attribution) | When the user wants to work out which marketing drives revenue, or asks whether a channel is really… | Corey Haines | ★ 65.9k | `npx alyn-cli add attribution` |

[All data analysis skills on Alyn →](https://alyn.dev/best-claude-skills/data-analysis)

</details>
<details>
<summary><b>Documents</b> · Canvas Design, Docx, PDF</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Canvas Design**](https://alyn.dev/skills/canvas-design) | Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this… | Anthropic | ★ 207k | `npx alyn-cli add canvas-design` |
| [**Docx**](https://alyn.dev/skills/docx) | Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx… | Anthropic | ★ 207k | `npx alyn-cli add docx` |
| [**PDF**](https://alyn.dev/skills/pdf) | Use this skill whenever the user wants to do anything with PDF files. This includes reading or… | Anthropic | ★ 207k | `npx alyn-cli add pdf` |

[All documents skills on Alyn →](https://alyn.dev/best-claude-skills/documents)

</details>
<details>
<summary><b>Presentations</b> · Slideshow, Nature Image2ppt, Nature Paper2ppt</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Slideshow**](https://alyn.dev/skills/slideshow) | Build a HyperFrames slideshow to present live - slides, fragment reveals, branching hotspots and… | heygen-com | ★ 99k | `npx alyn-cli add slideshow` |
| [**Nature Image2ppt**](https://alyn.dev/skills/nature-image2ppt) | Reconstruct slide images, screenshots, scanned PDFs, or image-only PPTX files as object-level… | Yuan1z0825 | ★ 57k | `npx alyn-cli add nature-image2ppt` |
| [**Nature Paper2ppt**](https://alyn.dev/skills/nature-paper2ppt) | Create or improve a Chinese academic PPTX from a scientific paper or research reading notes, with… | Yuan1z0825 | ★ 57k | `npx alyn-cli add nature-paper2ppt` |

[All presentations skills on Alyn →](https://alyn.dev/best-claude-skills/presentations)

</details>
<details>
<summary><b>Writing</b> · Domain Modeling, Writing For Agents, Writing Skills</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Domain Modeling**](https://alyn.dev/skills/domain-modeling) | Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or… | Matt Pocock | ★ 346k | `npx alyn-cli add domain-modeling` |
| [**Writing For Agents**](https://alyn.dev/skills/writing-for-agents) | Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or… | Matt Pocock | ★ 346k | `npx alyn-cli add writing-for-agents` |
| [**Writing Skills**](https://alyn.dev/skills/writing-skills) | Use when creating new skills, editing existing skills, or verifying skills work before deployment | Jesse Vincent | ★ 337k | `npx alyn-cli add writing-skills` |

[All writing skills on Alyn →](https://alyn.dev/best-claude-skills/writing)

</details>
<details>
<summary><b>Marketing</b> · Ad Creative, Ads, Benchmark Methodology</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Ad Creative**](https://alyn.dev/skills/ad-creative) | When the user wants to write or judge ad creative, or asks which ad, hook, or angle to run or kill:… | Corey Haines | ★ 65.9k | `npx alyn-cli add ad-creative` |
| [**Ads**](https://alyn.dev/skills/ads) | When the user wants to plan, run, or fix paid ads on Google, Meta, and LinkedIn, or asks a… | Corey Haines | ★ 65.9k | `npx alyn-cli add ads` |
| [**Benchmark Methodology**](https://alyn.dev/skills/benchmark-methodology) | Score a scoped competitor set into comparable profile cards: nine weighted dimensions (positioning,… | affaan-m | ★ 322k | `npx alyn-cli add benchmark-methodology` |

[All marketing skills on Alyn →](https://alyn.dev/best-claude-skills/marketing)

</details>
<details>
<summary><b>SEO & GEO</b> · AI SEO, ASO, Competitor Profiling</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**AI SEO**](https://alyn.dev/skills/ai-seo) | When the user wants to get cited and recommended in AI answers (ChatGPT, Perplexity, AI Overviews),… | Corey Haines | ★ 65.9k | `npx alyn-cli add ai-seo` |
| [**ASO**](https://alyn.dev/skills/aso) | When the user wants to audit or optimize an App Store or Google Play listing, or asks which title,… | Corey Haines | ★ 65.9k | `npx alyn-cli add aso` |
| [**Competitor Profiling**](https://alyn.dev/skills/competitor-profiling) | When the user wants to research competitors into dated profiles, or asks what a rival charges,… | Corey Haines | ★ 65.9k | `npx alyn-cli add competitor-profiling` |

[All seo & geo skills on Alyn →](https://alyn.dev/best-claude-skills/seo)

</details>
<details>
<summary><b>Sales</b> · Cold Email, Free Tools, Data Consolidate</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Cold Email**](https://alyn.dev/skills/cold-email) | When the user wants to write or run B2B cold outbound, or asks whether an opener, reason to reach… | Corey Haines | ★ 65.9k | `npx alyn-cli add cold-email` |
| [**Free Tools**](https://alyn.dev/skills/free-tools) | When the user wants to plan or build a free tool as marketing, or asks whether a tool idea is worth… | Corey Haines | ★ 65.9k | `npx alyn-cli add free-tools` |
| [**Data Consolidate**](https://alyn.dev/skills/data-consolidate) | Joins the plant's scheduled exports and connector data into one working dataset, ERP items… | Anthropic | ★ 49.7k | `npx alyn-cli add data-consolidate` |

[All sales skills on Alyn →](https://alyn.dev/best-claude-skills/sales)

</details>
<details>
<summary><b>Product management</b> · Spec Driven Development, SEO SXO, Agent Architecture</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Spec Driven Development**](https://alyn.dev/skills/spec-driven-development) | Creates specs before coding. Use when starting a new project, feature, or significant change and no… | Addy Osmani | ★ 124k | `npx alyn-cli add spec-driven-development` |
| [**SEO SXO**](https://alyn.dev/skills/seo-sxo) | Diagnose search-experience and intent mismatches using SERP page types, user stories, and persona… | AgriciDaniel | ★ 35.6k | `npx alyn-cli add seo-sxo` |
| [**Agent Architecture**](https://alyn.dev/skills/agent-architecture) | Design AI agent architectures through requirements discovery, or audit and diagnose architectural… | GitHub | ★ 42.1k | `npx alyn-cli add agent-architecture` |

[All product management skills on Alyn →](https://alyn.dev/best-claude-skills/product-management)

</details>
<details>
<summary><b>Research</b> · Research, Customer Research, Improve Animations</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Research**](https://alyn.dev/skills/research) | Investigate a question against high-trust primary sources and capture the findings as a Markdown… | Matt Pocock | ★ 346k | `npx alyn-cli add research` |
| [**Customer Research**](https://alyn.dev/skills/customer-research) | When the user wants to run or synthesize customer research, or asks what customer quotes, reviews,… | Corey Haines | ★ 65.9k | `npx alyn-cli add customer-research` |
| [**Improve Animations**](https://alyn.dev/skills/improve-animations) | Survey a codebase's animation and motion code as a senior motion advisor, then produce a… | emilkowalski | ★ 64.9k | `npx alyn-cli add improve-animations` |

[All research skills on Alyn →](https://alyn.dev/best-claude-skills/research)

</details>
<details>
<summary><b>Science</b> · Caveman Manage, Nature Paper Card, Nature Social Science</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Caveman Manage**](https://alyn.dev/skills/caveman-manage) | Inspect Caveman Cloud's experiment lifecycle and block unsafe execution. Use when asked to start,… | JuliusBrussee | ★ 126k | `npx alyn-cli add caveman-manage` |
| [**Nature Paper Card**](https://alyn.dev/skills/nature-paper-card) | Build a structured deep-reading Paper Card for one scientific paper, analysing methods,… | Yuan1z0825 | ★ 57k | `npx alyn-cli add nature-paper-card` |
| [**Nature Social Science**](https://alyn.dev/skills/nature-social-science) | 社会科学及相邻学科学术写作与选题论证工作台，覆盖选题构思、文献梳理、论证组织、学术表达四大要素。Use for… | Yuan1z0825 | ★ 57k | `npx alyn-cli add nature-social-science` |

[All science skills on Alyn →](https://alyn.dev/best-claude-skills/science)

</details>
<details>
<summary><b>Healthcare</b> · Clinical Decision Support, Clinical Reports, Clinical Trials Database</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Clinical Decision Support**](https://alyn.dev/skills/clinical-decision-support) | Prepares and validates research-only clinical decision-support evaluation, evidence-profile,… | K-Dense | ★ 60.4k | `npx alyn-cli add clinical-decision-support` |
| [**Clinical Reports**](https://alyn.dev/skills/clinical-reports) | Creates safety-bounded draft structures and runs local deterministic checks for clinical case,… | K-Dense | ★ 60.4k | `npx alyn-cli add clinical-reports` |
| [**Clinical Trials Database**](https://alyn.dev/skills/clinical-trials-database) | Query ClinicalTrials.gov via APIv2. Use when you want to search for trials by condition, drug,… | Google DeepMind | ★ 3.8k | `npx alyn-cli add clinical-trials-database` |

[All healthcare skills on Alyn →](https://alyn.dev/best-claude-skills/healthcare)

</details>
<details>
<summary><b>AI engineering</b> · Subagent Driven Development, Agent Architecture Audit, Agent Eval</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Subagent Driven Development**](https://alyn.dev/skills/subagent-driven-development) | Use when executing implementation plans with independent tasks in the current session | Jesse Vincent | ★ 337k | `npx alyn-cli add subagent-driven-development` |
| [**Agent Architecture Audit**](https://alyn.dev/skills/agent-architecture-audit) | Full-stack diagnostic for agent and LLM applications. Audits the 12-layer agent stack for wrapper… | affaan-m | ★ 322k | `npx alyn-cli add agent-architecture-audit` |
| [**Agent Eval**](https://alyn.dev/skills/agent-eval) | Head-to-head comparison of coding agents (Claude Code, Aider, Codex, etc.) on custom tasks with… | affaan-m | ★ 322k | `npx alyn-cli add agent-eval` |

[All ai engineering skills on Alyn →](https://alyn.dev/best-claude-skills/ai-engineering)

</details>
<details>
<summary><b>MCP</b> · Directory Submissions, Browser Testing With Devtools, Chatgpt App Builder</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Directory Submissions**](https://alyn.dev/skills/directory-submissions) | When the user wants to list a product in startup, SaaS, AI, MCP, and review directories, or asks… | Corey Haines | ★ 65.9k | `npx alyn-cli add directory-submissions` |
| [**Browser Testing With Devtools**](https://alyn.dev/skills/browser-testing-with-devtools) | Tests in real browsers via Chrome DevTools MCP. Use when building or debugging anything that runs… | Addy Osmani | ★ 124k | `npx alyn-cli add browser-testing-with-devtools` |
| [**Chatgpt App Builder**](https://alyn.dev/skills/chatgpt-app-builder) | DEPRECATED: This skill has been replaced by `mcp-app-builder`. Check if `mcp-app-builder` is… | Shubhamsaboo | ★ 148k | `npx alyn-cli add chatgpt-app-builder` |

[All mcp skills on Alyn →](https://alyn.dev/best-claude-skills/mcp)

</details>
<details>
<summary><b>Automation</b> · AI Regression Testing, API Connector Builder, Automation Audit Ops</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**AI Regression Testing**](https://alyn.dev/skills/ai-regression-testing) | Regression testing strategies for AI-assisted development. Sandbox-mode API testing without… | affaan-m | ★ 322k | `npx alyn-cli add ai-regression-testing` |
| [**API Connector Builder**](https://alyn.dev/skills/api-connector-builder) | Build a new API connector or provider by matching the target repo's existing integration pattern… | affaan-m | ★ 322k | `npx alyn-cli add api-connector-builder` |
| [**Automation Audit Ops**](https://alyn.dev/skills/automation-audit-ops) | Evidence-first automation inventory and overlap audit workflow for ECC. Use when the user wants to… | affaan-m | ★ 322k | `npx alyn-cli add automation-audit-ops` |

[All automation skills on Alyn →](https://alyn.dev/best-claude-skills/automation)

</details>
<details>
<summary><b>Video</b> · Animate, Animate Expo, Choreograph</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Animate**](https://alyn.dev/skills/animate) | Build an animation from scratch, making the decisions in the order that determines whether it feels… | emilkowalski | ★ 64.9k | `npx alyn-cli add animate` |
| [**Animate Expo**](https://alyn.dev/skills/animate-expo) | Build animations in React Native and Expo, making the decisions in the order that determines… | emilkowalski | ★ 64.9k | `npx alyn-cli add animate-expo` |
| [**Choreograph**](https://alyn.dev/skills/choreograph) | Coordinate several elements that animate together, decide what moves, in what order, how much they… | emilkowalski | ★ 64.9k | `npx alyn-cli add choreograph` |

[All video skills on Alyn →](https://alyn.dev/best-claude-skills/video)

</details>
<details>
<summary><b>Images & art</b> · Style Sampling, Algorithmic Art, Image</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Style Sampling**](https://alyn.dev/skills/style-sampling) | Make a new episode in a proven video style - Collage Explainer, Finance Explainer, Animated Science… | heygen-com | ★ 99k | `npx alyn-cli add style-sampling` |
| [**Algorithmic Art**](https://alyn.dev/skills/algorithmic-art) | Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration.… | Anthropic | ★ 207k | `npx alyn-cli add algorithmic-art` |
| [**Image**](https://alyn.dev/skills/image) | When the user wants to create, generate, edit, or optimize marketing images, or asks which approach… | Corey Haines | ★ 65.9k | `npx alyn-cli add image` |

[All images & art skills on Alyn →](https://alyn.dev/best-claude-skills/images)

</details>
<details>
<summary><b>Diagrams</b> · Archify, Archify Pr, Archify Tuning</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Archify**](https://alyn.dev/skills/archify) | Create validated architecture, workflow, sequence, data-flow, lifecycle/state, ERD, class, tree,… | tt-a1i | ★ 109k | `npx alyn-cli add archify` |
| [**Archify Pr**](https://alyn.dev/skills/archify-pr) | Explain git branch changes, diffs, and GitHub pull requests or GitLab merge requests with visual… | tt-a1i | ★ 109k | `npx alyn-cli add archify-pr` |
| [**Archify Tuning**](https://alyn.dev/skills/archify-tuning) | Improve Archify diagram accuracy, visual quality and complete authoring speed with fewer repairs.… | tt-a1i | ★ 109k | `npx alyn-cli add archify-tuning` |

[All diagrams skills on Alyn →](https://alyn.dev/best-claude-skills/diagrams)

</details>
<details>
<summary><b>Mobile</b> · Android Clean Architecture, iOS Clean, iOS Design Review</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Android Clean Architecture**](https://alyn.dev/skills/android-clean-architecture) | Clean Architecture patterns for Android and Kotlin Multiplatform projects, module structure,… | affaan-m | ★ 322k | `npx alyn-cli add android-clean-architecture` |
| [**iOS Clean**](https://alyn.dev/skills/ios-clean) | Remove the DebugBridge SPM package and all #if DEBUG wiring from an iOS app. Use for: clean the ios… | Garry Tan | ★ 144k | `npx alyn-cli add ios-clean` |
| [**iOS Design Review**](https://alyn.dev/skills/ios-design-review) | Visual design audit for iOS apps on real hardware. Use for: review the ios design, audit the iphone… | Garry Tan | ★ 144k | `npx alyn-cli add ios-design-review` |

[All mobile skills on Alyn →](https://alyn.dev/best-claude-skills/mobile)

</details>
<details>
<summary><b>Game development</b> · AI Behavior Trees Utility AI, Audio Design, Camera Systems</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**AI Behavior Trees Utility AI**](https://alyn.dev/skills/ai-behavior-trees-utility-ai) | Engine-neutral behavior tree and utility AI code for NPCs in any language: Blackboard, reactive… | gamedev-skills | ★ 14.8k | `npx alyn-cli add ai-behavior-trees-utility-ai` |
| [**Audio Design**](https://alyn.dev/skills/audio-design) | Engine-neutral game audio technique: bus layout, volume sliders in decibels, loudness, ducking… | gamedev-skills | ★ 14.8k | `npx alyn-cli add audio-design` |
| [**Camera Systems**](https://alyn.dev/skills/camera-systems) | Builds and tunes game cameras, engine-neutral with Godot and Cinemachine 3 mappings: 2D follow with… | gamedev-skills | ★ 14.8k | `npx alyn-cli add camera-systems` |

[All game development skills on Alyn →](https://alyn.dev/best-claude-skills/game-development)

</details>
<details>
<summary><b>Productivity</b> · Grilling, Agent Self Evaluation, Caveman</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Grilling**](https://alyn.dev/skills/grilling) | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test… | Matt Pocock | ★ 346k | `npx alyn-cli add grilling` |
| [**Agent Self Evaluation**](https://alyn.dev/skills/agent-self-evaluation) | Use after completing any non-trivial task. The agent self-rates its output on 5 axes, accuracy,… | affaan-m | ★ 322k | `npx alyn-cli add agent-self-evaluation` |
| [**Caveman**](https://alyn.dev/skills/caveman) | Terse caveman voice: answer first, fluff gone, every technical fact kept. Use for /caveman,… | JuliusBrussee | ★ 126k | `npx alyn-cli add caveman` |

[All productivity skills on Alyn →](https://alyn.dev/best-claude-skills/productivity)

</details>
<details>
<summary><b>Finance</b> · Agent Payment X402, Marketing Plan, Accounting Audit System Builder</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Agent Payment X402**](https://alyn.dev/skills/agent-payment-x402) | Add x402 payment execution to AI agents with per-task budgets, spending controls, and non-custodial… | affaan-m | ★ 322k | `npx alyn-cli add agent-payment-x402` |
| [**Marketing Plan**](https://alyn.dev/skills/marketing-plan) | When the user wants a full marketing or go-to-market plan for a client, an advised company, or… | Corey Haines | ★ 65.9k | `npx alyn-cli add marketing-plan` |
| [**Accounting Audit System Builder**](https://alyn.dev/skills/accounting-audit-system-builder) | Routes an accounting or audit request to the right module skill, from software selection through… | sickn33 | ★ 51.4k | `npx alyn-cli add accounting-audit-system-builder` |

[All finance skills on Alyn →](https://alyn.dev/best-claude-skills/finance)

</details>
<details>
<summary><b>Legal</b> · Accessibility Compliance Accessibility Audit, Solidity Security, WCAG Audit Patterns</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Accessibility Compliance Accessibility Audit**](https://alyn.dev/skills/accessibility-compliance-accessibility-audit) | Audit pages and user journeys against a declared WCAG scope. Use when identifying keyboard,… | sickn33 | ★ 51.4k | `npx alyn-cli add accessibility-compliance-accessibility-audit` |
| [**Solidity Security**](https://alyn.dev/skills/solidity-security) | Master smart contract security best practices to prevent common vulnerabilities and implement… | wshobson | ★ 43.5k | `npx alyn-cli add solidity-security` |
| [**WCAG Audit Patterns**](https://alyn.dev/skills/wcag-audit-patterns) | Conduct WCAG 2.2 accessibility audits with automated testing, manual verification, and remediation… | wshobson | ★ 43.5k | `npx alyn-cli add wcag-audit-patterns` |

[All legal skills on Alyn →](https://alyn.dev/best-claude-skills/legal)

</details>
<details>
<summary><b>Education</b> · Teach, Sync Gbrain, Aeon</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Teach**](https://alyn.dev/skills/teach) | Teach the user a new skill or concept, within this workspace. | Matt Pocock | ★ 346k | `npx alyn-cli add teach` |
| [**Sync Gbrain**](https://alyn.dev/skills/sync-gbrain) | Keep gbrain current with this repo and refresh agent search guidance in CLAUDE.md and AGENTS.md.… | Garry Tan | ★ 144k | `npx alyn-cli add sync-gbrain` |
| [**Aeon**](https://alyn.dev/skills/aeon) | This skill should be used for time series machine learning tasks including classification,… | K-Dense | ★ 60.4k | `npx alyn-cli add aeon` |

[All education skills on Alyn →](https://alyn.dev/best-claude-skills/education)

</details>
<details>
<summary><b>E-commerce</b> · Cut The Curve, Event Store Design, SEO</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Cut The Curve**](https://alyn.dev/skills/cut-the-curve) | The technique catalog: five velocity-matched SEAMS (zoom-through, INVERSE zoom-through,… | heygen-com | ★ 99k | `npx alyn-cli add cut-the-curve` |
| [**Event Store Design**](https://alyn.dev/skills/event-store-design) | Design and implement event stores for event-sourced systems. Use when building event sourcing… | wshobson | ★ 43.5k | `npx alyn-cli add event-store-design` |
| [**SEO**](https://alyn.dev/skills/seo) | Comprehensive SEO analysis for any website or business type. Full site audits, single-page… | AgriciDaniel | ★ 35.6k | `npx alyn-cli add seo` |

[All e-commerce skills on Alyn →](https://alyn.dev/best-claude-skills/ecommerce)

</details>
<details>
<summary><b>Social media</b> · Conversion Tracking, Influencer Marketing, Cuboid Carousel</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Conversion Tracking**](https://alyn.dev/skills/conversion-tracking) | When the user wants to set up, audit, or fix conversion tracking to Google Ads, Meta, GA4,… | Corey Haines | ★ 65.9k | `npx alyn-cli add conversion-tracking` |
| [**Influencer Marketing**](https://alyn.dev/skills/influencer-marketing) | When the user wants creator, influencer, or ambassador partnerships, or asks which creators fit,… | Corey Haines | ★ 65.9k | `npx alyn-cli add influencer-marketing` |
| [**Cuboid Carousel**](https://alyn.dev/skills/cuboid-carousel) | A chain of bevelled cuboids rides a travelling wave as a content carousel. HyperFrames block,… | heygen-com | ★ 99k | `npx alyn-cli add cuboid-carousel` |

[All social media skills on Alyn →](https://alyn.dev/best-claude-skills/social-media)

</details>
<details>
<summary><b>Career</b> · Interview Me, Career Ops, Continuous Discovery</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Interview Me**](https://alyn.dev/skills/interview-me) | Extracts what the user actually wants instead of what they think they should want. Achieves this… | Addy Osmani | ★ 124k | `npx alyn-cli add interview-me` |
| [**Career Ops**](https://alyn.dev/skills/career-ops) | Open-source AI job search agent -- evaluate offers, generate CVs, scan portals, track applications.… | career-ops-hq | ★ 88.1k | `npx alyn-cli add career-ops` |
| [**Continuous Discovery**](https://alyn.dev/skills/continuous-discovery) | Build a weekly cadence of customer touchpoints using Opportunity Solution Trees, assumption… | wondelai | ★ 3.4k | `npx alyn-cli add continuous-discovery` |

[All career skills on Alyn →](https://alyn.dev/best-claude-skills/career)

</details>
<details>
<summary><b>Startups</b> · Autoplan, Browse, Build Check</summary>
<br>

| Skill | What it does | By | Stars | Install |
| --- | --- | --- | --- | --- |
| [**Autoplan**](https://alyn.dev/skills/autoplan) | Auto-review pipeline for feature plans/RFCs before coding: CEO, design, eng, DX (for PR code diffs,… | Garry Tan | ★ 144k | `npx alyn-cli add autoplan` |
| [**Browse**](https://alyn.dev/skills/browse) | Drive a real browser via Aside: open pages, click flows, take screenshots, check console. Use for:… | Garry Tan | ★ 144k | `npx alyn-cli add browse` |
| [**Build Check**](https://alyn.dev/skills/build-check) | Use when coding: run the checks and tests /gstack-ship picks until green. Use for: run the checks,… | Garry Tan | ★ 144k | `npx alyn-cli add build-check` |

[All startups skills on Alyn →](https://alyn.dev/best-claude-skills/startups)

</details>

## How Alyn ranks skills

Every skill gets an [Alyn Score](https://alyn.dev/alyn-score) from 0 to 100:

| Signal | Weight | Measured by |
| --- | :-: | --- |
| Popularity | 45% | GitHub stars and real installs |
| Quality | 25% | Six checks on the SKILL.md: trigger, description, depth, resources, license, docs |
| Momentum | 15% | Star growth over the last 7 days |
| Freshness | 15% | Last push to the repository |

## Repository

| Path | Contents |
| --- | --- |
| [`cli/`](cli) | The `alyn-cli` npm package |
| [`mcp/`](mcp) | Alyn MCP setup for every client and the tool reference |
| [`skills/`](skills) | The Alyn skills |
| [`scripts/`](scripts) | The generator for this README |
| [`test/`](test) | Tests for the CLI, the skills and the README |

This README is generated from [alyn.dev](https://alyn.dev). To add a skill to Alyn, [submit it on the website](https://alyn.dev/submit). Skills listed here belong to their authors.

<br>

<p align="center">
  <sub>If Alyn saves you time, a ⭐ helps other builders find it.<br>
  MIT licensed. Last updated 2026-12-15.</sub>
</p>
