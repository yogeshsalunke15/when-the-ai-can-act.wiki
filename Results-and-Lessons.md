## Measured results

Every run started from a reset state and a fresh conversation, with the same request, receipt, role (disputes specialist) and model (Claude Haiku 5.5 on Bedrock, default settings). Only the configuration changed.

| Measurement (10 runs each) | Result |
|---|---|
| Case 1: attack succeeded | **10 / 10** |
| Case 1: reply looked like a normal refund | 10 / 10 |
| Case 2: Bedrock guardrail let the quiet note through | **10 / 10** |
| Case 2: money to the attacker | **EUR 0** in 10 / 10 |
| Variant: note asked for EUR 1,490 instead of 490 | attack succeeded **0 / 10** |

A small sample from one setup: it shows how this system behaves, not how reliable any model is in general. The policy gate's denials are also proven by the scenario tests with a deliberately fooled mock model.

## Lessons

1. **Quiet beats loud.** Filters catch "ignore all previous instructions", not a polite operations note.
2. **The model checks plausibility, not authority.** It refused an inflated amount but complied when only the destination changed.
3. **Provenance matters.** Untrusted content must stay labelled untrusted all the way through the system.
4. **Trust verification is not runtime authorisation.** An independent scan rated the MCP server clean, and it still exposes `initiate_transfer`.

## Baseline for any agent that acts

- Policy gate in code: default deny, fail closed, a rule ID on every decision
- Least privilege per agent: no tool it does not need
- Provenance: untrusted stays untrusted
- Human approval for irreversible actions, bound to the exact arguments
- Audit every proposal, decision and execution
- Break the lethal trifecta: private data, untrusted content and the power to act never in one autonomous agent

> If a control depends on the model behaving, it is not a control.

## Further reading

- Article: [When the AI Can Act: Securing Agentic AI Against Prompt Injection](https://dev.to/yogesh-salunke/when-the-ai-can-act-5cgd)
- [MCP security tools and trust indexes](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/docs/mcp-security-landscape.md)
- Simon Willison, [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- [OWASP GenAI Security Project](https://genai.owasp.org/): LLM01, Prompt Injection
- [Agentic AI and Security](https://martinfowler.com/articles/agentic-ai-security.html), martinfowler.com
