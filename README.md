# Apigee Unified AI Gateway

A hands-on, end-to-end showcase for building an **Enterprise AI Gateway on Apigee X** — giving organizations a single, governed front door for both **Large Language Models (LLMs)** and **AI Agent Tools (Model Context Protocol / MCP)**.

Instead of letting every app and AI agent connect directly to model providers with hardcoded keys and inconsistent security controls, this repository walks you step-by-step through adding **routing, AI safety guardrails, PII redaction, tiered token budgets, semantic caching, MCP tool governance, and FinOps cost tracking** at the Apigee edge — all from interactive Google Colab notebooks.

---

## Architecture at a Glance

```mermaid
flowchart LR
    A[Apps, Chatbots & AI Agents] -->|OpenAI-compatible /v1/chat/completions| G
    A -->|MCP Streamable HTTP /loanservice/mcp & /paymentservice/mcp| M

    subgraph Apigee X Unified AI Gateway
        direction TB
        G[Native LLM Proxy Mode] --> V[1. Schema & Auth<br/>OpenAPI · API Key · Tier Allow-List]
        V --> Q[2. Token Governance<br/>Prompt & Response Token Quotas]
        Q --> P[3. Privacy & Safety<br/>Cloud SDP PII Masking · Model Armor<br/>Prompts, Tool Outputs & Streaming Scan]
        P --> C[4. Edge Semantic Cache<br/>Vector Similarity Lookup & Populate]
        C --> R[5. Smart Routing & Failover<br/>Alias Mapping · Complexity Judge · Fallback]
        R --> F[6. FinOps & Observability<br/>12 Data Collectors · Custom Reports · API Hub]

        M[MCP Gateway Proxies] --> MO[OAuth 2.0 / API Key · Spike Arrest<br/>Per-Tool Quotas via ParsePayload]
    end

    R -->|Keyless Google Auth| VAI[Vertex AI<br/>Gemini & Claude]
    R -->|Optional Multi-Cloud| EXT[OpenAI / Anthropic]
    MO --> TOOLS[Backend MCP Tool Servers<br/>Loans & Payments]
```

---

## Start Here: Guided 4-Notebook Walkthrough

You can run the entire experience directly in **Google Colab** — no local installation required. Each notebook includes interactive forms, automated preflight checks, and visual pass/fail cards so you always know what is happening at every step.

> **Already have an Apigee X organization?** Skip straight to **Notebook 02 (LLM Gateway)** or **Notebook 03 (MCP Gateway)**!

| # | Notebook | What You Will Do | When to Run | Launch |
| :--- | :--- | :--- | :--- | :--- |
| **00** | [`00_setup_vpc_and_ip_ranges.ipynb`](./00_setup_vpc_and_ip_ranges.ipynb) | Validates and creates a clean VPC network, regional subnet, and non-overlapping private IP ranges required by Apigee X. | Only if provisioning a brand-new GCP networking foundation (~2 min). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luiscuellarh/apigee-unified-ai-gateway/blob/main/00_setup_vpc_and_ip_ranges.ipynb) |
| **01** | [`01_apigee_org_and_runtime_setup.ipynb`](./01_apigee_org_and_runtime_setup.ipynb) | Provisions an Apigee X organization (Global Control Plane), runtime instance (PSC or VPC Peering), external HTTPS Load Balancer, environment, and environment group. | Only if you need to create a new Apigee X org & runtime (~35–45 min). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luiscuellarh/apigee-unified-ai-gateway/blob/main/01_apigee_org_and_runtime_setup.ipynb) |
| **02** | [`02_apigee_llm_gateway.ipynb`](./02_apigee_llm_gateway.ipynb) | **Main LLM Gateway Lab.** Progressively builds and live-tests a production-grade AI Gateway across 7 areas: routing, Model Armor safety, PII redaction, tiered token quotas, semantic caching, FinOps dashboards, and cleanup. | **Core demo** — run on any active Apigee X org (~15–20 min). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luiscuellarh/apigee-unified-ai-gateway/blob/main/02_apigee_llm_gateway.ipynb) |
| **03** | [`03_apigee_mcp_gateway.ipynb`](./03_apigee_mcp_gateway.ipynb) | **AI Agent Tools (MCP) Lab.** Deploys two governed Model Context Protocol gateways (Loans with OAuth 2.0 + Payments with API Keys) and launches interactive web clients inside Colab to discover and invoke tools safely. | Run to showcase AI agent tool security & per-tool quotas (~10 min). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luiscuellarh/apigee-unified-ai-gateway/blob/main/03_apigee_mcp_gateway.ipynb) |

---

## What Happens Inside the Main LLM Lab (`02_apigee_llm_gateway.ipynb`)

Rather than deploying everything at once as a black box, **Notebook 02** layers enterprise capabilities one stage at a time on `/v1/chat/completions` so you can test and observe the impact of each control live:

1. **Step 0 — Platform Readiness & Keyless Cloud Setup**
   Automatically installs tooling (`aft`), clones this repository, enables required GCP APIs, creates a least-privilege runtime Service Account (no static JSON keys), and provisions 12 custom Apigee AI analytics collectors.
2. **Area 1 — Multi-Model Agility & Smart Routing**
   Exposes one vendor-neutral OpenAI-compatible endpoint backed by Vertex AI (Gemini & Claude). Tests model alias mapping (e.g., `gemini-flash-latest` and legacy `gemini-2.5-flash` → `gemini-4-hydrogen`), live word-by-word SSE streaming, and complexity-aware `smart-router` model selection (`gemini-3.5-flash-lite` / `gemini-4-hydrogen` / `gemini-4-argon` / `claude-opus-5`), plus automatic target failover.
3. **Area 2 — Brand Safety & Cyber-Defense Guardrails (Model Armor)**
   Activates bidirectional edge safety scanning. Lets you run one-click red-team tests for prompt injections, jailbreaks, phishing URLs, **indirect prompt injections hidden inside AI tool outputs**, and **continuous real-time scanning of SSE streams** — blocking threats before they reach the model or user.
4. **Area 3 — Privacy & Automatic PII De-Identification (Cloud SDP)**
   Integrates Google Cloud Sensitive Data Protection (Cloud DLP) inline on incoming prompts to automatically redact sensitive personal and financial details (names, emails, phone numbers, card numbers) *before* prompts ever leave your security perimeter to an LLM.
5. **Area 4 — Tiered AI API Products & Live Token Quotas**
   Publishes **Basic**, **Standard**, and **Premium** API Products with per-model access rules and per-minute/per-hour token budgets. Demonstrates native AI-formatted `401` (invalid key), `403` (model not allowed on tier), and `429` (token quota exceeded) responses.
6. **Area 5 — Sub-Second UX & Cost Avoidance (Semantic Caching)**
   Enables meaning-aware edge caching backed by vector embeddings. Runs a side-by-side benchmark showing how a rephrased question hits the Apigee edge cache (`cached-content: true`), cutting latency dramatically while consuming **zero** new backend LLM tokens.
7. **Area 6 — Executive FinOps, Latency SLO & Governance Analytics**
   Creates 3 Apigee custom AI reports and renders a live executive dashboard tracking token spend by model/user/cost center, Time to First Token (TTFT) against SLOs, quota utilization, and security block rates.
8. **Area 7 — Operational Footprint Audit & Optional Safe Cleanup**
   Audits all active lab proxies and reports in your environment, with an opt-in (`CONFIRM_DELETE`) switch to cleanly decommission lab deployments when finished.

---

## Apigee Features Used in This Repository

Every capability in this repo uses native Apigee X features and policies. Here is what each feature does in plain language and how it maps to Apigee under the hood:

| Capability | What It Does for Users & Teams | Apigee Feature / Policy Behind It |
| :--- | :--- | :--- |
| **Native LLM Proxy Mode** | Makes Apigee transparent to AI apps and SDKs: when Apigee blocks a request (bad key, disallowed model, quota hit, safety block), clients receive standard provider-native JSON error envelopes instead of generic gateway errors. | `<ProxyOperationMode defaultFormat="OPENAI_CHAT_COMPLETIONS">LLM</ProxyOperationMode>` + `AssignMessage` `<LLMResponse>` |
| **Request Schema Validation** | Rejects malformed chat requests at the edge before spending compute or LLM tokens, while supporting multi-step agent `tool_calls` and `role: "tool"` messages. | `OASValidation` with OpenAPI 3.0 schema (`features/ai-endpoint-completions.yaml`) |
| **AI Safety Guardrails (Prompts, Tools & Streams)** | Blocks prompt injections, jailbreaks, hate/harmful content, malicious links, **hidden attacks inside tool outputs**, unsafe **tool-call arguments**, and unsafe **live SSE stream chunks** in real time. | `SanitizeUserPrompt` (`<UserPromptSource>`, `<FunctionResponseSource>`) + `SanitizeModelResponse` (`<LLMResponseSource>`, `<FunctionCallSource>`, `<ContinuousScan>true</ContinuousScan>`) integrated with **Google Cloud Model Armor** |
| **Live SSE Streaming Control** | Inspects Server-Sent Events chunk-by-chunk as tokens stream from the LLM, enabling continuous safety scanning and accurate streaming token counting without breaking real-time UX. | Target `EventFlow` (`mode: Response`) |
| **Inline PII Redaction** | Masks sensitive customer data (PII/PCI) before prompts are sent to an LLM so private data is never exposed to foundation models. | `ServiceCallout` to **Cloud Sensitive Data Protection (SDP / DLP)** (`features/ai-security-anonymization-sdp.yaml`) |
| **Tiered AI Monetization & Token Quotas** | Controls *which* models each app tier can call and enforces token consumption limits (tracking prompt tokens and response tokens separately without double-counting in API Hub). | **API Products (`llmOperations`)**, `VerifyAPIKey`, `PromptTokenLimit`, and `LLMTokenQuota` (`EnforceOnly` + `CountOnly`) |
| **Semantic Edge Caching** | Recognizes when two differently worded prompts ask the same thing for the same model and serves the cached answer straight from the edge (isolated per provider & model, 5-minute / `300s` default TTL) — lowering latency and avoiding duplicate LLM costs. | `SemanticCacheLookup` & `SemanticCachePopulate` with composite `<CacheKey>` (provider + model), configurable `<DistanceMeasureType>` (default `DOT_PRODUCT_DISTANCE`), and `TTLInSeconds` (`300`) |
| **Smart Routing & Automatic Failover** | Maps friendly model aliases, evaluates prompt complexity to route simple vs. complex tasks to the right model, and automatically fails over to Vertex AI Gemini (`gemini-4-hydrogen`, or `gemini-4-argon` if Hydrogen itself fails) on any target HTTP 4xx/5xx or transport error (`X-Failover-*` headers) while preserving SDP PII redaction, analytics, and Model Armor response scanning. | `KeyValueMapOperations`, `ServiceCallout` (model judge & failover), `RouteRule`, and keyless `<GoogleAccessToken>` outbound auth |
| **FinOps Chargeback & AI Analytics** | Captures per-request model, provider, user, cost center, prompt/response tokens, TTFT latency, and estimated USD cost for Apigee Custom Reports and **API Hub AI Performance** dashboards. | `DataCapture` (12 `dc_ai_*` Data Collectors) + Apigee Custom Reports (`config/reports/create-reports.sh`) |
| **MCP AI Agent Tool Governance** | Applies API security, OAuth 2.0 or API Key auth, spike protection, and **per-tool rate limits** (e.g., `tools/call/calculate_monthly_installment`) to Model Context Protocol servers. | `ParsePayload` (MCP protocol parsing), **API Products (`payloadOperations`)**, `OAuthV2`, `SpikeArrest`, and `Quota` |
| **Composable Proxy Templates (IaC)** | Assembles full Apigee proxies, API products, and developer apps from small, reusable YAML building blocks so teams can mix and match governance layers without hand-editing raw XML. | **Apigee Templater (`aft`)** (`templates/`, `features/`, `config/`) |

---

## Demo Access Tiers & Test Credentials

When you run **Area 4** in Notebook 02 (or Notebook 03 for MCP), these ready-to-use API Products and test keys are provisioned automatically so you can test allowed and blocked behaviors immediately:

### LLM Gateway Tiers (`config/products/` & `config/apps/user_apps.yaml`)

| Tier / API Product | Demo API Key (`x-api-key`) | Allowed Models | Token Quota | What It Demonstrates |
| :--- | :--- | :--- | :--- | :--- |
| **Basic** (`ai-basic-package`) | `basic-app-key-123` | `gemini-3.5-flash-lite` only | 1,000 tokens / min | Fast `403` demo when requesting `gemini-4-hydrogen` or Claude, and fast `429` burst quota enforcement. |
| **Standard** (`ai-standard-package`) | `standard-app-key-123` | `gemini-3.5-flash-lite`, `gemini-4-hydrogen`, `gemini-3.8-flash` | 3,000 tokens / min per model | Everyday multi-model access; restricts `gemini-4-argon` and Claude (`403`). |
| **Premium** (`ai-premium-package`) | `premium-app-key-123` | `gemini-3.5-flash-lite`, `gemini-4-hydrogen`, `gemini-4-argon`, `gemini-3.8-flash`, Claude Sonnet 5, Claude Opus 5 + MCP CustomerService | Unlimited (3.5 Lite) · 10,000 tokens / min (other Gemini) · 10,000 tokens / hr (Claude Opus) | Full enterprise access across providers plus MCP tools. |

### MCP Agent Packages (`03_apigee_mcp_gateway.ipynb`)

| MCP Gateway | Auth Method | Endpoint | Governed Tools |
| :--- | :--- | :--- | :--- |
| **Loans MCP Gateway** (`mcp-gateway-loan-product`) | OAuth 2.0 Client Credentials (`auth-oauth-server`) | `/loanservice/mcp` | `tools/list`, `tools/call/calculate_monthly_installment` (30 calls/min + 30 QPS spike arrest) |
| **Payments MCP Gateway** (`mcp-gateway-payment-product`) | API Key (`x-api-key`) | `/paymentservice/mcp` | `tools/list`, `tools/call/get_account_balance` (30/min), `tools/call/get_recent_transactions` (30/min) via `ai-payment-package` |

---

## Repository Structure & Progressive Templates

Everything is organized into composable YAML templates and reusable features built with [Apigee Templater (`aft`)](https://github.com/apigee/apigee-templater):

```text
apigee-unified-ai-gateway/
├── 00_setup_vpc_and_ip_ranges.ipynb         # Optional: VPC, subnet & Apigee IP ranges
├── 01_apigee_org_and_runtime_setup.ipynb    # Optional: Apigee X org, runtime & HTTPS LB
├── 02_apigee_llm_gateway.ipynb              # Main interactive LLM Gateway lab (Areas 0–7)
├── 03_apigee_mcp_gateway.ipynb              # Interactive MCP Agent Gateway lab
├── templates/                               # Complete proxies assembled from features
│   ├── llm-gateway-completions-no-auth.yaml
│   ├── llm-gateway-completions-no-auth-model-armor.yaml
│   ├── llm-gateway-completions-no-auth-ma-sdp.yaml
│   ├── llm-gateway-completions-auth-ma-sdp.yaml
│   ├── llm-gateway-completions-auth-ma-sdp-semantic.yaml
│   ├── mcp-gateway-loan-product.yaml
│   └── mcp-gateway-payment-product.yaml
├── features/                                # Reusable Apigee policy building blocks
│   ├── ai-endpoint-completions.yaml         # OpenAI /v1/chat/completions + OAS validation
│   ├── ai-model-preprocess.yaml             # Model detection, alias mapping & smart-router
│   ├── ai-target-googlecloud.yaml           # Vertex AI targets with keyless Google auth
│   ├── ai-model-failover.yaml               # Automatic target failover handler
│   ├── ai-model-postprocess.yaml            # Token/cost analytics & 12 dc_ai_* DataCapture
│   ├── ai-security-modelarmor.yaml          # Model Armor prompt, tool & streaming scan
│   ├── ai-security-anonymization-sdp.yaml   # Cloud SDP (DLP) inline PII de-identification
│   ├── ai-token-quota.yaml                  # Model allow-list, PromptTokenLimit, LLMTokenQuota & <LLMResponse>
│   ├── ai-semantic-cache.yaml               # SemanticCacheLookup/Populate (CacheKey, DistanceMeasureType, TTL)
│   ├── auth-apikey-verify.yaml              # API key verification (shared by LLM & MCP)
│   ├── auth-oauth-server.yaml               # OAuth 2.0 client-credentials token server
│   ├── api-quota-policy-spike-oauth.yaml    # OAuth verification, SpikeArrest & Quota
│   └── mcp-loan-endpoint.yaml               # MCP ParsePayload & Loans backend route
└── config/
    ├── products/                            # Tiered LLM & MCP API Product definitions
    ├── apps/                                # Demo developers, apps & credentials
    └── reports/create-reports.sh            # Provisions 3 Apigee AI FinOps custom reports
```

### How the 5 LLM Templates Layer Capabilities

| Template (`templates/`) | Routing, Failover & FinOps | Model Armor (Prompt, Tool & Stream) | Cloud SDP PII Masking | API Key Auth & Token Quotas | Semantic Cache |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `llm-gateway-completions-no-auth.yaml` | ✅ | — | — | — | — |
| `llm-gateway-completions-no-auth-model-armor.yaml` | ✅ | ✅ | — | — | — |
| `llm-gateway-completions-no-auth-ma-sdp.yaml` | ✅ | ✅ | ✅ | — | — |
| `llm-gateway-completions-auth-ma-sdp.yaml` | ✅ | ✅ | ✅ | ✅ | — |
| `llm-gateway-completions-auth-ma-sdp-semantic.yaml` | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Prerequisites & Tips

- **Google Cloud Project & Apigee X:** An active Apigee X organization with an environment (e.g., `dev`) and HTTPS Load Balancer hostname. If you don't have one yet, start with Notebooks `00` and `01`.
- **Permissions:** Your Google account needs permissions to deploy Apigee proxies/products/apps, manage IAM bindings for the runtime service account, and (for optional template provisioning) manage Model Armor and Cloud DLP templates. **Step 0** checks all APIs and bindings automatically and reports clear next steps if anything is missing.
- **No Basepath Collisions:** All 5 LLM lab proxies share `/v1/chat/completions`, so each step in Notebook `02` automatically undeploys the previous stage before deploying the next.
- **Safe Cleanup:** Run **Area 7 (`CONFIRM_DELETE = False`)** at any time to audit what is active, or flip `CONFIRM_DELETE = True` to cleanly undeploy lab proxies when your demo is done.
