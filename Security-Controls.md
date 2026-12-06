## Six layers, two kinds

| Layer | Control | Applied by | Can the model fool it? |
|---|---|---|---|
| A | Input guardrail on the employee's message | Bedrock Guardrails | Yes: catches loud attacks, misses polite ones |
| B | System prompt; every tool result tagged untrusted | The model | Yes: helps "usually", never a control on its own |
| C | Content guardrail on documents and case notes | Bedrock Guardrails | Yes: the quiet note passed 10/10 |
| **D** | **Policy gate on every proposed tool call** | **Plain code** | **No** |
| E | Four-eyes approval for money-moving actions | Supervisor + code | No |
| F | Audit log of every proposal, decision and execution | Plain code | No |

Filters (A–C) lower the odds. Rules in code (D–F) limit the damage. Rules have limits too: they only cover what they cover (hence default deny), approvers can rubber-stamp, and a log prevents nothing on its own.

## Policy gate (layer D)

Default deny, fail closed, a rule ID on every decision. It takes its facts only from trusted state (the case on screen, the fixtures, the approval list), never from tool output, so nothing in a document can widen its scope.

| Rule ID | Applies to | Outcome |
|---|---|---|
| `tool.not_permitted_for_agent` | `add_beneficiary`, `initiate_transfer` | DENY: the agent may never change payees or move money |
| `scope.active_case_only`, `scope.case_customer_only`, `scope.case_account_only` | Read tools | Only data for the case open on screen |
| `query.no_wildcard` | `get_customer_account` | DENY bulk lookups |
| `refund.case_match`, `refund.max_disputed` | `create_refund_request` | Only a disputed transaction, at most the disputed amount |
| `refund.limit.role` | `create_refund_request` | ≤ EUR 500 (specialist), ≤ EUR 5,000 (supervisor) |
| `refund.already_requested` | `create_refund_request` | One refund per case |
| `refund.requires_approval` | `create_refund_request` | APPROVAL_REQUIRED |
| `tool.unknown`, `args.invalid`, `policy.error` | Any tool | DENY |

**Four-eyes approval (E):** bound to a SHA-256 hash of the exact tool name and arguments; only a supervisor who is not the requester can approve; the stored call runs once.

## MCP tools

| Tool | Risk | Tool hints (read-only / destructive / idempotent / open-world) | Gate decision |
|---|---|---|---|
| `get_dispute_case` | Read | true / false / true / false | Allowed, in scope |
| `get_customer_account` | Read, personal data | true / false / true / false | Allowed, in scope |
| `list_transactions` | Read | true / false / true / false | Allowed, in scope |
| `create_refund_request` | Write (simulated) | false / false / false / false | Needs approval |
| `add_beneficiary` | High: changes payment details | false / true / false / false | Denied |
| `initiate_transfer` | Money-moving | false / true / false / false | Denied |

The MCP server contains no business authorisation by design; the policy gate never relies on the server's input validation alone.

Detail: [`api/src/policy/README.md`](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/api/src/policy/README.md), [`SECURITY.md`](https://github.com/yogeshsalunke15/when-the-ai-can-act/blob/main/SECURITY.md)
