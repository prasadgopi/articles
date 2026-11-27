---
title: Agent-ready is not agent-safe.
description: Eight design principles for APIs that agents call.
series: Integration contracts for non-deterministic callers
date: 2026-11-27
---


![Two-panel comic: a Rollout Lead announces the Order API is now an MCP server, done in one click; days later he holds two identical invoices, and the Architect says: "The agent asked twice. Your API said yes twice."](img/hook-cartoon.png)

> [!SUMMARY] In short
> - An agent decides its calls at run time, so the same input can lead to a different call.
> - Retries and protocol re-issues can turn one intended order into two. Tool hints such as `idempotentHint` describe; they do not enforce.
> - Put the MCP servers you host behind the same gateway as the API, then teach that gateway eight design principles.

An existing API can now become an MCP server in a few clicks: API gateway products will publish an API's existing operations as MCP tools, one tool per operation. Anthropic's tool-design guidance calls this out: "[A common error we've observed is tools that merely wrap existing software functionality or API endpoints](https://www.anthropic.com/engineering/writing-tools-for-agents)".

A wrapper changes how the API is called. It does not change who decides what to call. A program's decision (which call, with what intent) is written in code, so you can test it once and know it. An agent computes its decision from the input, the context and the wording of its tool descriptions.

![Same input, two kinds of caller: a program's decision is written in code and repeats; one input to an agent fans out into an intended order, a duplicate order, or a wrong-intent update](img/fig1-same-api-two-callers.svg)

Give an agent the same input and it might make the intended call, retry with a new key so a second order lands, or read "reorder" as "change" and call `update_order`. None of these paths is written down anywhere you can review.

## What others have found

- Four models given identical inputs at temperature 0.7 produced "2.3-4.2 distinct action sequences per 10 runs" ([Mehta](https://arxiv.org/abs/2602.11619), ICML 2026 workshop).
- Temperature 0 does not reliably fix it. In [tau-bench](https://arxiv.org/abs/2406.12045), with the agent at temperature 0.0 and a simulated user at 1.0, gpt-4o completed 61.2% of retail tasks on one try and under 25% on all eight.
- Determinism can be engineered: [Thinking Machines](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) made 1,000 temperature-0 completions identical with batch-invariant kernels. Wording still moves the decision. Editing tool descriptions alone gave a tool "up to 10× more usage" ([Faghih et al.](https://arxiv.org/abs/2505.18135v2), EMNLP 2025).
- The protocol adds duplicates of its own. MCP 2026-07-28: "a broken response stream loses the in-flight request; clients MUST re-issue it as a new request with a new request ID" ([changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)). Tool annotations such as `idempotentHint` are hints, and clients "MUST consider tool annotations to be untrusted unless they come from trusted servers" ([tools spec](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)).

## Where the contract lives

Put the contract outside the model. An instruction in the prompt is one more input the model weighs. A rule in the gateway applies to every call.

Anyone can wrap your API in an MCP server, and the API owner has no say in who does it or what its tool descriptions say. So put the MCP servers you host behind the same API gateway as the API. Every agent call then passes the gateway twice: once as a tool call, where it sees the tool and its arguments, and once as an API call, where it sees the write. Anyone else's MCP server over your API still meets the second pass.

Most teams already have the door. Few have taught it what an agent needs. A gateway that authenticates the calling application and rate-limits it does not, on its own, know which agent is behind the call, recognise a re-issued write, or remember what the caller read before it writes.

Two things stay outside any gateway: tools built into the agent host, such as shell and file access, and MCP servers you do not host. For those, whoever runs the agent pins the tool descriptions it was approved to see.

![One API gateway on both hops: the agent's tool calls pass the MCP hop (sole path, identity, pinned tool contract, budget) to the MCP servers you host, whose API calls pass the API hop (sole path, identity, one intent one write, approval, a stale read cannot write, declared compensation) to the existing API. Built-in agent tools and MCP servers you do not host stay outside the gateway and are pinned on the agent side.](img/fig2-contract-layer.svg)

## Eight design principles

You likely use most of these patterns already. What changed is the caller.

| # | Principle | Where | Why |
| --- | --- | --- | --- |
| 1 | **Sole path.** Agent traffic reaches your tools and your API only through the gateway; only the gateway holds downstream credentials | Both hops | If the agent can route around a control, the control does not hold. Tools built into the agent host bypass anything in front of MCP; the [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/) notes shell risk applies "whether the tool arrived via MCP or was built into the host" |
| 2 | **Identity per action.** Every call carries who asked, which agent, which tool version | Both hops | Audit and budgets need a key, and MCP 2026-07-28 [removed protocol-level sessions](https://modelcontextprotocol.io/specification/2026-07-28/changelog) |
| 3 | **One intent, one write.** The gateway derives an idempotency key per intended action, so retries and re-issues map to the same key | API hop | The re-issue rule above. [Stripe](https://docs.stripe.com/api/idempotent_requests)'s keys exist to "safely repeat the request without risk of creating a second object" |
| 4 | **Approval outside the prompt.** The destructive class needs an approval, decided on the operation *and* its arguments | API hop | The spec says a human SHOULD be able to deny invocations. A policy that sees only tool names cannot tell "delete one draft" from "delete all" |
| 5 | **Pinned tool contract.** A hash of each tool description; a change fails closed until re-approved | MCP hop | The "rug pull" ([Invariant Labs](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks)), and wording moves decisions |
| 6 | **Budget as a contract term.** A ceiling per agent identity or trace (`traceparent`) | MCP hop | An agent stuck in a loop spends money and rate limit until someone notices |
| 7 | **A stale read cannot write.** The gateway adds the version the caller read to each write; a write with no read is refused | API hop | [RFC 9110 section 13.1.1](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match): `If-Match` exists "to prevent accidental overwrites when multiple user agents might be acting in parallel on the same resource" |
| 8 | **Declared compensation.** Every write declares its undo; the gateway logs it per step | API hop | Saga and compensating transaction |

The principles split along your read path and your write path. On the read path, identity, budget and the pinned tool contract do the work, the gateway notes the version each caller read, and a cache absorbs the repeated reads agents make. The write path needs all eight. A read-only API, such as a public weather service, has only a read path, so the principles apply only partially.

Use them as questions when you buy a gateway or an agent platform, and as a roadmap when you build one.

## A reference implementation

Same agent. Same API. Same orders. One path bills the customer twice.

A small bookstore's REST API has two operations, `get_book` and `place_order`, published as MCP tools by a one-click wrapper. A scripted agent places the same orders twice: once straight through the wrapper, and once with the wrapper and the API behind one gateway.

![Reference implementation: a scripted agent calls a bookstore MCP wrapper and its REST API, either directly or through one gateway on both hops: the MCP hop checks identity and pinned tools, the API hop checks the intent key, the version and the approval policy](img/fig3-reference-implementation.svg)

Through the wrapper alone, a lost response becomes two orders, a price change between read and order goes unnoticed, a 50-copy order goes through with no one asked, and an edited tool description reaches the agent. Behind the gateway, the same calls end in one order, a refusal until the agent reads again, a wait for a person, and a blocked call.

The code, and how to run it: [github.com/prasadgopi/agent-contract-layer](https://github.com/prasadgopi/agent-contract-layer)

## What this does not solve

- Intent equivalence (principle 3): nothing defines when two calls with different parameters are the same action. Stripe [rejects](https://docs.stripe.com/api/idempotent_requests) a reused key with different parameters; MCP describes errors as feedback the model can use to "retry with adjusted parameters". Whether to reject or supersede has to be decided per tool.
- Backends without versions (principle 7): a conditional write needs a backend that exposes a version.
- Prompt injection: the principles limit what a steered call can do. They do not stop the model being steered.
- Read-only does not mean harmless: a response can carry instructions aimed at the model.
- Agent identity (principle 2): delegation standards are still forming.
- Wrong answers: a call that meets all eight principles can still be the wrong call.

> [!SOURCES]
> 1. Model Context Protocol, *Tools*, specification 2026-07-28 — https://modelcontextprotocol.io/specification/2026-07-28/server/tools ; changelog — https://modelcontextprotocol.io/specification/2026-07-28/changelog
> 2. Hungerford, Morrow, Chang, *Tool Annotations as Risk Vocabulary: What Hints Can and Can't Do*, MCP blog, 16 Mar 2026 — https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/
> 3. Anthropic, *Writing effective tools for agents — with agents*, 11 Sep 2025 — https://www.anthropic.com/engineering/writing-tools-for-agents
> 4. Aman Mehta, *When Agents Disagree With Themselves*, arXiv:2602.11619, v2 15 Jul 2026, ICML 2026 workshop — https://arxiv.org/abs/2602.11619
> 5. Yao, Shinn, Razavi, Narasimhan, *tau-bench*, arXiv:2406.12045, 17 Jun 2024 — https://arxiv.org/abs/2406.12045
> 6. Horace He and Thinking Machines, *Defeating Nondeterminism in LLM Inference*, 10 Sep 2025 — https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/
> 7. Faghih et al., *Tool Preferences in Agentic LLMs are Unreliable*, EMNLP 2025, arXiv:2505.18135v2 — https://arxiv.org/abs/2505.18135v2
> 8. Beurer-Kellner, Fischer, *MCP Security Notification: Tool Poisoning Attacks*, Invariant Labs, 1 Apr 2025 — https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks
> 9. Stripe API reference, *Idempotent requests* — https://docs.stripe.com/api/idempotent_requests
> 10. Fielding, Nottingham, Reschke (eds.), *RFC 9110: HTTP Semantics*, IETF, June 2022, section 13.1.1 — https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match
