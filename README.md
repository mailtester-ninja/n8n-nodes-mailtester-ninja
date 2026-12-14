# n8n-nodes-mailtester-ninja

The official [MailTester Ninja](https://mailtester.ninja) node for [n8n](https://n8n.io). Verify email addresses in real time inside any workflow, and find a person's work email from their name and company domain.

Every check talks to the recipient's own mail server over SMTP and stops before any message is sent. You get a plain verdict back, and MailTester Ninja keeps no copy of the addresses you verify.

[Installation](#installation) · [Credentials](#credentials) · [Operations](#operations) · [Usage](#usage) · [Example workflows](#example-workflows) · [Compatibility](#compatibility) · [Resources](#resources)

## Installation

In n8n, open **Settings > Community Nodes**, select **Install**, and enter:

```
n8n-nodes-mailtester-ninja
```

See the n8n guide to [installing community nodes](https://docs.n8n.io/integrations/community-nodes/installation/) for self-hosted setups.

## Credentials

Create a **MailTester Ninja API** credential and paste your key:

- **Free API token** (starts with `mtf_`): 50 checks a day, one request every 30 seconds, no card. Get one at https://mailtester.ninja/free-email-verification-api/
- **Paid key** (starts with `sub_`): from 100,000 checks a day, see https://mailtester.ninja/verify-emails-unlimited/

The key is sent as the `key` query parameter. **Test** checks that the key is accepted without probing any mail server.

## Operations

### Verify

Checks one address. Output:

| Field                   | Meaning                                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| `code`                  | `ok` valid, `ko` invalid, `mb` uncertain                                                                   |
| `message`               | `Accepted`, `Rejected`, `Catch-All`, `No MX`, `MX Error`, `Disposable`, `Timeout`, `SPAM Block`, `Limited` |
| `email`, `domain`, `mx` | The address checked, its domain and the mail server that answered                                          |

Treat `mb` as uncertain, never as valid: a catch-all domain accepts every address, so no single mailbox can be confirmed there.

### Find (paid key)

Takes a first name, a last name and a company domain. MailTester Ninja tests the 6 most common patterns (`first.last`, `flast`, `first`, `firstlast`, `first_last`, `f.last`) one by one on its server and returns the first address the mail server accepts. It stops early on catch-all domains (the most common pattern is then given in `guess`), domains without a mail server and disposable domains. Personal email providers such as gmail.com are not searched. Each pattern tested counts as one verification. Output: `found`, `email`, `format` (the pattern found, such as `first.last`), `confidence` (`high` with first and last name, `medium` with an initial, `low` with the first name only), `guess`, `code`, `message`, `domain`, `tried`, `tested` (every address checked, with its verdict), `reason`.

## Usage

- **Clean sign-ups:** Webhook or form trigger, then **Verify**, then an **If** node on `code` equal to `ok` before you write to your CRM.
- **Clean a list:** Google Sheets rows, then **Verify**, then write `code` and `message` back to the sheet.
- **Enrich leads:** a row with first name, last name and company domain, then **Find**, then your outreach tool.
- **AI agents:** the node can be used as a tool by the n8n AI Agent, so the agent can check an address before it sends anything.

The node paces its requests to stay within your key's rate, so you do not need **Wait** nodes: one request every 30 seconds with a free token, about 11 every 10 seconds on Starter and Pro, 23 on Ultimate. Executions that share a key in the same n8n instance share that rate. If the key is also used somewhere else at the same time and the API still answers HTTP 429, the node pauses for 11 seconds, retries once, then stops with a clear error.

## Example workflows

Two starter workflows and ten single-purpose recipes are in [`examples/`](examples/). In n8n, open **Workflows > Import from File**, then select your **MailTester Ninja API** credential in the MailTester Ninja node.

- [`verify-new-signups.json`](examples/verify-new-signups.json): a webhook receives a sign-up, **Verify** checks the address, and an **If** node sends valid addresses (`code` = `ok`) to your CRM and the others to review.
- [`find-work-email.json`](examples/find-work-email.json): a lead with first name, last name and company domain goes through **Find**, and an **If** node on `found` routes it to your outreach tool (paid key).

### Ten manual workflows

[Setup and downloads](https://mailtester.ninja/integrations/n8n/#templates). Import a JSON file in n8n, select your MailTester Ninja credential and replace the example data in **Edit sample input**. Each workflow stops at its output. It does not update a contact or send a message. Review your n8n execution retention settings before using personal data. Checks count against your quota. A free token permits one verification every 30 seconds.

| Workflow | Output |
| --- | --- |
| [Classify a new signup](examples/recipes/signup.json) | Return a review decision without making a signup or sending mail. |
| [Deduplicate a mailing list](examples/recipes/deduplicate.json) | Trim whitespace and remove exact duplicates before verification. |
| [Build a catch-all review queue](examples/recipes/review.json) | Keep only inconclusive results and include the provider response. |
| [Prepare an invalid-address report](examples/recipes/invalid.json) | Export rejections for review without deleting contacts. |
| [Prepare CRM validation fields](examples/recipes/crm.json) | Map each result to email, status, reason and a UTC check date. |
| [Summarize list quality](examples/recipes/summary.json) | Count each verdict and calculate the share of accepted recipients. |
| [Group results by recipient domain](examples/recipes/domains.json) | Count verdicts per recipient domain without including addresses in the final output. |
| [Prepare an accepted-address export](examples/recipes/accepted.json) | Return unique accepted addresses only. Check consent separately before sending. |
| [Review work email matches](examples/recipes/finder.json) | Separate confirmed matches from guesses and missing results. Paid Finder access required. |
| [Measure Finder usage](examples/recipes/finder-cost.json) | Report the number of patterns tested per domain. Paid Finder access required. |

## Compatibility

Built with the n8n node CLI on n8n Nodes API version 1. No runtime dependencies.

## Resources

- [MailTester Ninja API documentation](https://mailtester.ninja/api/)
- [OpenAPI specification](https://mailtester.ninja/openapi.json)
- [n8n integration guide](https://mailtester.ninja/integrations/n8n/)
- [n8n community nodes documentation](https://docs.n8n.io/integrations/#community-nodes)

## License

[MIT](LICENSE.md)

### Audit an existing batch locally

[Download the domain audit workflow](examples/domain-audit.json). Import it into n8n and run the sample, then replace the array in **Paste verification results** with your own email and code pairs. The CSV groups unique mailboxes by domain and flags conflicting verdicts. It omits addresses, although inputs can remain in n8n execution history. This workflow requires no API calls.
