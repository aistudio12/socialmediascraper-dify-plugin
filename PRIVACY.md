# Privacy policy — development plugin

Operator/publisher: SocialMediaScraper, GitHub aistudio12. Proposed release contact: rhua4070@gmail.com (review before public release). This source/package is a development draft and is not yet published to the Dify Marketplace.

The offline discovery, schema inspection and request preview tools process supplied text/parameters in the plugin's memory against a bundled catalog. They do not send those inputs to SocialMediaScraper or another external service. Preview results can contain the validated parameters so the customer can review a request.

If the account owner explicitly enables paid execution and approves a request, the plugin sends validated operation parameters (which may include public social-media handles, profile/post URLs, search text or identifiers), its idempotency key and the customer's API key to https://socialmediascraper.org over HTTPS. That service processes requests under its own policies and may charge the prepaid account. The response can include public personal data. Minimize the requested scope and avoid unnecessary retention. Do not provide private content or third-party credentials as operation inputs.

The plugin does not intentionally write user inputs, API keys or responses to persistent storage, analytics or its own logs. Its process-memory ledger retains a hash of the API key, attempted idempotency identifiers and reserved snapshot costs until process exit. Keys remain in host-provided runtime credentials as needed; configured key values are redacted from returned results. This is not a guarantee that all arbitrary secrets in user text can be recognized.

Dify's host, workspace administrators, workflow history, configured model providers and logging systems may receive or retain inputs/results under their own policies. Provider secrets are configured using Dify's secret-input field; this plugin does not control host credential encryption, backups, tenancy or retention. Consult the hosting operator before entering sensitive data.

No tracking cookies, advertising SDK, marketing subscription, sale of user data, account creation, payments or balance top-ups are implemented. Installing dependencies may contact package registries; local development/validation tools are separate from plugin runtime. See README and SECURITY for network and paid-execution boundaries.
