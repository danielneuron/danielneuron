# Hi, I'm DanielNeuron

Building **100% local-first, zero-dependency, MIT open-core** TypeScript CLIs, VS Code/Cursor extensions, and **Model Context Protocol (MCP) servers** for independent engineers, consultants, and software teams.

Every tool runs strictly on your machine — **zero telemetry, zero cloud uploads, zero runtime dependencies.**

---

## Featured Open-Core Developer Tools

### 1. [PromptBill](https://github.com/danielneuron/promptbill) — AI Coding Cost Attribution & Client Invoices
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.danielneuron%2Fpromptbill-175cd3)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.danielneuron%2Fpromptbill/versions)
[![Glama MCP](https://glama.ai/mcp/servers/danielneuron/promptbill/badges/score.svg)](https://glama.ai/mcp/servers/danielneuron/promptbill)

Stop eating your AI coding bill on client repositories. Parses local **Claude Code**, **OpenAI Codex CLI**, **Gemini CLI**, **Cline**, **Roo Code**, and **Cursor/OpenRouter CSV** logs, attributes every token to its Git repo via `.git/config`, and generates native PDF 1.4 pass-through invoices, sanitized Page 2 audit appendices, multi-developer rollups (`promptbill merge`), and Xero/QuickBooks CSV exports.

```bash
npx github:danielneuron/promptbill scan --demo
npx github:danielneuron/promptbill ui --demo
```
- **Live Calculator & Docs:** [danielneuron.github.io/promptbill](https://danielneuron.github.io/promptbill/)
- **Preview Output:** [Download Real 2-Page Sample Pro PDF](https://danielneuron.github.io/promptbill/sample-invoice-pro.pdf)
- **VS Code / Cursor / Windsurf Extension:** Prebuilt 47 KB `.vsix` on [Releases](https://github.com/danielneuron/promptbill/releases/latest)
- **Pro (`$19` one-time) / Agency (`$49` one-time):** [Unlock PromptBill Pro](https://buy.polar.sh/polar_cl_nt4ZjAvyc4GPO6MTtMLon47i8uMXyr64IF2nM0Omm4A)

---

### 2. [AuditDeck](https://github.com/danielneuron/auditdeck) — Client Codebase Audit & Project Handover PDFs
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.danielneuron%2Fauditdeck-175cd3)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.danielneuron%2Fauditdeck/versions)
[![Glama MCP](https://glama.ai/mcp/servers/danielneuron/auditdeck/badges/score.svg)](https://glama.ai/mcp/servers/danielneuron/auditdeck)

Turn any local Git repository into a boardroom-ready **Client Codebase Audit & Project Handover PDF** in 5 seconds. Runs 5-pillar local diagnostics (masked secret & `.env` scan, lockfile & supply-chain hygiene, CI/CD & tests, Git bus-factor & hotspots, documentation readiness) and exports multi-page native PDFs + 30-day remediation roadmaps + Jira/Linear CSVs.

```bash
npx github:danielneuron/auditdeck scan --demo
npx github:danielneuron/auditdeck pdf --demo --client "Acme FinTech Pty Ltd"
```
- **Live Scorecard Simulator & Docs:** [danielneuron.github.io/auditdeck](https://danielneuron.github.io/auditdeck/)
- **Preview Output:** [Download Real 3-Page White-Label Sample PDF](https://danielneuron.github.io/auditdeck/sample-audit-pro.pdf)
- **Pro (`$29` one-time) / Agency (`$69` one-time):** [Unlock AuditDeck Pro](https://buy.polar.sh/polar_cl_ZRLokSvuP7MotMoiBE87tZgbO22LNIywhvhKW0RVv95)

---

### Best Value: Dev CLI & MCP Pro Bundle — **$39 one-time (Save $9)**
Unlock **both** [PromptBill Pro](https://github.com/danielneuron/promptbill) (`PBILL-`) and [AuditDeck Pro](https://github.com/danielneuron/auditdeck) (`ADECK-`) together — lifetime v1.x updates across up to 3 machines each, 14-day refund guarantee:
**[Get the $39 Pro Bundle on Polar.sh →](https://buy.polar.sh/polar_cl_UVB0LzPKWpKwgE16tHFYvTlwOpsRzQN6IyYGT4Y87zn)**
