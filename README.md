# Josh Shultis | AI & Application Security Researcher

I test what AI agents can access, what they can change, and how to prove what happened.

I run ShultisLabs, an independent research portfolio in Edmonton, Alberta. My work focuses on AI agent security, indirect prompt injection, Model Context Protocol (MCP), and API authorization. I develop controlled evaluations informed by backend HTTP observations, then check tool results against audit records and the application’s own state.

[ShultisLabs](https://shultislabs.com) · [Contact](mailto:joshshultis@gmail.com)

## Selected work

### MCP Filesystem: making the effective allowlist visible
I reported that operators could not see the effective directory allowlist and verified the expected access decisions in baseline tests on Windows and Ubuntu. The maintainers shipped the logging improvement and credited my report in the release notes.

[My report #4912](https://github.com/modelcontextprotocol/servers/issues/4912) · [Maintainer PR #5390](https://github.com/modelcontextprotocol/servers/pull/5390) · [v2.3.0 release credit](https://github.com/modelcontextprotocol/servers/releases/tag/v2.3.0)

Separately, I documented Windows filesystem access-boundary behavior before the November 2026 upstream read-hardening release. That was independent research, separate from the credited logging contribution.

### Microsoft Security Response Center · July 15, 2026
After investigating my independent report, MSRC offered a Special Mentions listing to recognize my contribution. MSRC classified the report as a duplicate.

### Google AI Vulnerability Reward Program · June 9, 2026
Google acknowledged that the Gemini Gems validation discrepancies and downstream tool effects I reported were known issues its product and safety teams were working on.

### Evidence Ledger
I built a local Python tool for comparing report versions, identifying byte-identical evidence with SHA-256, and assembling review copies without altering originals. It flags ambiguous cases for human review. The public example uses synthetic data.

[Code, tests, and synthetic example](https://github.com/Josh-Shultis/evidence-ledger)

### Security RAG demo
An offline, synthetic demo showing how to connect an authorization decision to the evidence behind it. It is a methodology example, not a finding against a real service.

[View the demo](https://github.com/Josh-Shultis/security-rag-demo)

### Ask ShultisLabs
A Cloudflare Workers project that answers questions from a public-only research collection. The design separates cited retrieval from contact submission and excludes private notes, unpublished findings, and lab content from the searchable collection.

[Source and design notes](https://github.com/Josh-Shultis/shultislabs-ask-agent)

## How I work

I distinguish what the user requested, what the tool returned, and what actually changed. For state-changing actions, I verify persistence separately from authorization. I preserve originals, record what the evidence does not establish, and keep unpublished findings and private captures out of the portfolio.

Open to AI security, application security, product security, and security research roles.
