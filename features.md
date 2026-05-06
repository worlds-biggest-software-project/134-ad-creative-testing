# Ad Creative Testing Platform — Feature & Functionality Survey

> Candidate #134 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Marpipe | Multivariate creative testing | Commercial SaaS | https://www.marpipe.com |
| Motion | Creative analytics | Commercial SaaS | https://motionapp.com |
| VidMob | Creative intelligence (enterprise) | Commercial SaaS | https://vidmob.com |
| Smartly.io | DCO / creative automation (enterprise) | Commercial SaaS | https://www.smartly.io |
| Superads | AI creative analytics | Commercial SaaS | https://www.superads.ai |
| AdCreative.ai | AI creative generation | Commercial SaaS | https://www.adcreative.ai |
| Pencil AI | AI creative generation + prediction | Commercial SaaS | https://trypencil.com |
| Zappi | Consumer panel ad testing | Commercial SaaS | https://www.zappi.io |
| System1 / Test Your Ad | Emotional / consumer panel testing | Commercial SaaS | https://system1group.com |
| Foreplay | Ad inspiration + creative workflow | Commercial SaaS | https://foreplay.co |
| MagicBrief | Ad research + brief collaboration | Commercial SaaS | https://magicbrief.com |

---

## Feature Analysis by Solution

### Marpipe

**Core features**
- Automated multivariate ad variation generation (all combinations of images, headlines, copy, colours, CTAs)
- Live Confidence Meter: built-in statistical significance calculator per variant group
- Element-level performance reporting (CPA, CTR, conversions broken down per creative element, not just per ad)
- Batch variation rendering without manual copy-paste per variant
- Freemium entry point (Starter free, Growth $199/month, Expert $999/month+)

**Differentiating features**
- Only platform marketed as automating the full multivariate matrix generation and statistical significance tracking in a single workflow
- Focuses exclusively on testing (does not generate creatives from scratch — you bring assets)
- Modular component system: images, text layers, backgrounds treated as independent variables

**UX patterns**
- Upload-assets → generate-matrix → launch-test → read-confidence-meter flow
- Visual performance reports show element winners with clear comparison tables
- Designed for performance marketers, not creative designers

**Integration points**
- Direct integration with Meta Ads (primary)
- Limited cross-platform support (weak on TikTok, Google, CTV)

**Known gaps**
- Does not support video creative multivariate testing as a first-class feature
- No consumer panel / qualitative feedback layer
- Limited cross-platform support beyond Meta
- No AI-generated creative; only tests what you upload
- No competitive intelligence or ad library

**Licence / IP notes**
- Commercial proprietary SaaS; no open-source components disclosed

---

### Motion

**Core features**
- Unified creative + performance dashboard across Meta, Google, TikTok, LinkedIn
- AI Tagging: automatically categorises ads by hook type, messaging angle, visual format, offer, audience, seasonality
- Frame-by-frame video analysis with scene-level drop-off and engagement signals
- Hook Score, Watch Score, Click Score, Conversion Score per creative
- Creative fatigue detection with alerting

**Differentiating features**
- Strongest explainability layer in the market: surfaces *why* creatives win via element-level annotation
- Best-in-class video ad analysis for DTC and performance marketing teams
- Creative brief generation from winning patterns (brief existing human creators based on what is working)

**UX patterns**
- Dashboard-centric; designed for media buyers and creative strategists to use together
- Visual asset + performance data shown side by side; no separate reporting exports needed
- Annotation/comment system for creative review

**Integration points**
- Meta Ads, Google Ads, TikTok Ads, LinkedIn Ads (native)
- Shopify integration for e-commerce attribution
- Slack notifications for creative alerts
- No disclosed public API

**Known gaps**
- No multivariate test automation (tells you what won, but does not run structured experiments)
- No consumer/panel research layer
- No creative generation capability
- Limited competitive intelligence (no ad library for competitor monitoring)

**Licence / IP notes**
- Commercial proprietary SaaS

---

### VidMob

**Core features**
- 40+ proprietary AI models analysing creative elements (objects, colour, pacing, voiceover, text, emotion)
- Automated element tagging using computer vision (Amazon Rekognition + internal models), NLP, and speech recognition
- Creative Score per asset with specific, actionable improvement recommendations
- Analyses 1M+ creative assets annually across 300+ enterprise brands
- The Aperture framework: standardised methodology to decode creative impact

**Differentiating features**
- Deepest AI-driven element analysis in the market; covers spoken words per second, text density, human emotion, brand logo presence
- Enterprise-grade with direct publisher/platform integrations (Google DV360, Facebook, Verizon Media, others)
- API access: programmatic access to creative intelligence data for custom analytics stacks

**UX patterns**
- Positioned as a creative intelligence layer that sits alongside existing workflows
- Requires enterprise onboarding; not self-serve
- Outputs creative recommendations to human creative teams and media agencies

**Integration points**
- Google Display & Video 360, Meta, Verizon Media
- RESTful API for creative data extraction
- AWS (Rekognition) as underlying computer vision infrastructure

**Known gaps**
- Very high cost; inaccessible to mid-market and SMB
- Not a testing platform per se — does not run A/B or multivariate experiments
- No consumer panel component
- Requires significant data volume to generate reliable attribution

**Licence / IP notes**
- Commercial proprietary SaaS; enterprise only

---

### Smartly.io

**Core features**
- Dynamic Creative Optimisation (DCO): AI assembles creative elements from data feeds and auto-tests combinations
- Supports Meta, TikTok, YouTube, Pinterest, Google Performance Max, and retail media networks
- Creative studio with five app suite: design, management, DCO, automation, analytics
- Deep integrations with Adobe, Figma, After Effects for creative import
- Brand governance controls: locked templates, approved fonts, territory-specific rules

**Differentiating features**
- Cross-channel DCO at enterprise scale — arguably the most complete multi-platform creative automation suite
- Product feed + audience segment personalisation: auto-generates localised and audience-specific variants
- Brand governance layer for enterprise compliance (agencies and large global advertisers)

**UX patterns**
- Enterprise workflow: creative teams design templates, media buyers set rules, platform automatically renders and tests combinations
- Not self-serve; requires onboarding and account management

**Integration points**
- Meta, TikTok, YouTube, Pinterest, Google, retail media (Tesco, Boots, Nectar)
- Adobe, Figma, After Effects (creative import)
- DSP and DMP integrations for audience data ingestion

**Known gaps**
- Pricing scales with ad spend — punishing for performance-heavy growth advertisers
- Not a creative testing specialist; testing is a feature within a broader campaign management platform
- No consumer research / emotional response layer
- Weak on CTV creative testing

**Licence / IP notes**
- Commercial proprietary SaaS; enterprise pricing

---

### Superads

**Core features**
- AI-powered creative analytics across Meta, Google, TikTok, LinkedIn in a single unified report
- Superads Scores: mathematically rigorous benchmarking against historical account data
- Conversational AI (Ask AI) queries live ad data for trend identification, fatigue flagging, and test suggestions
- Cross-platform creative performance reporting (currently the only tool offering unified cross-channel reports)
- Anonymised industry benchmarks from $3B+ ad spend across thousands of accounts

**Differentiating features**
- Only platform offering a single report combining Meta, TikTok, LinkedIn, and Google creative analytics
- Ask AI: conversational interface over live performance data (not just static dashboards)
- Shareable, interactive dashboards for agency-client reporting

**UX patterns**
- Simple, shareable reports; designed for agencies presenting to clients
- Dashboard creation is no-code and accessible to non-technical users

**Integration points**
- Meta, TikTok, Google, LinkedIn (native connectors)
- No public API disclosed

**Known gaps**
- Competitor intelligence (Radar feature) not yet launched as of early 2026
- No creative generation capability
- No multivariate test automation
- No consumer panel layer
- Video analysis less granular than Motion

**Licence / IP notes**
- Commercial proprietary SaaS; free plan available

---

### AdCreative.ai

**Core features**
- AI generates image, video, and on-image text ad variations from brand assets and URL scanning
- Creative Scoring AI: predicts ad performance with claimed >90% accuracy using Component Analysis AI and Saliency AI (eye-tracking simulation)
- Batch generation: produces multiple ready-to-launch variants simultaneously
- Direct integration with Google Ads and Meta campaigns for one-click publishing
- API for programmatic creative generation at scale

**Differentiating features**
- Saliency AI simulates eye-tracking to predict visual attention patterns before launch
- URL-to-ad: automatically generates copy and creative from a landing page URL
- API-first approach enabling third-party workflow integration

**UX patterns**
- Self-serve; accessible entry price ($29/month)
- Onboarding wizard imports brand assets and generates initial variants quickly
- Designed for solo marketers and small teams, not agencies

**Integration points**
- Google Ads, Meta Ads (direct campaign publishing)
- API (programmatic access for generation and scoring)
- No CRM or analytics platform integrations disclosed

**Known gaps**
- Creative Scoring model is proprietary and black-box; no methodology disclosure
- No structured multivariate testing (generates variations but does not orchestrate controlled experiments)
- Video generation quality inconsistent vs. dedicated video tools
- Limited multi-platform support; primarily Meta and Google

**Licence / IP notes**
- Commercial proprietary SaaS

---

### Pencil AI

**Core features**
- Multi-model AI orchestration: combines OpenAI, Google, Adobe Firefly, Runway, and Bria for generation
- Generates static images and video ad variations across Meta, Google Display, Instagram, TikTok, YouTube
- Predictive scoring based on historical ad performance data across the Pencil network
- Brand safety controls and data ringfencing (enterprise)
- Social Ads Editor: unified in-browser editor for post-generation refinement

**Differentiating features**
- Agent-based collaborative workflow: multiple AI agents handle different parts of creative production
- Multi-model approach avoids single-vendor AI dependency; enables best-model-for-task selection
- Adobe Firefly integration for direct access to brand-safe generative imagery

**UX patterns**
- Workflow designed for creative teams working alongside AI agents
- Enterprise UX with template libraries and brand guardrails

**Integration points**
- Meta, Google Display, Instagram, TikTok, YouTube
- Adobe Firefly Services API
- Enterprise SSO and data ringfencing

**Known gaps**
- No consumer panel validation layer
- Multivariate testing logic is basic compared to Marpipe
- Less sophisticated analytics layer than Motion or VidMob
- Higher learning curve; not designed for solo marketers

**Licence / IP notes**
- Commercial proprietary SaaS; enterprise-oriented

---

### Zappi

**Core features**
- Automated consumer insights platform using real human panels (default: 400 respondents per ad)
- Zappi Amplify: second-by-second emoji emotion capture for animatics, storyboards, and finished ads
- Tests up to five creative variations simultaneously with moment-by-moment emotional breakdown
- Resonance, purchase uplift, brand recall, distinctiveness, message clarity metrics
- Campaign measurement and pre-launch optimisation for brand advertising

**Differentiating features**
- Real human consumer panels rather than AI simulation of consumer response
- Longitudinal brand tracking: can measure ad effectiveness against brand equity metrics over time
- Validates animatics and storyboards *before* production — catches problems early and cheaply
- Used by PepsiCo, Unilever, and major CPG brands for Super Bowl and high-stakes brand campaigns

**UX patterns**
- Research-platform UX: set up test, define sample, select metrics, get report
- Designed for market research teams and brand strategists, not performance marketers
- Reports are presentation-ready for executive and agency audiences

**Integration points**
- Panel providers (proprietary panel network)
- Limited ad platform integrations; primarily standalone research tool

**Known gaps**
- Expensive and slow relative to performance marketing testing cadences
- No integration with live ad platform performance data
- No multivariate variation generation
- Not designed for direct-response creative; best suited to brand advertising
- Sample sizes of 200–800 are small for statistically robust multivariate conclusions

**Licence / IP notes**
- Commercial proprietary SaaS; enterprise pricing

---

### System1 / Test Your Ad

**Core features**
- FaceTrace® technology: facial coding measures emotional response from real consumers
- Predicts long-term sales and brand growth (Star Rating: 1–5.9 scale correlated to market share growth)
- Pre-launch testing for TV, digital, social, and print creative
- In-context ad testing: ads shown within simulated media environment
- Normative database for benchmarking against category norms

**Differentiating features**
- Only major platform using facial coding as primary measurement methodology
- Star Rating system: single predictive metric correlated to long-term brand sales (proprietary norm database of 100,000+ ads)
- Focus on brand building and long-term equity, not short-term CTR

**UX patterns**
- Premium research service UX; less self-serve than Zappi
- Results delivered as strategic recommendations, not raw data dashboards
- Designed for brand managers, CMOs, and agencies running large brand campaigns

**Integration points**
- Consumer panel network (proprietary)
- No ad platform integrations

**Known gaps**
- Very expensive; suitable only for large brand budgets
- Not applicable to performance marketing or direct-response creative testing
- No multivariate or automated variation testing
- Facial coding methodology is contested in academic literature as a predictor

**Licence / IP notes**
- Commercial proprietary; some methodology is protected IP

---

### Foreplay

**Core features**
- Ad swipe file: save ads from TikTok, Meta, and other platforms in one click (Chrome extension)
- Discovery library: 10M+ ads from 200,000+ brands searchable with AI filters
- Automated competitor tracking: monitors and categorises competitor ad activity
- Creative briefs: generates scripts and storyboards from saved ads; exports to PDF and Google Sheets
- Team collaboration: public share links, commenting, Notion embedding

**Differentiating features**
- Covers the full creative pre-production workflow: inspiration → research → brief → collaboration
- Chrome extension with 20,000+ users; 4.9/5 rating
- Embedded Notion sharing for agency-client workflows

**UX patterns**
- Pinterest-like swipe/save UX for ad inspiration
- Team board organisation with tagging
- Brief generation is lightweight; designed as a starting point, not a full brief platform

**Integration points**
- TikTok Ads Library, Meta Ad Library (save via extension)
- Google Sheets, Notion export
- No direct ad platform integrations for testing or publishing

**Known gaps**
- No creative performance data or analytics layer
- No connection to live campaign metrics
- Brief generation is basic; no feedback loop from performance
- No multivariate testing

**Licence / IP notes**
- Commercial proprietary SaaS; per-seat pricing

---

### MagicBrief

**Core features**
- Creative Research: AI-powered search across 12M+ ads; curated Discover Library of 100,000 ads with theme filters
- Modular brief builder: storyboard creation, real-time team collaboration, persistent share links
- Performance-linked creative direction: identifies creative elements driving performance to inform briefs
- Unlimited workspace members at no additional cost (unlike per-seat competitors)
- Competitor ad monitoring and categorisation

**Differentiating features**
- Treats briefs as living collaborative workspaces (vs. Foreplay's export-to-PDF approach)
- Performance data linked to brief creation: data-driven rather than inspiration-driven
- Unlimited seats model favours agency workflows with large creative teams

**UX patterns**
- Workspace-centric UX; briefs live inside the platform rather than being exported
- Side-by-side ad library + brief builder
- Designed for creative strategists directing external creative producers

**Integration points**
- Meta Ads Library (research integration)
- No direct ad platform integrations for testing or publishing

**Known gaps**
- No multivariate testing
- Analytics layer is less granular than Motion or VidMob
- No consumer panel component
- Limited to creative strategy phase; does not close the loop to performance

**Licence / IP notes**
- Commercial proprietary SaaS

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Multi-platform ad account connection (Meta, Google, TikTok as minimum)
- Performance metrics per creative (CTR, CPA, ROAS, conversions)
- Creative asset management and tagging
- Basic A/B test support or at minimum winner/loser identification
- Shareable reporting dashboards
- Automated creative performance alerts (fatigue, budget waste)

### Differentiating Features
- Statistical significance tracking built into test workflows (only Marpipe does this well)
- Element-level attribution (which specific element caused the performance delta)
- Frame-by-frame video analysis with scene-level engagement signals
- Consumer/panel emotional response measurement
- Pre-launch performance prediction using AI scoring
- Cross-platform unified creative intelligence (Meta + Google + TikTok + LinkedIn in one view)
- Conversational AI querying live performance data
- Creative brief generation directly from performance insights

### Underserved Areas / Opportunities
- **Integrated generation + rigorous testing**: No single platform does both creative generation *and* statistically rigorous multivariate testing well. Teams must stitch together two or more tools.
- **Video multivariate testing**: Static image multivariate testing (Marpipe) is well-addressed; video multivariate testing (testing different hooks, audio tracks, end cards) is not systematically supported by any tool.
- **Mid-market access to element attribution**: VidMob's deep element analysis costs enterprise budgets. There is no affordable equivalent for growth-stage DTC brands.
- **Performance ↔ brief feedback loop**: Tools that generate briefs (Foreplay, MagicBrief) do not integrate live performance data. Tools with performance data (Motion, VidMob) do not auto-generate actionable briefs.
- **CTV creative testing**: The CTV ad format is growing rapidly but there are no dedicated multivariate testing tools for streaming video creative.
- **Open-source creative testing infrastructure**: The entire space is commercial SaaS; developers and agencies building custom tooling have no open foundation to build on.
- **Pre-launch AI prediction at accessible price points**: AdCreative.ai and Pencil offer prediction but their models are opaque and unvalidated. A transparent, calibrated pre-launch scoring model (with disclosed methodology) does not exist as an open tool.

### AI-Augmentation Candidates
- **Element auto-tagging**: Manual creative tagging is tedious and inconsistent; AI computer vision can automate this reliably (VidMob demonstrates viability; commodity capability is emerging)
- **Creative fatigue prediction**: Identifying when a creative is about to exhaust its audience before ROAS collapses — currently reactive in most tools
- **Natural language querying of performance data**: Conversational interface over ad metrics (Superads Ask AI is an early example) could replace static dashboards for most users
- **Automated test design**: AI could design the optimal multivariate test plan (which variables to test, what sample size to target, when to stop) — no platform does this fully
- **Brief generation from performance**: Automatically generating creative briefs for human creators or AI generation tools based on winning patterns, with element-level specificity

---

## Legal & IP Summary

No open-source creative testing tools were identified in this survey. All solutions are commercial proprietary SaaS. VidMob holds proprietary AI models and the "Aperture" framework as differentiated IP; System1 holds FaceTrace® as patented measurement methodology. AdCreative.ai's Creative Scoring model and Pencil AI's predictive scoring are undisclosed proprietary models with no published methodology, making independent validation impossible. No patent conflicts were identified for building an open-source creative testing platform, as the core techniques (multivariate testing, statistical significance, computer vision element tagging) are well-established in the academic and open-source literature. Standard open-source computer vision libraries (CLIP, DINO, Rekognition API, Azure Vision) can be used as the element-tagging foundation without IP concerns.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Connect to Meta Ads and Google Ads accounts and ingest creative performance data
- Organise creative assets with auto-tagging by format, type, and platform
- Run structured A/B and multivariate creative tests with statistical significance tracking
- Element-level performance breakdown: attribute results to specific creative variables (image, headline, CTA)
- Unified cross-platform dashboard showing performance by creative across connected accounts
- Creative fatigue alerting

**Should-have (v1.1)**
- Video ad testing: hook analysis, frame-by-frame engagement breakdown, variant comparison
- TikTok Ads and LinkedIn Ads connectors
- Conversational AI query interface over live creative performance data
- Automated test design recommendations (which variables to test given available data)
- Creative brief generation from winning patterns; export to Google Docs / Notion
- Competitor ad monitoring and categorisation (ad library integration)

**Nice-to-have (backlog)**
- Pre-launch AI performance prediction (scoring new creatives before spend)
- Consumer panel / lightweight qualitative response layer (emotional scoring)
- CTV / streaming ad creative testing support
- API for programmatic creative submission and results retrieval
- White-label reporting for agency use
- Brand safety scoring and governance controls
