# SalesQL for Claude

**Find B2B leads and reveal their work emails**

The [SalesQL](https://salesql.com) plugin for Claude, made and maintained by SalesQL (SALESQL LTD), the company that operates salesql.com and the SalesQL MCP server. You can use it in Claude Code, Claude chat and Cowork. The plugin connects Claude to the SalesQL MCP server and adds a guided **Find Leads** workflow.

Connect SalesQL to Claude to find, qualify and enrich B2B leads without leaving your chat. Search SalesQL's database of professionals by job title, industry, location, company size and company type, then reveal the work emails and company phone lines SalesQL holds for the people you choose. Each email comes with its verification status. Enrich individual people or companies, or lists of up to 100 records at a time, verify whether email addresses accept mail before you reach out, and check which SalesQL account is connected and its credit balance.

Search results show contact data in masked form; work contact details are returned only for the people you choose to reveal. Requires a SalesQL account: revealing contact details and verifying emails use credits from that account. Built for sales, recruiting and marketing teams doing B2B prospecting. Connect with your SalesQL login via OAuth, no API key needed. SalesQL is for business use only and must not be used to locate private individuals.

## What the plugin contains and what it sends

- **One remote MCP server**: `https://mcp.salesql.com/work/mcp` (declared in [`.mcp.json`](.mcp.json)). All data the plugin reads or sends goes to and from this server, which SalesQL operates. Claude sends it your search filters and the people, companies or email addresses you ask about. The server returns results from your SalesQL account.
- **One skill**: [`find-leads`](skills/find-leads/SKILL.md). It contains instructions only. It runs no code, fetches nothing on its own and stores nothing.
- No local commands, hooks, scripts or API keys.

## Installation

**From the Claude Directory:** once the listing is live, open SalesQL in the Directory and add it. It works in Claude chat, Cowork and Claude Code.

**In Claude Code, from this repository:**

```
/plugin marketplace add SalesQL/claude-plugin
/plugin install salesql@salesql
```

## Authentication

The plugin signs in to SalesQL with OAuth, so there are no API keys to copy or paste.

1. In Claude Code, run `/mcp` and select **salesql**. In Claude chat or Cowork, select **Connect** on the SalesQL connector.
2. Your browser opens the SalesQL login page.
3. Sign in and approve the connection.

You need a SalesQL account. The MCP server works on every SalesQL plan, including Free. For setup steps in Claude and Claude Code, example prompts, credits and troubleshooting, see the [SalesQL for Claude guide](https://salesql.com/docs/mcp/claude).

## Skills

| Skill | What it does |
| --- | --- |
| `/salesql:find-leads <business description or URL>` | End-to-end prospecting. It drafts your ideal customer profile, resolves the search filters, finds matching people, shows you a shortlist, and reveals work contact details only for the leads you approve. |

Example:

```
/salesql:find-leads we sell an AI code-review tool for mid-size software companies in Spain
```

Claude also uses the skill on its own when your request matches, for example "help me find leads for my business".

## Tools

Once you're connected, ask Claude in plain language. The SalesQL MCP server provides these tools:

| Tool | What it does | Credits |
| --- | --- | --- |
| `lookup` | Resolves valid filter values (industry, country, region, company size, company type) | Free |
| `search_people` | Finds professionals by title, company, industry, location and more. Work contact data comes back masked. | Free |
| `search_organizations` | Finds companies by name, industry, location, size, type and founding year | Free |
| `enrich_person` | Reveals one person's professional profile (current title and employer, work history, city and country), work emails and the company's phone line | Up to 1 enrichment credit |
| `enrich_person_bulk` | Reveals up to 100 people in one request | Up to 1 enrichment credit per person found |
| `enrich_organization` | Gets one company's firmographic profile | Free |
| `enrich_organization_bulk` | Enriches up to 100 companies in one request | Free |
| `verify_email` | Checks whether one email address accepts mail | 1 verification credit |
| `verify_emails_bulk` | Starts a bulk verification job for up to 500 addresses | 1 verification credit per unique address |
| `get_email_verification_job` | Reads the progress and results of a bulk verification job | Free |
| `get_account_status` | Shows the connected account's plan, credits and limits | Free |

The people tools return work contact details only: work email addresses and the company's main phone line.

Example prompts:

```
Find 20 heads of sales at SaaS companies in Spain with 51-200 employees
```

```
Reveal the work email for this LinkedIn profile: <url>
```

```
What can you tell me about stripe.com? Company size, type, founding year and LinkedIn page.
```

```
Before I send this campaign, check which of these email addresses accept mail: <addresses>
```

## Data sources, legal basis and opt-out

SalesQL (SALESQL LTD, a UK company) compiles business contact data from publicly accessible sources, such as company websites, professional directories, public registries and news; from work email addresses inferred from company email patterns; and from information contributed through the use of SalesQL's products, including its browser extension (the SalesQL Contributor Program). SalesQL processes this data under legitimate interests (Article 6(1)(f) UK and EU GDPR), supported by a documented Legitimate Interests Assessment and Data Protection Impact Assessment. Anyone listed can ask to be removed, with no SalesQL account needed, at https://salesql.com/privacy-center/remove or by emailing privacy@salesql.com. Full details: https://salesql.com/legal/privacy.

## Acceptable use

SalesQL is for B2B professional use only: sales, recruiting and marketing outreach to people in their work capacity. Don't use it to locate private individuals or to get anyone's contact details for non-business purposes. The [Acceptable Use Policy](https://salesql.com/legal/aup) and [Terms of Service](https://salesql.com/legal/terms) apply.

## Resources

- [SalesQL for Claude](https://salesql.com/docs/mcp/claude): setup in Claude and Claude Code, example prompts, tools, credits and troubleshooting
- [SalesQL developer docs](https://salesql.com/docs): API and MCP
- [SalesQL help center](https://salesql.com/help)
- [SalesQL Privacy Center](https://salesql.com/privacy-center): opt-out, access and deletion requests

## License

[MIT](LICENSE)
