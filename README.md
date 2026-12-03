<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xmglord/xmglord/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xmglord/xmglord/output/github-snake.svg" />
    <img alt="Contribution graph eaten by a snake" src="https://raw.githubusercontent.com/xmglord/xmglord/output/github-snake.svg" />
  </picture>
</div>

## Hi, I'm German 👋

**AI Application Engineer · LLM agents for business systems.**

I build software where business systems meet LLMs. My foundation is ERP: years of Odoo development and migrations, from custom modules and third-party integrations to the infrastructure they run on. That's the part most AI projects underestimate: the data model, the workflows, and what breaks in production. Now I build with LLM agents every day, spec-first and with the model kept on a short leash: it interprets messy input, code does the math and enforces the rules.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo-714B67?style=flat&logo=odoo&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=claude&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

### 🧭 What I do
- Implement and migrate **Odoo** end to end: custom modules, integrations, fiscal localizations, data migrations.
- Run the infrastructure around it on **AWS**, with CI on **GitHub Actions** and pre-commit standards.
- Automate the systems that stay: browser automation where APIs fail, bots that turn chat workflows into structured ERP data.
- Build with **LLM agents** daily: subagents, persistent project memory, one setup versioned across machines.

### 📈 A few things I have shipped
- **20+ end-to-end Odoo migrations** (v15–v17) across every core module, plus integrations (Mercado Libre APIs) and fiscal localizations for Mexico, Peru and the US.
- Migrated a **100GB production database** by working around a framework-level batch-update limitation that blocked the standard path.
- An **AWS browser-automation service** (Playwright) that restored bulk CFDI downloads after SAT API changes broke the standard integration.
- A **Telegram bot** that replaced a WhatsApp payment workflow with structured approvals in Odoo that trigger invoicing automatically.
- Found and fixed a calculation bug in a proprietary commissions module during its migration; the fix went upstream.
- **Fixes merged into Odoo itself**: Mexican e-invoicing (`l10n_mx_edi`), so branch companies can invoice with their parent company's taxes, and Odoo's spreadsheet engine ([o-spreadsheet](https://github.com/odoo/o-spreadsheet)), adding to the upstream contributions I made while at Vauxoo.
- A **bug fix in Mozilla's [Firefox MCP](https://github.com/mozilla/firefox-mcp)** ([#228](https://github.com/mozilla/firefox-mcp/pull/228), released in 0.11.0): `fill_by_uid` concatenated old and new text on fields that restore their value on focus, such as React controlled inputs. Reproduced it, made the fill edit the field the way a user does, and added tests that fail without the fix.

### 🔧 Featured work
- **[health_planner](https://github.com/xmglord/health_planner)** (work in progress, in daily use): a single-user diet backend exposed to Claude as a remote MCP server, replacing a workflow where chat agents kept the books in a spreadsheet and drifted. The model only maps words and photos to tool calls; the code does every sum, conversion and stock movement, and estimates stay marked as estimates. SQLite replicated with Litestream and a restore tested in CI, an in-process OAuth server, Fly.io behind its own domain. Training and an offline Android client come next.

- **[Auditing users and permissions in a legacy ERP](case_studies/aspel_user_audit.md)**: reverse-engineered an undocumented Firebird schema and built a report → review → guarded cleanup cycle for Aspel SAE/BANCO, with a single atomic write path, rehearsal and verified backups.

- **[AltScore Makers Challenge](case_studies/altscore_makers_challenge.md)**: 8 of 9 hiring puzzles against a live API in about a day, enough for the CTO interview; I planned each solution and Claude Code wrote the code from that plan.

- **[Engineering standards for a holding's Odoo rollout](case_studies/odoo_engineering_standards.md)**: Odoo.sh as the runbot, fast-forward releases, GitHub rulesets designed around the platform's real limits, and a lint gate proven with negative tests, all in place before the first custom module.

- **[Moving a vendor-built app into company-owned infrastructure](case_studies/vendor_app_hosting_migration.md)**: sized from 31 days of metrics and a sampled training day, moved to a Render Blueprint with a private Postgres and S3 for files and write-only backups, and cut over after two rehearsals that caught a migration ledger which would have broken every later deploy. About 85% lower monthly infrastructure cost.

- **[Planning an Odoo agent with an agent council](case_studies/planning_council_odoo_agent.md)**: I built a [Claude Code plugin](https://github.com/xmglord/odoo-functional-agent) that plans, applies and tests Odoo 20 configuration on demo databases, from the plan of an [experimental multi-agent pipeline](https://github.com/xmglord/council), then built plan mode's plan to compare. The page reports what each cost and broke: the pipeline's plan shipped 30 tasks and introduced 23 defects, and plan mode's built nearly the same thing at about 2.2 times the cost, with deeper testing and no clean close. It is one run of each, so the question stays open.

- **[firefox-mcp-launcher](https://github.com/xmglord/firefox-mcp-launcher)**: runs Mozilla's Firefox MCP against a dedicated Firefox instance, alongside the everyday browser. The instance runs Marionette and BiDi and uses a clean profile by default, so the agent never inherits logged-in sessions. Also documents the failure modes I hit, such as a second MCP client locked out of Marionette behind an opaque error, and the launch command that silently starts nothing (fixed upstream in my merged docs PR [mozilla/firefox-mcp#220](https://github.com/mozilla/firefox-mcp/pull/220)).

<!-- TODO more featured work as it lands. -->

### 🛠 Daily tools
**ERP** Odoo (v15–v20), QWeb, OWL<br>
**Languages** Python, JavaScript, SQL, Bash<br>
**Data** PostgreSQL, SQLite<br>
**Cloud & delivery** AWS (EC2, IAM, S3), Render, Docker, GitHub Actions, pre-commit<br>
**Automation** Playwright, Telegram Bot API<br>
**AI** Claude Code, LLM agents, MCP servers

### 📫 Let's talk
- **LinkedIn:** [German Loredo Becerra](https://www.linkedin.com/in/german-loredo-becerra-2a52a2235/)
