# Standards & API Reference

> Project: Ad Creative Testing Platform · Generated: 2026-05-03

## Industry Standards & Specifications

### IAB Tech Lab Standards

**OpenRTB 2.x / 3.0 — Real-Time Bidding Specification**
- Official URL: https://iabtechlab.com/standards/openrtb/ | GitHub: https://github.com/InteractiveAdvertisingBureau/openrtb2.x
- The foundational protocol for programmatic ad transactions. Governs how ad creatives are described, transacted, and measured across exchanges. A creative testing platform integrating with DSPs or feeding results back to programmatic buying workflows must understand OpenRTB creative object schemas.

**AdCOM (Advertising Common Object Model) v1.0**
- Official URL: https://github.com/InteractiveAdvertisingBureau/AdCOM/blob/master/AdCOM%20v1.0%20FINAL.md
- Standardises shared objects (ads, placements, users, devices, publishers) factored out of OpenRTB for reuse across multiple IAB specifications. Defines the canonical data model for ad creative attributes and metadata — directly relevant to any platform that describes or exchanges creative asset metadata.

**Open Measurement SDK (OM SDK)**
- Official URL: https://iabtechlab.com/standards/open-measurement-sdk/ | Android docs: https://interactiveadvertisingbureau.github.io/Open-Measurement-SDKAndroid/
- Provides common code and libraries for third-party measurement access via the OMID API. Publishers and apps integrating OM SDK send standardised measurement signals. Relevant for a creative testing platform that tracks viewability and engagement metrics directly from publisher environments. 2025 roadmap includes device attestation for fraud prevention.

**IAB Ad Product Taxonomy**
- Official URL: https://iabtechlab.com/standards/ (see Content Taxonomy section)
- Standardised nomenclature for describing the product or service being advertised within a creative unit. Enables categorisation and cross-campaign comparison of creative types; essential for any platform building a creative taxonomy layer.

**IAB Ad Creative ID Framework (ACIF)**
- Under active development (2025 roadmap); cross-television measurement focus
- URL: https://iabtechlab.com/the-iab-tech-lab-2025-roadmap/
- Enables universal creative identification across streaming and broadcast TV. Relevant for platforms expanding into CTV creative testing, where the same creative asset must be tracked across multiple streaming publishers.

**IAB CTV Ad Format Guidelines (December 2025)**
- URL: https://ppc.land/content/files/2025/12/TV-Ad-Format-Guidelines-For-Public-Comment-Dec-2025.pdf
- Establishes six new CTV creative formats with specifications for consumer experience, file types, sizes, and interactivity best practices. Directly relevant to platforms testing ad creatives across streaming video environments.

**VAST (Video Ad Serving Template) 4.x**
- Official URL: https://iabtechlab.com/standards/vast/
- XML-based standard for delivering video ads from ad servers to video players. Defines creative metadata, media files, tracking events, and companion ads. Any platform testing video ad creatives across programmatic inventory must handle VAST responses.

**VPAID / SIMID (Secure Interactive Media Interface Definition)**
- Official URL: https://iabtechlab.com/standards/simid/
- SIMID is the modern replacement for VPAID, enabling interactive video ad experiences with a secure JavaScript API. Relevant for platforms testing interactive video creative formats.

### Privacy and Consent Standards

**IAB Transparency & Consent Framework (TCF) v2.2**
- Official URL: https://iabeurope.eu/transparency-consent-framework/ | GitHub implementation guide: https://github.com/InteractiveAdvertisingBureau/GDPR-Transparency-and-Consent-Framework/blob/master/TCFv2/TCF-Implementation-Guidelines.md
- Cross-industry GDPR consent signal standard; defines the Transparency and Consent String (TC String) API used by Consent Management Platforms (CMPs). Any platform that collects consumer research data or operates in the EU must implement TCF-compliant consent handling.

**IAB Global Privacy Platform (GPP)**
- Official URL: https://iabtechlab.com/standards/global-privacy-platform/
- Successor to TCF for multi-jurisdiction privacy signal management (GDPR, CCPA/CPRA, other state laws). Compliance testing tools are under development in the 2025 roadmap. Creative testing platforms handling audience data across jurisdictions must support GPP signals.

**PAIR Protocol (Publisher Advertiser Identity Reconciliation)**
- URL: https://iabtechlab.com/the-iab-tech-lab-2025-roadmap/
- Privacy-preserving identity reconciliation standard allowing performance data to be matched to audience segments without transmitting PII. Relevant for platforms linking creative performance to audience-level data for segmented A/B analysis.

**GDPR (General Data Protection Regulation) — EU 2016/679**
- Official URL: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32016R0679
- Governs data collection, processing, and storage for EU residents. Consumer panel data, behavioural measurement, and audience-linked performance data collected during creative testing are subject to GDPR requirements (data minimisation, consent, right to erasure).

**CCPA / CPRA (California Consumer Privacy Act / California Privacy Rights Act)**
- Official URL: https://oag.ca.gov/privacy/ccpa
- US state-level equivalent of GDPR; applies to consumer data collected in California. Platforms collecting panel survey responses or linking creative performance to consumer identity must provide opt-out and deletion mechanisms.

### API Design & Data Model Specifications

**OpenAPI Specification (OAS) 3.1**
- Official URL: https://spec.openapis.org/oas/v3.2.0.html | GitHub: https://github.com/OAI/OpenAPI-Specification
- The standard for describing RESTful API contracts. Any creative testing platform exposing a developer API should publish an OpenAPI 3.1 specification to enable auto-generated client SDKs and interactive documentation. OAS 3.1 is fully compatible with JSON Schema.

**JSON Schema (Draft 2020-12)**
- Official URL: https://json-schema.org/
- Standard for describing and validating JSON data structures. Used for defining creative asset metadata schemas, test configuration payloads, and performance data response models. Works with OpenAPI 3.1 for complete API + data model coverage.

**OAuth 2.0 (RFC 6749) and OpenID Connect**
- OAuth 2.0: https://datatracker.ietf.org/doc/html/rfc6749 | OpenID Connect: https://openid.net/connect/
- Industry-standard authorisation and authentication protocols. All major ad platform APIs (Meta, Google, TikTok, LinkedIn) require OAuth 2.0 for access. A creative testing platform must implement OAuth 2.0 flows to connect to ad accounts on behalf of users, and should use OpenID Connect for user identity management.

**JWT (JSON Web Tokens) — RFC 7519**
- Official URL: https://datatracker.ietf.org/doc/html/rfc7519
- Standard format for encoding claims securely between parties. Used for API authentication tokens and session management in OAuth 2.0 / OpenID Connect flows.

---

## Similar Products — Developer Documentation & APIs

### Meta Marketing API

- **Description:** HTTP-based Graph API for programmatic management of Meta ad campaigns, creatives, audiences, and performance reporting across Facebook, Instagram, Messenger, and Audience Network. Includes Advantage+ Creative API for AI-assisted creative optimisation.
- **API Documentation:** https://developers.facebook.com/docs/marketing-api/
- **SDKs/Libraries:** Python: https://github.com/facebook/facebook-python-business-sdk | Additional SDKs: https://developers.facebook.com/docs/marketing-api/sdks
- **Developer Guide:** https://developers.facebook.com/docs/marketing-api/get-started
- **Standards:** REST/JSON, Graph API; OAuth 2.0 authentication
- **Authentication:** OAuth 2.0 (user access tokens and system user tokens)
- **Creative-Relevant Endpoints:** Ad Creative object API; Ad Creative Insights (performance by creative); Advantage+ Creative (AI-driven creative variation); Meta Ad Library API (competitor creative research)

### Google Ads API

- **Description:** REST and gRPC API for programmatic management of Google Ads campaigns, assets, and performance reporting. Assets API covers image, video, text, and responsive ad formats. Supports Google Ads Query Language (GAQL) for flexible performance queries.
- **API Documentation:** https://developers.google.com/google-ads/api/docs/assets/overview
- **SDKs/Libraries:** Java, PHP, Python, .NET, Ruby, Perl: https://developers.google.com/google-ads/api/docs/client-libs
- **Developer Guide:** https://developers.google.com/google-ads/api/docs/start
- **Standards:** REST/JSON and gRPC (proto); OAuth 2.0 authentication
- **Authentication:** OAuth 2.0 (developer token + OAuth credentials)
- **Creative-Relevant Endpoints:** Assets API (upload/manage image and video assets); Asset performance reporting at ad group, campaign, customer level; Responsive search and display ad creative management

### TikTok Marketing API (TikTok for Business API)

- **Description:** REST API for managing TikTok Ads Manager campaigns, creative assets, and performance reporting. Provides batch creative upload, creative performance data, and Split Test API for structured A/B testing — the only major platform exposing a dedicated split-test API endpoint.
- **API Documentation:** https://business-api.tiktok.com/portal | Ad Details: https://developers.tiktok.com/doc/commercial-content-api-get-ad-details
- **SDKs/Libraries:** Python, JavaScript, Java: https://github.com/tiktok/tiktok-business-api-sdk
- **Developer Guide:** https://developers.tiktok.com/products/commercial-content-api
- **Standards:** REST/JSON; OAuth 2.0
- **Authentication:** OAuth 2.0
- **Creative-Relevant Endpoints:** Creative Materials API (batch upload); Ad Details API (creative performance); Split Test API (A/B test management); Commercial Content API (creative library management)

### LinkedIn Marketing API

- **Description:** REST API for managing LinkedIn ad campaigns, creatives, and analytics. Creatives API enables programmatic upload and management of sponsored content, image/video ads, and document ads. Ad Analytics API provides performance reporting at creative granularity.
- **API Documentation:** https://learn.microsoft.com/en-us/linkedin/marketing/overview | Creative management: https://learn.microsoft.com/en-us/linkedin/marketing/integrations/ads/account-structure/create-and-manage-creatives
- **SDKs/Libraries:** No official SDK; REST calls via Postman collection: https://www.postman.com/linkedin-developer-apis/linkedin-marketing-solutions-versioned-apis/overview
- **Developer Guide:** https://developer.linkedin.com/product-catalog/marketing/advertising-api
- **Standards:** REST/JSON; OAuth 2.0; versioned API (monthly versions)
- **Authentication:** OAuth 2.0 (partner application approval required)
- **Creative-Relevant Endpoints:** Creatives API; Ad Analytics API (creative-level performance)

### VidMob Creative Automation API

- **Description:** Enterprise REST API exposing VidMob's creative intelligence capabilities: Creative Tags API (element-level tagging), Creative Scoring API, and bulk creative asset ingestion. Enables integration of VidMob's AI element analysis into custom analytics stacks and internal tooling.
- **API Documentation:** https://docs.ca-api.vidmob.com/ | Help: https://help.vidmob.com/en/articles/12676204-vidmob-api-overview-unlock-your-creative-data
- **SDKs/Libraries:** Not publicly disclosed; REST-based
- **Developer Guide:** https://help.vidmob.com/en/articles/9805918-how-do-i-set-up-the-creative-scoring-and-creative-tags-apis
- **Standards:** REST/JSON; OAuth for enterprise authentication
- **Authentication:** API key (enterprise; requires onboarding)
- **Creative-Relevant Endpoints:** Creative Tags API (automated element tagging); Creative Scoring API (performance prediction score); Creative Data Exports API

### Motion API

- **Description:** REST API providing access to Motion's creative analytics data for programmatic integration with external tools and dashboards. Primarily used by advanced users building custom reporting integrations on top of Motion's creative intelligence layer.
- **API Documentation:** https://docs.usemotion.com/
- **SDKs/Libraries:** Not publicly disclosed
- **Developer Guide:** https://help.usemotion.com/integrations/integrations-101/api-docs
- **Standards:** REST/JSON
- **Authentication:** API key
- **Creative-Relevant Endpoints:** Creative performance data; creative tag and classification data; account and ad account management

### AdCreative.ai API

- **Description:** REST API enabling programmatic creative generation, creative scoring, and publishing to ad platforms. Allows integration of AdCreative.ai's AI generation engine into existing marketing automation workflows and custom dashboards.
- **API Documentation:** Available to paying subscribers via developer dashboard (adcreative.ai)
- **SDKs/Libraries:** Not publicly documented; REST-based with JSON payloads
- **Developer Guide:** Within the platform's developer settings
- **Standards:** REST/JSON; OAuth for ad platform publishing
- **Authentication:** API key
- **Creative-Relevant Endpoints:** Creative generation (image and video); Creative Scoring API (pre-launch performance prediction); Direct publishing to Meta and Google Ads

---

## Notes

### Areas Still Evolving

- **CTV Creative Standards**: The IAB CTV Ad Format Guidelines published in December 2025 are new and still in public comment. No mature testing tooling ecosystem has formed around them yet. A platform building CTV creative testing support should track ACIF development closely.

- **AI Creative Disclosure**: The EU AI Act (effective 2025–2026) and emerging FTC guidance in the US introduce requirements to disclose AI-generated advertising content to consumers. No IAB standard for AI disclosure in creative metadata exists yet, but this is expected to be addressed in the 2026 IAB Tech Lab roadmap.

- **PAIR and Privacy-Preserving Attribution**: The PAIR protocol for linking creative performance to audience segments without PII is still gaining adoption. Platforms building audience-segmented creative A/B testing must currently rely on platform-native audience segmentation (Meta Custom Audiences, Google Customer Match) and cannot yet do this cross-platform in a standardised way.

- **Cross-Platform Creative Performance Data Model**: There is no industry-standard schema for normalising creative performance data across Meta, Google, TikTok, and LinkedIn. Each platform uses different metric names, attribution windows, and creative object structures. A creative testing platform must maintain its own normalisation layer. Defining and publishing an open standard here would be a genuine contribution to the ecosystem.

- **Open-Source Creative Testing Tooling**: There is no widely adopted open-source library for statistical creative testing (multivariate experiment design, significance calculation, multiple testing correction) in the ad-tech domain. The closest adjacent libraries are general-purpose statistics packages (SciPy, statsmodels in Python; ab_test_analyzer) rather than domain-specific ad creative testing frameworks.
