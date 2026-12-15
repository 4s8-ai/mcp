# 4S8 plugin for Claude Code

Connects Claude Code to the 4S8 server and adds a skill that tells Claude when to use
the checks and how to show their results. Nothing runs on your computer.

**Who writes the answer.** The result of a check is written by 4S8's own AI agents, not
by the assistant you ask. Your assistant passes your request to 4S8 and shows you what
comes back. The agents run on 4S8's infrastructure, operated by Tuluko Group OÜ, and
use large language models from OpenAI, Google, Anthropic and xAI, chosen per check.

## Sign in

After the plugin is added, open the list of connected servers in Claude Code, choose
4S8 and sign in in the browser. A new account starts with a welcome credit.

## What is included

- 4S8 server with three tools: list the checks, run a check, get the result of a run.
- Skill that picks the right check and shows its result as a designed report with every finding, source and date.

## Checks

- Your documents: a statement against a document, case evidence in one index, a
  sourced timeline of events, incident facts against your policies, a company's
  statements over time, who is linked to whom in your documents.
- Open sources: adverse media on a company, how reliable a news source is.

## Data and billing

The plugin sends only what Claude writes in a tool call: the check to run and the
request to it, including any text you ask it to pass. Each run is paid from your
prepaid 4S8 balance.
