# Is Social Fetch Safe? What the Vendor's Own Security Questionnaire Admits, What It Actually Protects, and Where the Risk Really Lands (Full Pricing and Refund Rules Included)

Social Fetch has no SOC 2 report, no ISO 27001 certification, and no independent penetration test. The company says so itself in a security questionnaire dated 21 November 2026, in a section that lists what it doesn't have right next to what it does.

None of that is evidence of a breach or of sloppy handling. It is evidence that nobody outside the company has checked. Whether that matters depends on what you're doing with a social-media data API: a solo developer wiring up an agent to pull public posts is asking a different question from a procurement team that needs a document to file.

This article goes through what the official documents actually say, what the product does to protect keys and accounts, where your data physically sits, what the refund policy really allows, and the cases where you should use something else.

> **Quick verdict:** Claim the 100 free credits a new account gets without a card and test the endpoints you care about before paying anything. If the data holds up, Starter at $29/month for 18,000 credits covers most single-agent and small-monitoring workloads. Move up only when you're consistently burning through credits.
>
> 👉 [Start with the free credits and see current plan pricing](https://socialfetch.dev/r/cash20)

## Plans and prices at a glance

Every figure below is as shown on the official pricing page as of 21 November 2026. One standard request costs one credit, and some routes cost more than one.

| Plan | Monthly | Credits per month | Yearly billing | Best for | Sign up |
| --- | --- | --- | --- | --- | --- |
| New account credits | $0 | 100, once, no card | Not applicable | Testing endpoint coverage and data quality | [Free credits](https://socialfetch.dev/r/cash20) |
| Pay-as-you-go packs | From $14 | Pack size not published | Credits don't expire | Sporadic or unpredictable volume | [See pack pricing](https://socialfetch.dev/r/cash20) |
| Starter | $29 | 18,000 | $310 (about $25.83/mo) | One agent or a small monitoring job | [Get Starter](https://socialfetch.dev/r/cash20) |
| Growth | $79 | 50,000 | $850 (about $70.83/mo) | Several agents or a team dashboard | [Get Growth](https://socialfetch.dev/r/cash20) |
| Scale | $225 | 150,000 | $2,430 (about $202.50/mo) | Production volume, SSO add-on, 12-month activity logs | [Get Scale](https://socialfetch.dev/r/cash20) |
| Pro | From $999 | Not published | Not published | Enterprise buyers who need a quote | [Ask about Pro](https://socialfetch.dev/r/cash20) |

Yearly billing saves about 10% on each tier: $38 on Starter (10.9%), $98 on Growth (10.3%), $270 on Scale (10%). That's a real budget line on Scale and pocket change on Starter, so don't commit to twelve months to save $38.

The per-credit price barely moves between tiers. Starter works out at $0.00161 per credit, Growth $0.00158, Scale $0.00150. That's a 7% spread from cheapest to most expensive. Choosing Growth over Starter because it looks like better value per credit doesn't hold up; pick the tier that matches your monthly volume and change it when the volume changes.

Pro starts at $999/month and the public page doesn't list its credit allocation or feature details. At that level, ask support in writing rather than inferring from the tiers below.

## The things Social Fetch doesn't have

This is the part most write-ups skip. All of it comes from the company's own security page and questionnaire, both marked as of 21 November 2026.

- **No SOC 2, Type I or Type II.** The audit hasn't been started.
- **No ISO 27001 certification.**
- **No independent penetration test.** There is no report to share because none was commissioned.
- **No paid bug bounty.** Vulnerabilities go to support@socialfetch.dev with SECURITY in the subject line.
- **No contractual uptime SLA**, and no formal recovery time or recovery point objective.
- **No restore drill of their own.** Database backups are the database provider's point-in-time restore (currently 7 days of history) plus scheduled snapshots and manual ones before maintenance. There is no copy outside that provider.
- **No EU-only or customer-selected data region.** Processing is mainly in the United States.
- **No SAML SSO and no SCIM Groups.** SSO is OpenID Connect; directory sync is SCIM 2.0 for users only.
- **2FA can't be enforced across a workspace.** Each person turns it on for their own account.
- **No static application security testing tool.** Changes rely on type checking, linting, automated tests and code review.
- **No formal patch SLA** for security fixes, and no incident response tabletop exercise yet.
- **No encryption-at-rest claim** for the short-lived cache.

Read that list as a description of a small company, because that's what it is: Social Freak Ltd, company number 14659411, registered in England and Wales, with three people on the team page. Publishing this list is unusually direct. The same three people cannot produce the audit trail an enterprise buyer needs.

If your security review starts with "send us your SOC 2", you can stop reading here. No amount of further research will produce the document.

## What it does do

The controls that exist are specific, and several of them address the incidents small API vendors actually have.

**Keys.** API keys carry an `sfk_` prefix, the server stores only a hash, and the full secret is shown once at creation. Keys can be named, disabled and deleted in the dashboard. Owners and admins can disable or delete any key in the workspace, and can set a monthly credit limit on an individual key that is checked before the request runs. Remove someone from a workspace and the keys they created stop working.

**Accounts.** Passwords are hashed with scrypt, minimum 10 characters, and checked against a breached-password list when set or changed (only the first five characters of the hash leave the server). Email must be verified before login. Authenticator-app 2FA with backup codes is available, and sessions record IP address and user agent. You can sign in with email and password or OAuth through Google and GitHub.

**Access control.** Four roles: Owner, Admin, Member, Billing. Members manage only the keys, monitors and webhooks they created. Custom roles need Enterprise or the Scale add-on. Membership, invitation, role and sign-in configuration changes are written to a workspace activity log with the acting person and a timestamp, visible to owners and admins, kept 90 days (12 months on Scale).

**Encryption.** TLS for connections to the website, dashboard and public API. Database and object storage encrypted at rest by the cloud provider. Identity-provider client secrets encrypted in the application layer with AES-256-GCM.

**Shipping code.** Direct pushes to the integration branch are refused. Production deploys from pull requests into main, and both the daily release and hotfixes run the full CI suite: tests, type checks, linting, migration checks, dependency audit and secret scanning. The company's owner approves and merges the daily release. A release that fails its health check rolls back. Dependencies are pinned by lockfile, and package versions less than seven days old are refused by default, with an explicit exception for security fixes.

**Reporting and notice.** Breach notification happens without undue delay and, where feasible, within 72 hours of learning about a breach affecting customer personal data, with details added in stages. New subprocessors get at least 30 days' advance notice where practicable, and customers can raise a documented data-protection objection during that window.

No outsider has audited any of this. It is still a more specific set of answers than plenty of vendors with a compliance logo produce in a questionnaire.

👉 [Compare the plans and open an account with the free credits](https://socialfetch.dev/r/cash20)

## Where your data goes, and how long it stays

The infrastructure is American, and the subprocessor list is public but explicitly non-exhaustive.

Vercel hosts the website, dashboard and public API and also fetches some data directly; its production processing region is listed as unconfirmed. Railway runs fetching, rendering and background work in US East (Northern Virginia). A dedicated browser-rendering host runs on Amazon Web Services in US East (Northern Virginia). The primary PostgreSQL database sits on Neon in US East (Northern Virginia). Upstash handles cache, rate limits and queues, Cloudflare handles network security, content delivery and object storage, Twilio SendGrid sends email, and Stripe takes payments.

Each provider holds its own certifications. Vercel has SOC 2 Type 2 and ISO/IEC 27001, Railway SOC 2 Type II, Neon SOC 2 Type 2 with ISO 27001 and ISO 27701, Upstash SOC 2 Type II, SendGrid SOC 2 Type 2, and Stripe PCI DSS Service Provider Level 1 with SOC 2 Type II. Those belong to the providers. Social Fetch's page also states that AWS's SOC 2 and ISO 27001 scope for the specific service it uses hasn't been confirmed.

On retention:

- Standard API logs are kept about 30 days, including request metadata and limited response previews, then deleted.
- Paying accounts can opt into zero retention. Live processing still happens, but request parameters, target URLs and response previews are no longer durably stored, leaving minimal operational, billing, security and reliability metadata.
- Hosted screenshots and similar media expire after roughly 7 days. Social-media originals you explicitly opt into hosting are kept about 90 days and deleted automatically; if you need them longer, download the bytes yourself.
- Close a workspace and it's deleted after a 30-day restoration window. Billing and tax records are kept as long as UK law requires, generally six years.

On ownership: for personal data in your API requests and results, Social Freak Ltd acts as your processor and you remain the controller. The Terms give you a limited right to use the service for your own business or to power apps for your users, and state that returned data may be subject to third-party rights. You don't get ownership of the underlying platform content.

Two related commitments are worth knowing. It doesn't ask for your social media passwords and only collects public data. And it doesn't sell the data in your requests or use it to train machine-learning models.

## The money side: refunds, renewals, and the bill that can grow

The refund policy is narrow. It applies only to your first subscription payment, you must ask within 30 days, and you get a full refund only if you've used no more than 10% of the included credits. Above that, you get the unused share back and the subscription ends. Renewals, credit packs and auto-refill charges are non-refundable once credits are delivered. The Terms were updated 14 October 2026.

That has a practical consequence. If there's a chance you'll want out of a $225 Scale subscription, don't burn 40,000 credits in week one and then ask for your money back. The free credits exist so you can make the call before you pay.

👉 [Use the 100 free credits before you commit to a plan](https://socialfetch.dev/r/cash20)

The other billing risk is structural. Credits are metered per request with no flat-rate ceiling, so a runaway crawl loop, a retry storm, or an agent that keeps hitting an expensive route turns into a bill. Third-party reviews name this as the product's biggest gotcha. The per-key monthly credit limit is the mitigation and it costs nothing to set. Set it before you ship anything that runs unattended.

## How third parties read it

The most substantive public assessment is Canopii's scan of the official MCP server, which scored 95/100 (grade A) on the latest version and passed 15 of the 22 controls that apply to it, covering 83% of the evaluable control set. The scanner is open source, so the score can be reproduced independently.

Passes include no command-injection sinks, no dynamic code execution, no path traversal, no SSRF sinks, no unsafe deserialization, no committed secrets, credentials sourced from environment variables, 92 runtime dependencies with no known CVEs, a lockfile, active maintenance, an MIT licence and a published SECURITY.md. All remote endpoints use HTTPS.

Two warnings. Adoption is thin, with one star and one fork at the time of the scan. And no IAM or authentication scoping was detected, with the report recommending OAuth 2.1 plus a `.well-known/oauth-protected-resource` document. It also notes the server runs natively, with no container or sandbox isolation.

Four items were not checked at all, including indirect prompt injection defences and strict JSON Schema enforcement, and no dynamic scan was performed. A 95 with those gaps isn't a clean bill of health for agent deployments. It means nothing in the published source tripped the scanner's checks.

Independent user feedback is sparse. Commentary mostly comes from launch directories and a single positive IndieHackers post, and there are no third-party support-quality reviews. If you weight community evidence heavily, note that here there's very little of it in either direction.

## When Social Fetch is the wrong choice

- **You need a SOC 2 report to clear procurement.** It doesn't exist and an audit hasn't started.
- **Your data has to stay in the EU.** Processing is mainly US, with no EU-only or customer-chosen region.
- **You need workspace-wide 2FA.** It can't be enforced centrally yet.
- **You need a contract with an uptime SLA.** There isn't one.
- **You're doing high-volume, price-sensitive scraping.** Credits scale linearly with volume and there's no flat ceiling; cheaper alternatives exist for pure volume, and I haven't verified their current prices.
- **You want a point-and-click dashboard.** This is an API with a dashboard attached, not a marketing tool.
- **You plan to build a product on scraped content without carrying platform terms risk.** The Terms place part of that risk on you and explicitly don't warrant compliance.

## The risk that isn't on the security page

Social Fetch pulls public content from platforms, so whatever your agent ingests is third-party text that nobody controls. That's an injection surface regardless of how well the API itself is built: a post, a bio or a comment can carry instructions aimed at the model reading it. The official MCP scan didn't evaluate prompt-injection defences, so there's no verdict either way.

If this data feeds an agent, treat every fetched string as untrusted input. Delimit it, don't let it carry instructions, and keep consequential actions behind a human approval step. That boundary is yours to hold.

## Before your first request

Three settings, all free:

1. Turn on 2FA for your own account. It can't be switched on for the whole workspace, so everyone you add has to do it themselves.
2. Set a monthly credit limit on each API key. The check runs before the request, which is what you want.
3. Once you've paid for anything, switch on zero retention so request parameters, target URLs and response previews aren't stored. Free accounts can't.

One habit worth forming: log the `requestId` from every failed call. It comes back in `error.requestId` and in the `X-Request-Id` response header, and support uses it to line up server-side logs. Without it, a bug report to a three-person team becomes a slow conversation.

## Which plan to pick

Test on the free credits, then choose by volume rather than by which tier sounds more serious.

- **Trying it out** → the 100 free credits, no card required.
- **Steady small volume** → Starter at $29/month for 18,000 credits. Stay monthly for the first couple of months.
- **Committed for a year with measured usage** → yearly billing saves roughly 10% on any tier, and only Scale's $270 saving really moves a budget.
- **Volume you can't predict** → pay-as-you-go packs from $14, since the credits don't expire. Pack renewals aren't refundable, so buy small.
- **Enterprise volume or SSO** → Pro from $999/month, and get the credit allocation in writing because it isn't published.

Two things to confirm before you pay: that your specific endpoints are among the 1,112 across 87 platforms, and that your monthly credit burn stays inside the tier once retries and expensive routes are counted. Both are easier to check in a week on free credits than in a refund request on day 29.

👉 [Check current plans and start on the free credits](https://socialfetch.dev/r/cash20)
