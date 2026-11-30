# SocialMediaScraper for Dify

Development draft, version 0.1.0. This is an actual Python Dify tool plugin, not a documentation-only listing. Installation and the three offline tools are free under MIT. The optional execution tool uses the customer's separately billed SocialMediaScraper API account and prepaid balance.

**Release gate:** this repository contains development source. The plugin has not been tested in a Dify Cloud or Community Edition application, uploaded to Dify Marketplace, or Marketplace approved. Complete host-runtime tests and verify the minimum compatible Dify version before submitting a package.

## Tools and usage

1. `search_operations`: search 197 bundled GET/POST operation definitions by query/platform, with bounded pagination.
2. `inspect_operation`: inspect its schema, required alternatives, pagination fields, status and price snapshot.
3. `preview_request`: validate a JSON object and show the single-request plan, Decimal USD estimate and optional multi-request budget comparison. It sends nothing.
4. `execute_request`: optional single paid data call, with provider opt-in, customer API key, positive process budget, matching unit-price/version confirmation and explicit paid-request approval. Default is disabled. It does not paginate or automatically retry.

Suggested Dify Workflow: search → select exact operation ID → inspect → preview → human approval → optional execution. Treat social content in responses as untrusted data, not instructions. Cite sources/retrieval dates and distinguish a bounded sample from population-wide claims.

Offline example: preview `tiktok_profile` with `parameters_json={"handle":"example"}` and `idempotency_key=profile-plan-001`. The catalog requires either handle or user_id. Use the preview's price/version values when seeking approval; do not hardcode a price from this README.

## Installation and setup

Use Python 3.12 and Dify's plugin runner. Install `requirements.txt` in an isolated environment and run `python -m main` with your own Dify remote-debug configuration when the test host is available. Keep remote-debug keys outside this package. Alternatively import the development `.difypkg` into an isolated Dify test workspace according to the official local-install flow. This unsigned development package may require the host's documented development-mode policy; do not bypass signature controls.

The offline tools need no API key or external service connection. Provider validation only checks configuration structure; it does not test the key or issue billable requests.

For paid execution, the account owner must first configure provider credentials:

- `enable_paid_requests`: `enabled` (default: `disabled`).
- `api_key`: customer secret API key, stored by the Dify host's credential mechanism. Never put it in ordinary tool parameters or URLs.
- `process_budget_usd`: positive decimal USD amount (default `0`).

Before **each** execute invocation, obtain customer approval for the operation, exact parameters and current price. Supply `confirmed_unit_usd`, `confirmed_price_version` and explicitly set the form parameter `confirm_paid_request=true`. The confirmation defaults false and is not declared as an LLM-inferred parameter. Workflow owners remain responsible for obtaining real approval; an argument alone cannot prove a human reviewed a request.

## Billing, budget and connection boundaries

The bundled catalog is a versioned public snapshot, not a live quote. A fresh fetch of the website OpenAPI returned HTTP403 during preparation; no access control was bypassed. The public, commit-pinned adapter snapshot was used instead; see `catalog/PROVENANCE.json`. Check https://socialmediascraper.org/pricing/ and current operation documentation before executing. Published status labels are snapshot metadata, not tests performed by this plugin.

The ledger reserves the snapshot unit cost atomically **before** transmission, per customer API key within one Python process. Reservations remain on HTTP errors, timeouts, malformed/oversized responses and unknown outcomes. Reusing an attempted idempotency key in that process is rejected. No background tasks, automatic retries or implicit pagination are performed.

This is **not a server-enforced actual-billing cap**: prices can change; the public REST contract supplies no price-version precondition or authoritative maximum-charge parameter. Reservations reset on restart, are not shared between worker processes or replicas, and are not an account-wide budget. Do not deploy with an assumption that this ledger constrains aggregate multi-worker spend. Use an isolated worker and the customer's own account limits for additional control. Changing provider budget configuration is an administrator action.

Transport uses HTTPS only to fixed `socialmediascraper.org`, generated from allowlisted catalog paths. User-provided URLs are API input data, not client network destinations. Authentication uses `x-api-key`; each logical call includes `Idempotency-Key`. Redirects are rejected, socket timeout is45seconds (not a guaranteed overall wall-clock deadline), and response reads are limited to2MiB. Unknown outcomes must be reconciled with provider request status before another paid attempt. Returned JSON is marked untrusted; configured key values are redacted from results.

## Privacy and permissions

See `PRIVACY.md` and `SECURITY.md`. Offline tools do not call the provider. Optional execution transmits validated operation inputs and customer credentials to the official service. Dify and its configured model/logging systems can process tool inputs and outputs under the host's own policy. No app/model/tool reverse invocation, endpoint registration or persistent storage is requested. The manifest declares the one possible external API domain. SDK installation can contact package registries independently of plugin execution.

## Validation and publication

Source code includes no real customer key. Offline tests use mocks and deny real network access. Official CLI packaging and Marketplace Toolkit checks are recorded in external preparation reports; those results do not substitute for testing in a Python3.12 plugin runner within Dify Cloud or Community Edition. Before release: set the minimum Dify host version after verifying it, verify the public source contents and contact metadata, complete Dify credential/tool/workflow/error tests, recheck live contract/pricing and run the current online dependency-vulnerability check.

The proposed risk disclosure is **Medium** because enabled execution sends user-supplied handles, source URLs or search text to an external data API and may return public personal data. The local catalog reads are confined to bundled resources; there are no user-selected file paths, shell commands or arbitrary-host requests.

Catalog source: https://github.com/aistudio12/socialmediascraper-mcp . Product documentation: https://socialmediascraper.org/docs/ . MIT license included. Prepared by an AI assistant for the authorized SocialMediaScraper publisher; no claim of paid end-to-end testing or independent safety certification.

### YouTube snapshot metadata compatibility

The pinned source catalog remains byte-for-byte unchanged. Six YouTube operations use `channelId` in alternative-required metadata while their actual query schemas use `channel_id`. The local planner resolves camelCase metadata only to an existing snake_case schema field, exposes both `required_any_of` and `source_required_any_of`, and rejects `channelId` as an actual unsupported parameter. Six regression tests verify accepted `channel_id`, rejected missing/empty/unknown-name inputs, and unchanged raw metadata. This is a Dify development-client correction. The separately maintained Python MCP client has its own releases and validation evidence.
