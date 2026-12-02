<div align="center">
  <img src="./zap-logo.svg" alt="Zap logo" width="240">
</div>

# Zap Private Limited

Zap builds focused products that make everyday financial and healthcare decisions simpler for Indians and helps companies reach the right customers safely.

## Who We Are

Most Indians have never had anyone to ask about money. Decisions about a credit card, savings, a loan or a doctor's visit are usually made alone, and the small ones quietly add up over time. We build products that solve these problems well, with clear costs, honest recommendations and respect for every user's data.

Our team brings together engineers, data scientists, product builders and financial services specialists who have built lending, payments and consumer products at scale.

## Our Vision

To be the trusted partner in every Indian's financial journey, giving everyone fair, suitable access to credit and care.

## What We Do

Zap works on two sides: brands for consumers, and intelligence for the companies that serve them.

**Right Money** is our consumer credit and savings family, bringing together products that help people borrow, spend and save with confidence. It includes:

- **Right Card** helps people find and apply for the credit card that fits how they spend, with fees and rewards explained upfront.
- **Right FD** lets people compare fixed deposits from RBI-regulated small finance banks and AAA-rated NBFCs, and book one online in minutes, completely paperless.
- **Right Loan** connects people with personal loan offers from partner lenders, with the full cost shown upfront.

**Zap Gold** offers loans against gold, a simple way to access secured credit.

**Prime Care** is a prepaid, cashless outpatient (OPD) membership that gives families easy access to everyday healthcare. It is a membership, not an insurance policy.

**zapIQ** is marketing intelligence for enterprises and SMEs to find the right customers, build audiences in minutes and reach them on the tools they already use.

## How We Build

- **Customer interest first:** we recommend by suitability, with clear reasons and costs.
- **Clarity:** benefits, limits, fees and next steps are easy to understand.
- **User control:** consent is sought for each product and can be withdrawn at any time.
- **Accountability:** clear support and a human handoff when something breaks.

## Engineering

### Teams

Teams organize ownership across product engineering, data, security, and operations. Product teams are nested under their group where applicable.

```text
BI
Cerebro (under Jarvis)
  Data Engineering
  Data Science
DevOps SRE
Finbud Devs (deprecated)
Friday
  Friday Backend Writers
  Friday Web Writers
    Hey Rahul
    Prime Care
    Right Card
    Right FD
    Right Loan
    Zap Loan
Jarvis
  Jarvis Writers
Shield
Zap
```

See the [FinanceBuddha GitHub teams](https://github.com/orgs/financebuddha/teams) for membership and access details. Repository permissions are granted to teams and may be inherited from parent teams.

### Engineering standards

The [engineering-standards repository](https://github.com/financebuddha/engineering-standards) maintains the shared `@financebuddha/standards` package. It provides reusable ESLint, TypeScript, Prettier, commitlint, secrets scanning, and developer skill configuration. See its [README](https://github.com/financebuddha/engineering-standards#readme) for installation and setup.

### Major repositories

| Area | Repositories | Purpose |
|---|---|---|
| Shared standards | [engineering-standards](https://github.com/financebuddha/engineering-standards) | Shared development rules and configuration package. |
| Jarvis | [jarvis](https://github.com/financebuddha/jarvis), [jarvis-api](https://github.com/financebuddha/jarvis-api), [zapiq-website](https://github.com/financebuddha/zapiq-website), [zap_lens](https://github.com/financebuddha/zap_lens), [zap-lens-api](https://github.com/financebuddha/zap-lens-api), [audience_sizing](https://github.com/financebuddha/audience_sizing) | Customer insights, audience building, and related web and API services. |
| Friday | [friday-flutter](https://github.com/financebuddha/friday-flutter), [friday-mcp](https://github.com/financebuddha/friday-mcp) | Friday mobile application and a credit-card eligibility API with an MCP interface. |
| Product applications | [prime.care](https://github.com/financebuddha/prime.care), [right-card](https://github.com/financebuddha/right-card), [card.right](https://github.com/financebuddha/card.right), [heyrahul](https://github.com/financebuddha/heyrahul), [companion](https://github.com/financebuddha/companion) | Customer-facing product applications across Prime Care, credit cards, and Companion / Hey Rahul. |
| Data and analytics | [cerebro](https://github.com/financebuddha/cerebro), [cerebro-ingestion-framework](https://github.com/financebuddha/cerebro-ingestion-framework), [cerebro-airflow](https://github.com/financebuddha/cerebro-airflow), [cerebro-spb-python](https://github.com/financebuddha/cerebro-spb-python), [cerebro-mis-ingestion-pipeline](https://github.com/financebuddha/cerebro-mis-ingestion-pipeline), [snowflake-data](https://github.com/financebuddha/snowflake-data) | MIS and lending data ingestion, workflow orchestration, and Snowflake data workloads. |
| Security | [shield](https://github.com/financebuddha/shield), [shield-api](https://github.com/financebuddha/shield-api) | Shield security product and API. |
| Infrastructure | [zap-infra](https://github.com/financebuddha/zap-infra), [finbud-infrastructure](https://github.com/financebuddha/finbud-infrastructure) | Infrastructure as code and shared cloud operations. |
| Shared services | [schedules](https://github.com/financebuddha/schedules), [megatron](https://github.com/financebuddha/megatron) | Scheduled automation prompts and database migration files. |

This is a curated map of major repositories, not a complete inventory of the organization.
