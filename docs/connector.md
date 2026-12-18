# 4s8-ai connector guide

The connector lets you run 4s8-ai checks from inside Claude and other clients that
support the Model Context Protocol (MCP).

Server address: `https://app.4s8-ai.com/v1/mcp`

**Who writes the answer.** The result of a check is written by the AI agents of 4s8-ai, not
by the assistant you ask. Your assistant passes your request to 4s8-ai and shows you what
comes back. The agents run on 4s8-ai infrastructure, operated by Tuluko Group OÜ, and
use large language models from OpenAI, Google, Anthropic and xAI, chosen per check.

## 1. What the connector does

Eight checks are available through the connector.

**Your documents**

- **Check a statement against a document.** Which parts of a statement a source document supports, contradicts or never mentions, each with the exact quote. Compares texts only; it does not say whether anyone is telling the truth.
- **Organise case evidence into one index.** One numbered index of your case material showing where each item came from, its date and what is missing. It organises only; it does not judge what the evidence proves.
- **Build a sourced timeline of events.** A dated timeline where every event has a source and a confidence mark, plus the gaps and the places where sources disagree.
- **Match incident facts to your policies.** Which clauses of your policy an incident touches, where a control may not have been followed and what reviewers still need to ask. It does not decide whether anyone breached a policy or law.
- **Compare a company's statements over time.** Where a company's statements, filings or interviews differ over time, side by side in neutral words, with questions to clear up each difference.
- **Map who is linked to whom in your documents.** The companies, people, places and events in your documents and the links the text states between them, with weak links flagged and steps to check them.

**Open sources**

- **Summarize adverse media on a company.** One page of published allegations about a company - fraud, bribery, money laundering, sanctions - grouped by type, with how many sources repeat each and where each case stands.
- **Check how reliable a news source is.** What kind of source an article is, which reliability signs it shows, which claims nothing backs up and which primary documents to cite instead.

Each result is also saved in your 4s8-ai history, where you can open it again or share
it.

## 2. How to connect

1. In Claude, open the connectors settings and add a custom connector with the server
   address above.
2. Claude opens the 4s8-ai sign-in page. Sign in with Google. If you do not have an
   account yet, one is created at this step.
3. Review the consent screen and allow access. Claude can then find and run the checks
   listed above on your behalf. It cannot see your balance history, change your
   account or reach anything else.

You can see every connected application and revoke its access at any time in your 4s8-ai
profile, under connected applications. Revoking takes effect immediately.

## 3. How to use it

Ask in your own words. For example:

- "Here is our press release and the audit report [paste both]. Which parts of the press release does the report support, contradict or not mention?"
- "Build a sourced timeline of the incident from these notes and emails: [paste]."
- "Summarize adverse media on Wirecard AG."

Most checks work on the material you give: paste the text or give links to the
documents. For open-source checks, name the company and, if you have it, the country.

A check usually takes one to three minutes. The assistant waits for it and returns the
result.

## 4. Tools

The connector exposes three tools to the assistant:

- `list_solutions` — finds the checks available to your account, by name or by what
  you want to do. Read-only.
- `run_solution` — runs one check with your request. This is the only tool that uses
  your balance, and your assistant asks you before calling it unless you have allowed
  it to run without asking.
- `get_solution_run` — returns the status and the result of a check that is still
  running or has finished. Read-only.

The assistant sees only the name and the short description of each check. The
instructions a check runs on are never sent to it.

## 5. Accounts and billing

- You need a 4s8-ai account. Signing in on the consent screen is enough to
  create one. A new account starts with a welcome credit that you can spend on your
  first checks.
- Each check is paid from the prepaid balance of that account, on the same terms as in
  the 4s8-ai application. The result says how many credits the check used.
- When the balance is not enough, the check does not start and the assistant gets a
  message with a link to the top-up page.
- Nothing is charged through Claude or by Anthropic. Billing is between you and Tuluko
  Group OÜ under the [Terms of Service](https://4s8-ai.com/terms-of-service/).
- Up to three checks can run at the same time on one account; request rates are
  limited to protect the service.

## 6. What is sent and stored

- **What we receive.** Only what the assistant passes in a tool call: the check to run
  and your request to it — the documents, text, links, company or period you gave
  and any identifier. We do not receive the rest of your conversation, your files or
  the assistant's memory.
- **What we store.** The request and the result are saved as a chat in your 4s8-ai
  history, marked as started through the connector, together with the record of
  what ran and how many credits it used.
- **How to delete it.** Delete the chat in your 4s8-ai account. Retention of
  account and billing records is described in the
  [Privacy Policy](https://4s8-ai.com/privacy-policy/).
- **What the checks read.** The material you pass in the request. The adverse media
  and source reliability checks, and checks you give links to, also read openly
  published pages.

What you may and may not use the checks for is set out in the
[Acceptable Use Policy](https://4s8-ai.com/acceptable-use-policy/).

## 7. What the results are not

- Material for a person's review — not legal advice, a KYC/AML clearance, a risk
  score or a finding of fact. The checks compare and organise texts; they do not
  decide whether anyone told the truth, breached a policy or law, or did what an
  allegation says.
- "Nothing found" covers only what was actually checked; each result names what was
  not checked.
- Commercial databases such as World-Check, Dow Jones or LexisNexis are not used and
  are never claimed.
- A check is a single run, not ongoing monitoring. Results are produced with AI models
  and can be wrong; verify what matters against the cited source.

## 8. Troubleshooting

- **The sign-in page does not open or the connection fails.** Remove the connector in
  Claude and add it again; make sure pop-ups are allowed for the sign-in page.
- **"Not enough balance".** Open the link in the message, top up, and ask the
  assistant to run the check again.
- **The assistant says no suitable check was found.** Ask it to list the available
  4s8-ai checks, then name the one you need.
- **The result did not arrive.** Ask the assistant to get the result of the last run.
  It is also in your 4s8-ai history.
- **You want to stop access.** Revoke the application in your 4s8-ai
  profile, or remove the connector in Claude.

## 9. Support and operator

Questions and problems: contact@4s8-ai.com. 4s8-ai is operated by
Tuluko Group OÜ, registry code 14335661, Tuukri tn 19-315, 10120 Tallinn, Estonia.
