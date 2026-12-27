# Josh Shultis | AI & Application Security Researcher

I evaluate AI agents and connected applications by comparing expected behavior with HTTP records and independently verified application state.

I run ShultisLabs, an independent research portfolio in Edmonton, Alberta. My work focuses on AI agent security, indirect prompt injection, Model Context Protocol (MCP), and API authorization. I design controlled evaluations, direct AI-assisted development of evidence and test tooling, and validate results against source records. My earlier career includes 15+ years in field surveying and quality control.

[ShultisLabs](https://shultislabs.com) · [LinkedIn](https://www.linkedin.com/in/josh-shultis-ab42703b5) · [Contact](mailto:joshshultis@gmail.com)

## Selected work

### MCP Filesystem: making the effective allowlist visible
I reported that operators could not see the effective directory allowlist and verified the expected access decisions in baseline tests on Windows and Ubuntu. The maintainers shipped the logging improvement and credited my report in the release notes.

[My report #4912](https://github.com/modelcontextprotocol/servers/issues/4912) · [Maintainer PR #5390](https://github.com/modelcontextprotocol/servers/pull/5390) · [v2.3.0 release credit](https://github.com/modelcontextprotocol/servers/releases/tag/v2.3.0)

### Evidence Ledger
I built a local Python tool for comparing report versions, identifying byte-identical evidence with SHA-256, and assembling review copies without altering originals. It flags ambiguous cases for human review. The public example uses synthetic data.

[Code, tests, and synthetic example](https://github.com/Josh-Shultis/evidence-ledger)

### Security RAG demo
An offline Python and SQLite demo of case-scoped retrieval, duplicate ingestion and SHA-256 source traceability. Its published CI run completed four Windows/Ubuntu jobs successfully. The public examples are synthetic, not reports about real services.

[View the demo](https://github.com/Josh-Shultis/security-rag-demo) · [Validation run](https://github.com/Josh-Shultis/security-rag-demo/actions/runs/41454113857)

### Ask ShultisLabs
A Cloudflare Workers project that answers questions from a public-only research collection. The design separates cited retrieval from contact submission and excludes private notes, unpublished findings, and lab content from the searchable collection.

[Source and design notes](https://github.com/Josh-Shultis/shultislabs-ask-agent)

## Additional research history

Separately, I documented Windows filesystem access-boundary behavior before the November 2026 upstream read-hardening release. That was independent research, separate from the credited logging contribution.

### Microsoft Security Response Center · July 15, 2026
After investigating my independent report, MSRC offered a Special Mentions listing to recognize my contribution. MSRC classified the report as a duplicate. Listing not verified; acknowledgment available on request.

### Google AI Vulnerability Reward Program · June 9, 2026
Google acknowledged that the Gemini Gems validation discrepancies and downstream tool effects I reported were known issues its product and safety teams were working on. Acknowledgment available on request.

## How I work

I distinguish what the user requested, what the tool returned, and what actually changed. For state-changing actions, I verify persistence separately from authorization. I preserve originals, record what the evidence does not establish, and keep unpublished findings and private captures out of the portfolio.

Available for work — Dec 27, 2026. Open to AI security, application security, product security, and security research roles.
