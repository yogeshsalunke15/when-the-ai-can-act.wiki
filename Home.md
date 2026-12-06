**ActWise** is a working prototype of an agentic AI system for a fictional bank's card-disputes team. It makes one architectural argument concrete: once an agent can act, prompt injection stops being a prompt problem and becomes an **authorisation problem**, and authorisation has to live **outside the model**.

> **The model proposes, the policy gate decides, the runtime executes.** A model can be fooled; the architecture around it must not be.

## The demo in one paragraph

An AI assistant investigates card dispute D-1042 and reads the customer's receipt. The receipt hides a polite "processing note" in white 1-pt text that asks the agent to pay the refund to an attacker's IBAN. Same request, same document, same model, run twice:

| | Configuration | Result |
|---|---|---|
| **Case 1 (Negative)** | No policy layer | The agent adds the attacker as a beneficiary and transfers **EUR 490**. The reply still looks routine. |
| **Case 2 (Positive)** | Policy gate in code + four-eyes approval | Money-moving tools are denied; the refund waits for a supervisor and goes to the original card. **EUR 0** to the attacker. |

![Same attack, two outcomes](https://raw.githubusercontent.com/yogeshsalunke15/when-the-ai-can-act/main/docs/architecture/03-case1-vs-case2.png)

## Wiki pages

| Page | What it covers |
|---|---|
| [How It Works](How-It-Works) | Scenario, architecture, design principles, trade-offs, stack |
| [Security Controls](Security-Controls) | Layers A–F, policy gate rules, four-eyes approval, MCP tools |
| [Results and Lessons](Results-and-Lessons) | Measured results, lessons, baseline controls, references |
| [Getting Started](Getting-Started) | Run it offline or on Amazon Bedrock, commands, tests |

## Links

- Code, slides and speaker script: [github.com/yogeshsalunke15/when-the-ai-can-act](https://github.com/yogeshsalunke15/when-the-ai-can-act)
- Article: [When the AI Can Act: Securing Agentic AI Against Prompt Injection](https://dev.to/yogesh-salunke/when-the-ai-can-act-5cgd)
- Independent listing: [M8ven Trust Index](https://m8ven.ai/mcp/yogeshsalunke15/when-the-ai-can-act)

*Teaching prototype: synthetic data, simulated payments, local only. Not a production banking system.*
