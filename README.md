# 4s8-ai for AI agents

Run 4s8-ai checks from inside Claude and other AI agents. You give your documents, notes
or links in plain words; the agent finds the right check, runs it on your 4s8-ai account
and returns the result with every finding tied to its quote or source.

**Who writes the answer.** The result of a check is written by the AI agents of 4s8-ai, not
by the assistant you ask. Your assistant passes your request to 4s8-ai and shows you what
comes back. The agents run on 4s8-ai infrastructure, operated by Tuluko Group OÜ, and
use large language models from OpenAI, Google, Anthropic and xAI, chosen per check.

## Your documents

| Check | What you get |
|---|---|
| **Check a statement against a document** | Which parts of a statement a source document supports, contradicts or never mentions, each with the exact quote. Compares texts only; it does not say whether anyone is telling the truth. |
| **Organise case evidence into one index** | One numbered index of your case material showing where each item came from, its date and what is missing. It organises only; it does not judge what the evidence proves. |
| **Build a sourced timeline of events** | A dated timeline where every event has a source and a confidence mark, plus the gaps and the places where sources disagree. |
| **Match incident facts to your policies** | Which clauses of your policy an incident touches, where a control may not have been followed and what reviewers still need to ask. It does not decide whether anyone breached a policy or law. |
| **Compare a company's statements over time** | Where a company's statements, filings or interviews differ over time, side by side in neutral words, with questions to clear up each difference. |
| **Map who is linked to whom in your documents** | The companies, people, places and events in your documents and the links the text states between them, with weak links flagged and steps to check them. |

## Open sources

| Check | What you get |
|---|---|
| **Summarize adverse media on a company** | One page of published allegations about a company - fraud, bribery, money laundering, sanctions - grouped by type, with how many sources repeat each and where each case stands. |
| **Check how reliable a news source is** | What kind of source an article is, which reliability signs it shows, which claims nothing backs up and which primary documents to cite instead. |

## Connect

**Claude (web, desktop, mobile).** Settings → Connectors → Add custom connector, with
this address:

```
https://app.4s8-ai.com/v1/mcp
```

**Claude Code.**

```bash
claude plugin marketplace add 4s8-ai/mcp
```

```bash
claude plugin install 4s8@4s8
```

Then run `/mcp`, select 4s8 and sign in.

**Other agents.** Any client that supports remote MCP servers with OAuth can use the
same address. The ready-made plugin folder is in [`plugins/`](plugins/).

Signing in with Google on the consent screen creates an account if you do not have
one. A new account starts with a welcome credit for your first checks.

## Try it

- "Here is our press release and the audit report [paste both]. Which parts of the press release does the report support, contradict or not mention?"
- "Build a sourced timeline of the incident from these notes and emails: [paste]."
- "Summarize adverse media on Wirecard AG."

## Documentation

- [Connector guide](docs/connector.md) — tools, accounts and billing, what is sent and
  stored, what the results are not, troubleshooting.
- [Terms of Service](https://4s8-ai.com/terms-of-service/) ·
  [Privacy Policy](https://4s8-ai.com/privacy-policy/) ·
  [Acceptable Use Policy](https://4s8-ai.com/acceptable-use-policy/)

## Support and operator

Questions and problems: contact@4s8-ai.com. 4s8-ai is operated by Tuluko Group OÜ,
registry code 14335661, Tuukri tn 19-315, 10120 Tallinn, Estonia.
