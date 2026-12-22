# yahayuta

DX engineer who turns conversations with business teams into systems people actually use.
I build data platforms and generative-AI workflows, from requirements through operations.

## What I do

- **Data platforms**: build and run analytics foundations on BigQuery, dbt, TROCCO and Terraform, with dashboards in Looker Studio.
- **Generative AI at work**: design business AI with Claude (MCP), Dify and n8n. I choose models, analyze wrong answers, and shape outputs so teams keep using them.
- **E-commerce integrations**: develop and maintain integrations between multi-channel e-commerce platforms and order management systems.
- **Teams and enablement**: led maintenance teams and offshore development (in English), and help non-engineers build their own tools.

## Tech

- **Languages**: Python, Java, PHP, JavaScript / TypeScript, SQL
- **Data & Cloud**: BigQuery, dbt, Terraform, Google Cloud, AWS
- **AI**: Claude (MCP), Dify, n8n, OpenAI, Gemini

## Side projects

| Project | What it is |
|---|---|
| [ec-analytics-platform](https://github.com/yahayuta/ec-analytics-platform) | Reference analytics platform for multi-channel e-commerce: dbt + BigQuery + Terraform, with every model tested in CI |
| [business-ai-evals](https://github.com/yahayuta/business-ai-evals) | Evaluation harness for business LLM features: labeled cases, error taxonomy, prompt comparison and a CI quality gate |
| [ec-orders-mcp](https://github.com/yahayuta/ec-orders-mcp) | Read-only MCP server that lets Claude analyse order data safely: guarded SQL, PII masking and an audit log |
| [dify-business-ai](https://github.com/yahayuta/dify-business-ai) | Dify apps for order-sheet extraction and inquiry triage, where code checks the LLM output; accuracy measured on Dify Cloud |
| [ec-order-hub](https://github.com/yahayuta/ec-order-hub) | Spring Boot service that imports orders from several marketplaces into PostgreSQL: incremental, idempotent, retried, with a review queue; Docker and Terraform for AWS |
| [ec-dashboard](https://github.com/yahayuta/ec-dashboard) | Next.js and TypeScript dashboard on top of the ec-analytics-platform marts: KPIs vs the previous period, channel trends and RFM segments, with data read only on the server from BigQuery or a bundled sample |
| [gas-business-automation](https://github.com/yahayuta/gas-business-automation) | Order-intake automation in Google Apps Script that a business team can run and hand over: settings on a sheet, a run log, review instead of guessing, TypeScript with tests in CI |
| [ec-admin-php](https://github.com/yahayuta/ec-admin-php) | Order and inventory admin in Laravel + MySQL: status rules in one place, all-or-nothing stock allocation with row locks, and a ledger row for every stock change |
| [legacy-to-cloud](https://github.com/yahayuta/legacy-to-cloud) | Moving an Oracle-based Java web app to Spring Boot + PostgreSQL on AWS: SQL conversion with a review list, table-by-table data reconciliation, and the same scenario run on both systems in CI before switching |
| [ai_bot_app](https://github.com/yahayuta/ai_bot_app) | AI chatbot for LINE and Facebook Messenger with text and image generation and voice transcription |
| [ai_mate](https://github.com/yahayuta/ai_mate) | Low-latency voice-to-voice conversational AI with a Streamlit admin dashboard |
| [ai_bot_app_insta](https://github.com/yahayuta/ai_bot_app_insta) | Bot that creates images with generative AI and posts them to Instagram and Threads with Gemini-written captions |
| [draponquest](https://github.com/yahayuta/draponquest) / [pinball_mobile](https://github.com/yahayuta/pinball_mobile) | Game ports and remakes in JavaFX and Flutter |

## Writing

Tech articles on [Qiita](https://qiita.com/yahayuta) (in Japanese). Recent ones explain the design behind the side projects above:

- [Building an e-commerce analytics platform whose numbers add up with dbt, BigQuery and Terraform](https://qiita.com/yahayuta/items/ccc203f4e55949357f2e)
- [Evaluating business AI with labeled data: scoring, counting errors by cause, and gating in CI](https://qiita.com/yahayuta/items/a52605841be32c520098)
- [Letting Claude analyze order data safely: a read-only MCP server with defense in depth](https://qiita.com/yahayuta/items/7eb17dac8756c9e73e4d)
- [Showing dbt marts as they are: an e-commerce dashboard with Next.js server components](https://qiita.com/yahayuta/items/f72432577ed305dea3b2)
- [Apps Script that keeps running after its author leaves: an order-intake tool handed over with a settings sheet, a run log, review and tests](https://qiita.com/yahayuta/items/1dedbe4dbee36e000c96)
- [From hearing a team's pain point to a working tool in an hour: how I split the work with AI to build tools people actually use](https://qiita.com/yahayuta/items/b6a0aa396c8584b6b3c8)
- [Not building an admin screen where stock never adds up: safe allocation, cancellation and concurrent updates in Laravel](https://qiita.com/yahayuta/items/b59278ecc3737a2ca233)
- [Finding the numbers that won't match before the switch: three tools for moving an Oracle-era Java web app to Spring Boot + PostgreSQL](https://qiita.com/yahayuta/items/cc5a23c71b5902b8433d)

Earlier articles cover OpenAI / ChatGPT, Vertex AI and AI bots.
