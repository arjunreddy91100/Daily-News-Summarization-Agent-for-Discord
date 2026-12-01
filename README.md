# Daily News Summarization Agent for Discord

An n8n workflow that delivers an AI-summarized news digest to a Discord channel every morning. It fetches the day's top headlines, summarizes them with an LLM and posts the result to your community, with no manual steps.

![The workflow in the n8n editor](Workflow-4.png)

## How it works

```
Schedule Trigger  →  Fetch headlines (NewsAPI)  →  Summarize (OpenAI GPT-4.1 mini)  →  Post to Discord (webhook)
```

| Step | n8n node | What it does |
| --- | --- | --- |
| 1 | Schedule Trigger | Fires once a day at 9:59 AM |
| 2 | HTTP Request | `GET https://newsapi.org/v2/top-headlines?language=en` with your API key |
| 3 | Summarize Headlines + OpenAI Chat Model | Joins the headline titles and asks the model for a short morning digest |
| 4 | HTTP Request1 | `POST`s the digest to a Discord channel webhook |

The model is `gpt-4.1-mini`, but any chat model n8n supports works.

## Why I built it this way

- **A public API over RSS feeds.** RSS sources were often restricted or broke without notice. NewsAPI needs only an API key and is well documented.
- **Summaries, not raw headlines.** A list of headlines feels fragmented; a short summary gives context.
- **Discord for delivery.** Webhooks are simple and reliable, and it's where the community already is.
- **No database.** Nothing needs history yet, so there's nothing to store.

## Problems I hit

1. **401 errors from RSS sources.** Many feeds are restricted or poorly maintained. Fixed by switching to NewsAPI.
2. **Data mapping errors.** A `.flatMap` failed because the response shape didn't match. Mapping the headlines with `.map` and checking the array exists fixed it.
3. **Unreliable LLM output.** Readable summaries took prompt tuning and checking which output key the summary came back under (`text`).
4. **Discord formatting.** The webhook body has to reference the AI output key correctly: `{ "content": $json.text }`.

## Run your own

1. **Get a NewsAPI key** at [newsapi.org](https://newsapi.org/register).
2. **Create a Discord webhook:** channel settings → Integrations → Webhooks → New Webhook → Copy Webhook URL.
3. **Import the workflow:** in n8n, *Workflows → Import from File* and pick [`daily-news-workflow.json`](daily-news-workflow.json).
4. **Fill in the placeholders:**
   - *HTTP Request* node: replace `YOUR_NEWSAPI_KEY` in the `X-Api-Key` header.
   - *HTTP Request1* node: replace the URL with your webhook URL.
   - *OpenAI Chat Model* node: pick or create your OpenAI credential.
5. **Test it:** click *Execute workflow* once and check the Discord channel.
6. **Go live:** switch the workflow to *Active*.

## Keeping keys out of the export

The exported file contains placeholders only. n8n saves header values and URLs inside the workflow, so they end up in any export. Before exporting or committing your own copy, either:

- store the NewsAPI key as an n8n **Header Auth** credential and the webhook URL as a credential or variable, so they never appear in the workflow JSON, or
- replace them with placeholders, as in this file.

## Ideas for next

- Group headlines by topic before summarizing
- Add a second source and remove duplicate stories
- Post a weekly roundup alongside the daily digest
