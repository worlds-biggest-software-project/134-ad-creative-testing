# Ad Creative Testing Platform

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An open-source, AI-native platform for multivariate ad creative testing with element-level performance analytics.

The Ad Creative Testing Platform helps performance marketing teams, creative agencies, and brand advertisers run statistically rigorous multivariate tests across image and video ads, attribute performance to specific creative elements, and close the loop between creative generation and validated performance data. It addresses a market entirely composed of commercial proprietary SaaS by offering a transparent, open foundation for the developer and agency community.

---

## Why an Ad Creative Testing Platform?

- **Element-level attribution is locked behind enterprise pricing.** Tools like VidMob analyse 1M+ assets across 300+ brands using 40+ proprietary AI models, but their custom enterprise pricing puts deep creative attribution out of reach for mid-market DTC and agency teams.
- **Generation and testing are still two separate purchases.** Creative generation tools (AdCreative.ai from $29/month, Pencil AI) and rigorous testing tools (Marpipe Growth at $199/month, Expert at $999/month+) are sold as distinct products, forcing teams to stitch workflows together.
- **Multi-platform creative intelligence is fragmented.** Most incumbents specialise in Meta or Google. Smartly.io covers more platforms but its pricing scales with ad spend and penalises growth-heavy advertisers.
- **Pre-launch prediction models are opaque.** AdCreative.ai's Creative Scoring and Pencil AI's predictive scoring are undisclosed black boxes, making independent validation impossible. There is no transparent, calibrated open alternative.
- **No open-source creative testing infrastructure exists.** The entire market is commercial SaaS. Developers and agencies building custom tooling have no open foundation to build on.

---

## Key Features

### Multivariate Testing & Statistical Rigour

- Structured A/B and multivariate creative tests with statistical significance tracking
- Element-level performance breakdown attributing results to specific creative variables (image, headline, CTA, colour)
- Automated test design recommendations: which variables to test given available data
- Creative fatigue alerting before ROAS collapses

### Cross-Platform Performance Analytics

- Connectors for Meta Ads and Google Ads at MVP, with TikTok and LinkedIn in v1.1
- Unified cross-platform dashboard showing creative performance across connected accounts
- Auto-tagging of creative assets by format, type, and platform
- Frame-by-frame video engagement analysis and hook-level breakdowns

### AI-Augmented Workflows

- Conversational AI query interface over live creative performance data
- Creative brief generation from winning patterns, with export to Google Docs and Notion
- Competitor ad monitoring and categorisation via ad library integration
- Optional pre-launch AI performance scoring with disclosed methodology

### Enterprise & Agency Capabilities (Backlog)

- API for programmatic creative submission and results retrieval
- White-label reporting for agency-client workflows
- Brand safety scoring and governance controls
- CTV and streaming ad creative testing support
- Lightweight consumer panel / emotional response layer

---

## AI-Native Advantage

AI-native capabilities address gaps the incumbents leave open: computer vision auto-tags creative elements (using established libraries such as CLIP, DINO, and cloud vision APIs) so element-level attribution is no longer enterprise-only; conversational interfaces let buyers query live performance data instead of building dashboards; and a transparent, calibrated pre-launch scoring model — with published methodology — replaces the black-box predictors offered by AdCreative.ai and Pencil AI. Automated test design (variable selection, sample sizing, stopping rules) is an opportunity area no incumbent fully covers.

---

## Tech Stack & Deployment

The platform is designed as open-source infrastructure spanning a statistical testing engine, an element-tagging pipeline, and a performance data ingestion layer. Standard open-source computer vision libraries (CLIP, DINO) and cloud vision APIs (AWS Rekognition, Azure Vision) can serve as the element-tagging foundation without IP concerns. Relevant industry standards include IAB Tech Lab OpenRTB (v3.0+), AdCOM, the Open Measurement SDK (OM SDK), the Ad Creative ID Framework (ACIF), the IAB CTV Ad Format Guidelines (2025), the Global Privacy Platform (GPP), and the PAIR Protocol — all relevant for platforms ingesting performance data, integrating with DSPs, or matching audiences while respecting GDPR / CCPA / CPRA. A self-hosted core with an optional hosted tier is the expected deployment model.

---

## Market Context

Global digital ad spend is forecast to reach $740 billion in 2026 (73% of total global media spend), and the A/B testing software market — the closest reported segment — was valued at ~$9.41 billion in 2025 and is projected to reach $34.83 billion by 2034 (CAGR 15.65%). 67% of the top 500 advertisers now use AI-generated creative in at least one campaign format. Incumbent pricing ranges from $29–$99/month at the self-serve tier (AdCreative.ai, Madgicx, Superads), $199–$499/month mid-market (Marpipe Growth, Motion), and custom enterprise quotes from $999+/month (Smartly.io, VidMob, Zappi). Primary buyers are performance marketing teams at DTC and app advertisers, creative agencies managing multi-client portfolios, brand advertisers needing consumer panel validation, and growth/UA teams at mobile game and app studios.

---

## Project Status

> This project is in the **research and specification phase**.  
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
