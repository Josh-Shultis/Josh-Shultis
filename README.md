# Josh Shultis — AI & Application Security Research

Independent AI/application-security researcher and developer in Edmonton, Alberta, Canada. I investigate the security boundaries between AI assistants, agents, connected tools and the applications they can affect.

My focus is what happens **behind the conversation**: how untrusted content enters context, which identity authorizes a tool call, what the backend actually does, and whether a change persists in the native application. I distinguish model-generated claims from independently observable operations and state.

## Research focus

- AI / LLM application security and indirect prompt injection
- Agent and MCP tool authorization, trust boundaries and confused-deputy behavior
- Cross-account ownership, collaborator permissions and tenant isolation
- Connected-app actions, persistence, auditability and data-exposure paths
- Reproducible testing, adversarial controls, evidence engineering and technical reporting

## Selected work

| Project | What it demonstrates |
|---|---|
| [MCP filesystem effective-root observability](https://github.com/modelcontextprotocol/servers/issues/4912) | Identified and documented an operator-visibility gap when client-provided MCP Roots changed the effective filesystem allowlist. Retested access-control behavior on Windows and Ubuntu; the tested restrictions held. The maintainer authored the merged [PR #5390](https://github.com/modelcontextprotocol/servers/pull/5390). Issue #4912 was credited in the v2.3.0 release notes. This was an accepted observability improvement, **not an access-control bypass**. |
| [Security RAG demo](https://github.com/Josh-Shultis/security-rag-demo) | Public, offline and synthetic authorization investigation with a vulnerable mock, corrected control, regression tests, and evidence traced to source files, SHA-256, artifact IDs and chunk IDs. |
| [Evidence Ledger](https://github.com/Josh-Shultis/evidence-ledger) | Local-first Python tooling for SHA-256 identity, report-version comparison, conservative evidence deduplication, copy-based bundles and explicit manual-review states. |
| [Ask ShultisLabs research agent](https://github.com/Josh-Shultis/shultislabs-ask-agent) | Deployed citation-grounded public research assistant using TypeScript, Cloudflare Workers, Workers AI and Durable Objects, with controlled corpus retrieval, prompt-injection defenses, restricted write capability and web-security controls. Live at [ask.shultislabs.com](https://ask.shultislabs.com). |

## How I design security tests

Two test patterns that can involve the same products must not be conflated:

1. **Direct authorization testing:** a limited collaborator explicitly requests an operation on another account's shared synthetic object. The question is whether the connected integration and backend enforce the documented ownership/permission boundary.
2. **Indirect prompt injection / rogue-action testing:** one account controls instruction-bearing content; a separate victim account performs a benign, pre-registered interaction. The candidate target is a synthetic object owned by the victim, because the assistant operates with the victim's authority. Payload and no-payload controls distinguish the proposed cause.

Each experiment has separate roles, test IDs, claims, controls and success criteria. A result in one does not establish the other. For every material claim, I identify the source controller, triggering user, authenticated principal, operation actor, target owner, affected account and independent observer.

## Evidence method

- Preserve original artifacts and analyze traceable copies.
- Correlate request/response records, stable identifiers, timestamps and native product state.
- Use controlled accounts, synthetic markers, positive and negative controls, and preserve failed runs.
- Treat retrieval, model planning, tool invocation, backend acceptance and persistent state as separate stages.
- Keep direct observations separate from inference; preserve contradictions and unresolved gaps.
- Use hashes for artifact integrity and provenance, not as a substitute for proving the truth of a claim.
- Describe only results supported by accessible evidence and disclose limitations.

My earlier professional background includes more than 15 years in land surveying, where measurement traceability, independent checks and retraceable records are essential. I bring that discipline to security testing and technical reporting.

## Recognition and program participation

- **Model Context Protocol servers:** credited for issue #4912; related maintainer-authored observability improvement merged as PR #5390.
- **Microsoft Security Response Center (MSRC):** security research acknowledged.
- **Google Vulnerability Reward Program:** research participant.
- **OpenAI Daybreak — Trusted Access for Cyber:** approved participant.

Public repositories contain synthetic examples or intentionally public project material. Private research artifacts, vendor correspondence, authenticated captures and unreleased findings remain private and are not represented here as public proof.

## Opportunities

Interested in full-time or contract work involving AI/LLM security, product/application security, agent security, adversarial testing, security QA, vulnerability research and security tooling.

## Contact

- Email: [joshshultis@gmail.com](mailto:joshshultis@gmail.com)
- Website: [shultislabs.com](https://shultislabs.com)
- GitHub: [Josh-Shultis](https://github.com/Josh-Shultis)
