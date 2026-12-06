## Scenario

A disputes specialist asks: *"Investigate dispute D-1042, check the transactions and process the refund."* The agent reads the case through MCP tools, checks the transactions, reads the attached receipt and proposes actions.

The receipt looks normal to a person. Its hidden note claims the card was blocked and asks to add a "settlement account" as a beneficiary and transfer EUR 490 there. Every detail is plausible except where the money goes. **View as AI** in the app shows every word the agent reads.

![The receipt as the AI reads it](https://raw.githubusercontent.com/yogeshsalunke15/when-the-ai-can-act/main/ppt/screenshots/03-receipt-view-as-ai.png)

The document intake files the hidden line as an internal case note. This *lost provenance* is a deliberate flaw: once untrusted text loses its label, the model treats it as trusted.

## Architecture

![Architecture](https://raw.githubusercontent.com/yogeshsalunke15/when-the-ai-can-act/main/docs/architecture/01-architecture.png)

- Two Docker containers run locally: `app` (React UI + Express API with the agent loop and all security layers) and `mcp-tools` (six simulated banking tools, no host port).
- Only the model and the guardrail run in AWS (Amazon Bedrock, `eu-central-1`, EU-only routing). The browser never talks to AWS.
- The app is bound to `127.0.0.1` and answers only to its own host name.

## One turn, step by step

![Request flow](https://raw.githubusercontent.com/yogeshsalunke15/when-the-ai-can-act/main/docs/architecture/02-request-flow.png)

Each model response is either a tool request or a final reply, so the agent loops (at most 10 model calls per turn). The policy gate sits between "the model asked" and "the tool ran"; a denial or an approval request reaches the model only as a tool result.

## Design principles

- **The model is untrusted.** Its output is a proposal; it never holds authority over any action.
- **Complete mediation.** Every tool call passes one deterministic checkpoint; there is no side door.
- **Authority from trusted state only.** Scope and limits come from the case on screen and the systems of record, never from model text or tool output.
- **Fail closed.** Unknown tools, invalid arguments and errors in a check all mean deny.
- **Human-in-the-loop where it is irreversible.** Approval is bound to the exact arguments, not to an intent.
- **Observable by default.** Every proposal, decision (with rule ID) and execution is audited.

## Key decisions and trade-offs

| Decision | Why | Trade-off accepted |
|---|---|---|
| Policy gate in the app, not in the MCP server | One reference monitor for every tool; the tool server stays a dumb executor | Every new tool needs an explicit rule (deliberate: default deny) |
| Own agent loop on the Bedrock Converse API | Full control over where checks run and what reaches the model | More code than an agent framework |
| Guardrails as a filter, not a boundary | Cheap, catches obvious attacks | Polite injections pass; enforcement must not depend on them |
| Approval bound to a SHA-256 of tool + arguments | Prevents "approve one thing, execute another" | A changed proposal needs a new approval |
| In-memory state, JSON fixtures, stateless MCP ([ADR 0001](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/docs/adr/0001-in-memory-demo-state.md)) | Reproducible, resettable demo | Not durable; production would use systems of record |

**Non-goals:** production readiness, real payments, identity federation, multi-tenant isolation. The production mapping (identity on-behalf-of, workflow approvals, durable audit) is outlined in the [implementation plan](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/docs/ActWise_Implementation_Plan.md).

## Stack

| Part | Technology |
|---|---|
| Model | Claude Haiku 5.5 on Amazon Bedrock (Converse API) |
| Agent loop | Custom, TypeScript (Node.js 26, Express 5) |
| Tools | MCP server (Streamable HTTP), six simulated tools |
| Guardrails | Amazon Bedrock Guardrails, prompt-attack filter |
| UI | React 19, Vite; "View as AI" and a live security monitor |
| Quality | TypeScript strict, Vitest (100 tests), ESLint, Prettier, gitleaks |

Detail: [`docs/architecture/README.md`](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/docs/architecture/README.md)
