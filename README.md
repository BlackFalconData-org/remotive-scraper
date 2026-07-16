# Remotive Scraper - Remote Jobs, Salary & Skills

Extract structured data from [remotive.com](https://remotive.com) — remotive.com — the curated remote-job board. Pull structured salary data, incremental change tracking, and date-range filtering in a single run that needs no account or setup and returns clean structured JSON ready for any workflow.

**[Remotive Scraper - Remote Jobs, Salary & Skills on Apify →](https://apify.com/blackfalcondata/remotive-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🌍 country, 🔗 skills match, 📝 description format, and more.

**Detail enrichment** — Fetch full descriptions, salary data for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from remotive.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from remotive.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on remotive.com to inform pricing decisions, hiring plans, or candidate negotiations.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "software engineer",
  "maxResults": 25,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job search keywords. Leave empty to browse the full catalog (optionally narrowed by the filters below). Paste a JSON array like ["react","golang"] to run several searches in one job. |
| `country` | enum | `"US"` | Which market to search. |
| `location` | string | — | Remote region or country to narrow results (e.g. "USA Only", "Europe"). |
| `categories` | array | `[]` | Only return jobs in these categories (e.g. "Software Development", "Design", "Marketing"). Leave empty for all categories. |
| `jobTypes` | array | `[]` | Only return these employment types (e.g. "full_time", "contract", "part_time", "freelance", "internship"). Leave empty for all types. |
| `seniority` | array | `[]` | Only return these seniority levels (e.g. "Senior", "Mid-level", "Entry-level"). Leave empty for all levels. |
| `skills` | array | `[]` | Only return jobs tagged with these skills (e.g. "React", "Python", "AWS"). |
| `skillsOperator` | enum | `"or"` | How to combine multiple skills. "or" = jobs matching any skill (broader). "and" = jobs matching all skills (narrower). |
| `companyName` | string | — | Only return jobs from this exact company name. |
| `salaryMin` | integer | — | Only return jobs whose stated salary reaches at least this amount. Jobs without a stated salary are always kept. |
| `publishedAfter` | string | — | Only return jobs posted on or after this date (ISO format, e.g. 2026-07-01). Jobs without a post date are always kept. |
| `publishedBefore` | string | — | Only return jobs posted on or before this date (ISO format, e.g. 2026-07-15). Jobs without a post date are always kept. |
| `maxResults` | integer | `25` | Maximum total results (0 = unlimited). |
| `includeDetails` | boolean | `true` | Fetch full job details. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Which description representations to emit. `all` keeps description + descriptionText + descriptionHtml + descriptionMarkdown (default, back-compat). `text` / `html` / `markdown` keep only one variant — typically halves output size. |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string / empty-array fields (and fully-null nested objects like socialProfiles) from each output record. Off by default to preserve dataset schema compatibility; turn on to slim output for LLM / agent consumption. |
| `incrementalMode` | boolean | `false` | Compare against previous run state and label each result as new, updated, unchanged, or expired. stateKey is optional — when left empty it is derived automatically from your search inputs so different searches never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `emitUnchanged` | boolean | `false` | Also emit jobs that have not changed since the last run (incrementalMode only). |
| `emitExpired` | boolean | `false` | Also emit jobs that have disappeared since the last run (incrementalMode only). |
| `skipReposts` | boolean | `false` | When incremental, skip jobs whose content matches an expired job from a prior run (cross-run repost detection). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of jobs included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED jobs. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 44-field schema. Missing values are `null` — never omitted.

- `jobId`
- `jobKey`
- `title`
- `company`
- `companyLogo`
- `companyUrl`
- `location`
- `category`
- `seniority`
- `occupation`
- `skills`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `salaryText`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryType`
- `employmentType`
- `postedAt`
- `validThrough`
- `url`
- `applyUrl`
- `portalUrl`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`
- `changeType`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `expiredAt`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "6fcd683a3cf206e372e1a6942de21c79512624393403dba93b8b5519cfb51e09",
  "jobKey": "460445",
  "title": "Senior Independent Software Developer",
  "company": "A.Team",
  "companyLogo": "https://remotive.com/job/1919265/logo",
  "companyUrl": "http://a.team/ai-jobs?utm_source=remotive&utm_medium=post&utm_campaign=welikeremotiveAI",
  "location": "Americas, Europe, Israel",
  "category": "Software Development",
  "seniority": "senior",
  "occupation": "senior software developer",
  "skills": [],
  "description": "Jul 16, 2026 - A.Team is hiring a remote Senior Independent Software Developer. 💸 Salary: $90 - $150 /hour. 📍Location: Americas, Europe, Israel.You must be located in the America…"
}
```

*Truncated — full records contain 44 fields. See Output fields for the complete schema.*

**[Try Remotive Scraper - Remote Jobs, Salary & Skills now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/remotive-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.001 |
| Result | $0.002 |

See the [actor on Apify](https://apify.com/blackfalcondata/remotive-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape remotive.com?**
Use this actor on Apify to extract structured data from remotive.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get remotive.com data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape remotive.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check remotive.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Djinni Scraper](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi) — Ukraine & CEE tech jobs with salary and English level
- [Work.ua Scraper](https://apify.com/blackfalcondata/work-ua-scraper?fpr=1h3gvi) — Ukraine's work.ua job listings
- [NoFluffJobs Scraper](https://apify.com/blackfalcondata/nofluffjobs-scraper?fpr=1h3gvi) — Poland & CEE IT jobs with transparent salary ranges
- [OLX Jobs Scraper](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi) — OLX job listings across 7 CEE countries
- [Prace.cz Scraper](https://apify.com/blackfalcondata/prace-scraper?fpr=1h3gvi) — Czech Republic's prace.cz job board
- [Profession.hu Scraper](https://apify.com/blackfalcondata/profession-scraper?fpr=1h3gvi) — Hungary's profession.hu job board

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Remotive Scraper - Remote Jobs, Salary & Skills](https://apify.com/blackfalcondata/remotive-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
