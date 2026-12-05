<p align="center">
  <a href="https://jayforge.dev">
    <img src="assets/facetlab-banner.png" alt="FacetLab — La Forge de Jay" width="100%" />
  </a>
</p>

Hey, I'm **Jay**, builder in France ([jayforge.dev](https://jayforge.dev) · `contact@facetlab.dev` · [@Coyottejay](https://x.com/Coyottejay)).

I run coding agents daily on real ops workflows and build modular AI-native tools, MCP servers and business bots that stay tied to real source data while keeping a human in charge of decisions.

### What I'm building
- **[naf2025-mcp](https://github.com/Coyottejay/naf2025-mcp)** — Zero-dependency Python MCP server + Grok Build plugin for France's switch to NAF 2025 business activity codes on Jan 1, 2027 (`47.91` flips from distance selling to retail intermediation; `47.91B` splits in 36 new codes). Installed from GitHub on Grok Build `1.0.104` (`grok mcp doctor` green on MCP `2025-11-25`, 5 tools) and tested live on `grok-4.7` with `--disable-web-search` (trace in the README — including a real edge case observed when the 36-target `47.91B` payload hits the 20 KB MCP spill cap).
- **[Vigie](https://jayforge.dev/#vigie)** *(private app — public fictional walkthrough in French)* — AI-native ops platform built out of modular business bricks: daily inbox & keyboard triage, multi-source portfolio tracking with data freshness, FAQ & tutorials library, compliance checks like NAF 2025, and draft replies written in the user's own tone (never auto-sent). Core rule: **screen-to-agent parity** behind a single scoped MCP gateway (per-agent tokens, rate limits, kill switch, audit log) so persistent business bots can read threads, check status and write follow-ups safely under the exact same rules as the UI.
- **[veille](https://github.com/Coyottejay/veille)** — Condensed security & data-breach watch distributed as an agent plugin.

### What I'm testing next
Plugging **Grok Build** into multi-agent dev & test loops (Next.js / Postgres / Playwright + MCP bricks), running deterministic faithfulness evals on official tables via API, and testing persistent bots on top of scoped MCP gateways.
