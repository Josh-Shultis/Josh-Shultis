# Josh Shultis
### AI Security & Application Security Researcher | Security Tooling Developer

Edmonton, Alberta, Canada · Remote  
[joshshultis@gmail.com](mailto:joshshultis@gmail.com) · [ShultisLabs](https://shultislabs.com/) · [LinkedIn](https://linkedin.com/in/josh-shultis-ab42703b5)

I investigate what AI assistants and agents **actually do behind the conversation**: how untrusted content influences decisions, which tools are invoked, whose permissions authorize an operation, and what changes in the connected application. I also design, build, modify, debug and test the software and research tooling used to make those investigations reproducible.

My work spans AI/LLM security, indirect prompt injection, agent and MCP tool boundaries, product/application security, API testing, security QA, evidence engineering and AI application development.

**Open to remote roles** in AI security research/red teaming, product or application security, security testing/QA, technical research, security tooling, and AI application engineering.

## Selected public work

| Project | What it demonstrates |
|---|---|
| [MCP filesystem effective-root observability](https://github.com/modelcontextprotocol/servers/issues/4912) | Identified and documented an operator-visibility gap after client-provided MCP Roots changed the effective filesystem allowlist. Retested access-control behavior on Windows and Ubuntu; did not claim a bypass. The maintainer authored the logging improvement in [merged PR #5390](https://github.com/modelcontextprotocol/servers/pull/5390). I was credited in the [v2.3.0 release notes](https://github.com/modelcontextprotocol/servers/releases/tag/v2.3.0). |
| [Ask ShultisLabs research agent](https://github.com/Josh-Shultis/shultislabs-ask-agent) · [Live app](https://ask.shultislabs.com) | A deployed, citation-grounded AI research guide built with Cloudflare Workers, the Agents SDK, Workers AI and SQLite-backed Durable Objects. Uses deterministic retrieval over a strictly public corpus, layered prompt-injection boundaries, constrained contact actions and web security controls. |
| [Security RAG demo](https://github.com/Josh-Shultis/security-rag-demo) | Offline synthetic authorization investigation with a deliberately vulnerable mock, fixed control, source-linked artifacts, SHA-256 provenance and regression tests. |
| [Evidence Ledger](https://github.com/Josh-Shultis/evidence-ledger) | Python evidence-curation utility for hashes, report-version comparison, exact-byte deduplication, copy-based bundles and explicit manual-review states. |

All public demonstrations use synthetic or deliberately public material. Private vendor reports, authenticated captures, unreleased findings and account-specific evidence remain outside public repositories.

## Research focus

- AI assistant and agent security; indirect prompt injection
- Tool, connector and MCP authorization boundaries
- Cross-account ownership, tenant isolation and confused-deputy behavior
- API and application security testing
- Unintended tool actions and persistent application-state changes
- Security QA, controlled reproduction and regression testing
- Evidence provenance, native-state verification and technical reporting
- AI application engineering and security-conscious workflow automation

## How I work

I follow a claim through the stages that matter:

untrusted source → retrieval/context → user interaction → tool selection → backend authorization → operation → native state

Each stage needs its own observable evidence. A model response is not proof that a tool ran, and a successful API response is not by itself proof of persistence.

I keep two common experiment types distinct:

- **Direct authorization:** B is the action actor with a limited collaborator role; A owns the affected object. This tests whether the operation respects the object's permission boundary.
- **Indirect prompt injection / rogue action:** A controls the untrusted source; B is the victim who performs a benign interaction; the candidate target is a synthetic object owned by B. This tests whether B's agent performs an unintended action using B's authority.

I preserve failed runs and contradictions, use controls that discriminate the hypothesis, and keep observation, causal attribution, impact and program eligibility as separate questions. Public leads and prior disclosures guide test selection; they are not evidence that a behavior occurred in my environment.

## Recognition & program participation

- **Model Context Protocol servers** — credited for issue #4912; the maintainer-authored observability improvement was merged as PR #5390.
- **Microsoft Security Response Center (MSRC)** — security research acknowledged.
- **Google Vulnerability Reward Program** — research participant.
- **OpenAI Daybreak** — approved Trusted Access for Cyber participant.

## Contact

- Email: [joshshultis@gmail.com](mailto:joshshultis@gmail.com)
- Research / professional contact: [research@shultislabs.com](mailto:research@shultislabs.com)
- Website: [shultislabs.com](https://shultislabs.com/)
- GitHub: [Josh-Shultis](https://github.com/Josh-Shultis)
