# AI model prices and AI funding deals, 2026

Two open datasets maintained by [Tech AI Latest](https://techailatest.news), an independent AI news site. Every row links to the story that verified it against the developer's or company's own announcement.

| File | Rows | What it holds |
|---|---|---|
| [`ai-model-releases-2026.csv`](ai-model-releases-2026.csv) | 47 | Frontier and notable open-weight model releases in 2026: date, developer, context window, API list price in USD per 1M input and output tokens, open weights or not |
| [`ai-funding-deals-2026.csv`](ai-funding-deals-2026.csv) | 41 | AI venture rounds, acquisitions and public offerings in 2026: date, company, round, amount, lead investors, valuation |

Last updated: model releases 23 November 2026, funding deals 25 November 2026.

## How the data is collected

- A model row is added when a developer publishes release notes, a model card or an announcement on its own site. Prices are the developer's list prices on the day of release for the standard tier; introductory prices carry their end date. Context is the figure on the model card.
- A funding row comes from the company's own announcement or SEC filing. Where a figure was reported by the press and not by the company, the cell names the outlets.
- Anything the source does not state is written as `not stated`. Nothing is estimated.

## Live versions

The tables are updated on the site as new releases and deals are announced:

- [AI Model Release Tracker 2026](https://techailatest.news/trackers/model-releases)
- [AI Funding Tracker 2026](https://techailatest.news/trackers/ai-funding-2026)
- [AI model API pricing guide](https://techailatest.news/guides/ai-model-api-pricing): every current price side by side
- [Open-weight AI models guide](https://techailatest.news/guides/open-weight-ai-models)

## Columns

`ai-model-releases-2026.csv`: Date, Model, Model page, Developer, Context, Input $/1M, Output $/1M, Open weights, Source story

`ai-funding-deals-2026.csv`: Date, Company, Company page, Round, Amount, Lead investors, Lead investors page, Valuation, Source story

The `page` columns link to the reference page for the model or company on techailatest.news; `Source story` links to the verified news story.

## Licence and citation

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it freely, including commercially, with a credit and a link:

> Source: Tech AI Latest, https://techailatest.news

Found an error? Open an issue with the source link and it will be corrected here and on the site.
