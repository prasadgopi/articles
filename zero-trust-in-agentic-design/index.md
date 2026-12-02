---
title: Zero trust in agentic design.
description: User identity is not agent identity.
series: Agent identity and authorization
date: 2026-12-02
---

![Two-panel comic: a new hire asks a cheerful robot agent wearing a gold "SERVICE ACCOUNT – ALL ACCESS" badge for her bonus; it unrolls a spreadsheet of everyone's confidential bonuses. The Rollout Lead shouts "But HR checks permissions!" and the Architect replies: "It did. It checked the agent's."](img/hook-cartoon.png)

> [!SUMMARY] In short
> - Agents often reach systems through a service account or a borrowed login. The API then checks the wrong identity, or the right one with too much reach.
> - Give every call a short-lived token that names both the person and the agent.
> - Let the API that owns the data decide. Design it in from the start.

Few people would let an agent act as them. Many agents run as something worse.

Ask a team what their agent may do, and you often hear: "The MCP server uses a service account, and the downstream systems have their own authorization." Both are true. The downstream system does check, but it checks the service account. Everyone who talks to the agent gets the server's reach.

An API can only check the identity it sees.

## Where it breaks

**The service account.** A new hire asks the agent about her bonus. Trying to help, it calls the tool HR uses to list every bonus. The HR system checks the server's key, which can read everything, and returns every row. The only check left for the person is whatever the agent layer remembers to do. A [disclosed flaw in the Grafana MCP server](https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-server-identity-ssrf-20260908-csa-styl/) had the same root: callers got the server's own service-account privileges, and the log named the wrong principal.

**The borrowed login.** The agent holds the person's own token. The HR system sees the right person, but the agent carries everything she can do, for any task. Asked to read a bonus, it can also change where her pay goes, and the log says she did it.

**The partner key.** B2B APIs often give one key to a whole partner company. The supplier can enforce the company's limits and nothing finer. A partner's agent orders 2,000 units for a junior buyer whose limit is 500, and the key says yes.

## Two names in every call

Every agent call has two parties: the person and the agent. The token should name both. [OAuth token exchange](https://www.rfc-editor.org/rfc/rfc8693.html) has had room for that since 2020, so a token can read "Priya, via the assistant, via the HR MCP server". Her sign-in can also name which agent she allows to act for her.

Each hop swaps the token it received for a new one: valid for one API, scoped to the task, expiring in minutes. The API that owns the data applies its own rule to the person, so Priya gets her bonus and nobody else's. Anything beyond the task needs her approval and a new token. MCP requires a [separate token](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations) for the APIs a server calls, but does not say whose identity it carries. A service account meets that rule; token exchange keeps the person in the token.

The same pattern covers the hard cases. A system that only takes a key gets a small adapter in front that checks the person and logs both names. A partner's identity provider vouches for its buyer and her limit, and the supplier's API refuses the 2,000-unit order.

## Design it in

Identity determines which token each hop accepts and what each log records. Adding it later means changing every hop at once, with agents already in production. Done from the start, it stays small. Agents hold no access rules, and one token service issues the tokens each API checks against its own rules. That is [zero trust](https://csrc.nist.gov/pubs/sp/800/207/final) applied to agents: no standing access, only what the task needs, and every call checked where the data lives.

## A reference implementation

![Reference implementation: Priya's agent calls an HR MCP server with no access rules; each hop exchanges its token at a token service; the HR API and a payroll adapter in front of a legacy payroll system decide for the person; a partner agent orders through an orders API that applies the buyer's limit](img/fig1-reference-architecture.svg)

The same scripted agent and MCP server run three ways:

| | Service account | Borrowed login | Delegated |
| --- | --- | --- | --- |
| Priya's agent lists every bonus | All returned | Refused | Refused |
| Task is a bonus; the agent also changes her bank details | Changed | Changed | Refused |
| The HR API's log says who acted | `svc-hr-mcp` | `priya` | `priya, via assistant → hr-mcp` |
| A partner's agent orders above a buyer's limit | Accepted | — | Refused |

**The code, the tokens at every hop, and how to run it are on GitHub: [github.com/prasadgopi/agentic-design-zero-trust](https://github.com/prasadgopi/agentic-design-zero-trust)**

## What this does not solve

- Delegation across many organisations and agent hops: [Transaction Tokens](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/) and the [on-behalf-of extension for agents](https://datatracker.ietf.org/doc/draft-oauth-ai-agents-on-behalf-of-user/) are still drafts.
- Prompt injection within the person's rights: scope limits what a steered agent can reach, not what it tries.
- The data path: a RAG index copies permissions as a snapshot of who was allowed. This deserves its own article.

> [!SOURCES]
> 1. Cloud Security Alliance AI Safety Initiative, *Identity Confusion by Design: The Grafana MCP SSRF*, 8 Sep 2026 — https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-server-identity-ssrf-20260908-csa-styl/
> 2. Jones, Nadalin, Campbell, Bradley, Mortimore (eds.), *RFC 8693: OAuth 2.0 Token Exchange*, IETF, January 2020 — https://www.rfc-editor.org/rfc/rfc8693.html
> 3. Model Context Protocol, *Authorization: Security Considerations* (Access Token Privilege Restriction), specification 2026-07-28 — https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations
> 4. Tulshibagwale, Fletcher, Kasselman, *Transaction Tokens*, draft-ietf-oauth-transaction-tokens-11, IETF OAuth WG, 30 Jul 2026 — https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/
> 5. *OAuth 2.0 Extension: On-Behalf-Of User Authorization for AI Agents*, IETF individual draft — https://datatracker.ietf.org/doc/draft-oauth-ai-agents-on-behalf-of-user/
> 6. Rose, Borchert, Mitchell, Connelly, *SP 800-207: Zero Trust Architecture*, NIST, August 2020 — https://csrc.nist.gov/pubs/sp/800/207/final
