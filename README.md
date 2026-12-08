### Hi, I'm Prakhar 👋

**I build the pipelines behind search growth:** SERP data pipelines, LLM automation with guardrails,
MCP tools and content analytics that run unattended in production.

My newest project, **workflow-agent-env**, is independent work on testing AI agents. The other featured projects were
built for an edtech content team and run (or ran) in production. Their public repos are sanitised copies with a
fictional brand and generated data.

🌐 **[prakhar-jaiswal.netlify.app](https://prakhar-jaiswal.netlify.app)** · [AI agent test results](https://prakhar-jaiswal.netlify.app/demo/workflow-agent-env/) · live demos: [AI Overview dashboard](https://prakhar-jaiswal.netlify.app/demo/ai-overview-citation-tracker/) · [GSC chat app](https://gsc-mcp-server-prakhar998.streamlit.app/)

**Stack:** Python · pandas · Gemini / OpenRouter · MCP · Google Search Console & Sheets APIs ·
SERP APIs · WordPress REST · n8n · GitHub Actions · Streamlit · Vercel · pytest

#### Featured

| Project | What it does |
|---|---|
| [**workflow-agent-env**](https://github.com/Prakhar-998/workflow-agent-env) | A test bench for AI agents that do office work: 15 tasks, realistic tool failures, and grading based on what actually changed. First result: Gemini 3.5 Flash-Lite solved 64% (95% range 50–77%). A second model is in progress. |
| [**ai-overview-citation-tracker**](https://github.com/Prakhar-998/ai-overview-citation-tracker) | Measures whether Google's AI Overviews cite your pages: live SERPs through a provider chain with fallback, citation matching with an audit trail, cost guards. 570+ tests. |
| [**gsc-mcp-server**](https://github.com/Prakhar-998/gsc-mcp-server) | Search Console as MCP tools for Claude, Cursor and other clients, plus a Streamlit chat app on the same tools with Gemini function calling. |
| [**content-decay-engine**](https://github.com/Prakhar-998/content-decay-engine) | Daily pipeline over page-level GSC data: trends that count only when % change and slope agree, CTR compared with what the position should earn, flags ranked by clicks at stake. Output to Sheets and Slack. |
| [**llm-internal-linker**](https://github.com/Prakhar-998/llm-internal-linker) | Internal links for WordPress drafts: code picks the targets, Gemini picks the words, and a validator with about 25 rules rejects anything that changes meaning. Runs every 30 minutes. |
| [**docx-to-cms-llm-pipeline**](https://github.com/Prakhar-998/docx-to-cms-llm-pipeline) | Turns Word docs into CMS entries: Gemini structured output, slugs and HTML enforced in code, and a resumable bulk importer for a CMS with no API. |
| [**n8n-seo-content-pipeline**](https://github.com/Prakhar-998/n8n-seo-content-pipeline) | n8n workflow from keyword to WordPress draft: a brief from competitor pages, a Gemini writer, generated images uploaded and placed. |

**How I build:** LLMs for judgement, code for anything that must be exact · real data over guesses ·
retries, fallbacks and cost caps · tests and CI on every repo.
