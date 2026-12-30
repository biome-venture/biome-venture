# Biomee — Pure-HTTP B2B Data Actors, MCP & Workflows

We build fast, zero-browser **B2B data extraction Actors** on [Apify](https://apify.com/biomee?utm_source=github&utm_medium=profile_readme&utm_campaign=b2b_workflows) with Pay-Per-Event pricing — **dead, 404, or empty targets cost $0**.

> **Free to test:** Apify gives every account **$5/month in free usage credits** (enough for ~1,000+ enriched domains/month, no credit card required).

## Published Actors

| Actor | What It Does | Pricing (PPE) |
| :--- | :--- | :--- |
| **[B2B Website Contact & Lead Enricher](https://apify.com/biomee/b2b-domain-lead-enricher?utm_source=github&utm_medium=profile_readme&utm_campaign=b2b_workflows)** | Deduplicated business emails, live DNS MX/SPF/DMARC, 40+ tech stack signatures & hiring/pricing signals (`40/40` live sites enriched, `82.5%` email coverage in 50-domain QA) | `$0.003` / enriched domain + `$0.001` / MX-verified email (`$0` on 404/parked) |
| **[ATS Expansion Jobs API](https://apify.com/biomee/ats-expansion-jobs-api?utm_source=github&utm_medium=profile_readme&utm_campaign=b2b_workflows)** | Live engineering & GTM openings across Greenhouse, Lever (US/EU), Ashby, and SmartRecruiters with 45+ tech stack signals | `$0.003` / job extracted (`$0` on 404/empty) |

## Ready-to-Use Toolkit

- **MCP Server (`npx` / Official MCP Registry `io.github.biome-venture/apify-b2b-workflows`):** `npx -y github:biome-venture/apify-b2b-workflows`
- **Agent Skill (`npx skills`):** `npx skills add biome-venture/apify-b2b-workflows --skill b2b-domain-lead-enrichment`
- **n8n, Make & Clay Templates:** [`biome-venture/apify-b2b-workflows`](https://github.com/biome-venture/apify-b2b-workflows)
