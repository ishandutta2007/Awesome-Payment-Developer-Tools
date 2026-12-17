# Awesome-Payment-Developer-Tools

# Top Payment Developer Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on SDKs, Sandbox Environments & Self-Hosted Payment Infrastructure*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Developer Tools**. These tools help developers integrate payments faster—providing SDKs, sandbox environments, CLI utilities, API explorers, and self-hosted platforms that expose payment capabilities through code rather than dashboards.

**Examples** include Stripe Developer Tools, Adyen Developer Portal, Square Developer, Braintree SDK, Plaid, Dwolla, Marqeta, Checkout.com, Mollie, RazorpayX, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the orchestration and infrastructure layer**, though the SDKs and developer portals from major PSPs are typically open-source client libraries rather than self-hosted platforms. **Hyperswitch** is the standout—a fully open-source payments platform from Juspay with enterprise-grade orchestration, modular vault, routing, and reconciliation . **Mojaloop** provides open-source instant payments infrastructure for inclusive payment schemes . **gopay** and **openupi** demonstrate Go and Python payment SDK patterns. The gap versus SaaS is **card network connectivity**—no open-source project is a registered acquirer, and PSP developer tools like Stripe's CLI and MCP server are proprietary tooling around proprietary APIs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Developer Tools](https://docs.stripe.com/)**  
  The most comprehensive developer toolchain in payments: **Stripe CLI** for local testing and sandbox creation (`stripe sandbox create`), **server-side SDKs** for every major language, **sample projects**, **API upgrades** tracking, and **Stripe MCP server + agent skills** for AI-assisted integration . **LLM-optimized documentation**: Stripe explicitly instructs AI agents to use PaymentIntents (never Charges), Payment Element (never Card Element), and dynamic payment methods . **Best for**: developers wanting the broadest tooling ecosystem and AI-agent-ready documentation.

- **[Adyen Developer Portal](https://docs.adyen.com/)**  
  **API Explorer** for interactive API reference, **server-side libraries** for every major language, **Postman collections** for all APIs, **API Diff Tool** for version comparison, **API Logs** for debugging past requests, and **test card numbers** for sandbox testing . **Best for**: enterprise developers wanting comprehensive API exploration and version management.

- **[Square Developer](https://developer.squareup.com/)**  
  **Sandbox environment** free of charge with unlimited API calls; up to **10 Sandbox test accounts** in addition to the default account . **Sandbox Square Dashboard** lets you see API results from the seller's perspective; **OAuth test account authorizations** let you test permission scopes without implementing OAuth flow . **Best for**: developers wanting a free, unrestricted sandbox with seller-perspective visibility.

- **[Braintree SDK](https://github.com/braintree/braintree_ios)**  
  Open-source iOS SDK (and Android/web equivalents) accepting cards, alternative payments, and streamlined UI . **Swift Package Manager** primary (CocoaPods deprecated at v7.13.1); requires iOS 15.0+, Xcode 16.2+, Swift 5.10+ . **Payment Buttons**: draw and render PayPal and Venmo buttons with discrete parameters; SDK handles loading/disable state and brand guidelines . **Best for**: mobile developers wanting native payment UI with PayPal/Venmo integration.

- **[Plaid](https://plaid.com/)**  
  **Sandbox Studio** (no-code Dashboard tool) for exploring products without writing code or handling API secrets . **Test users** (pre-populated and custom), **Sandbox Profiles** for returning-user flows, **API explorer** with live Sandbox calls and cURL copy, and **guided multi-step scenarios** . **Best for**: developers wanting to test bank account linking and data aggregation without writing integration code.

- **[Dwolla CLI](https://developers.dwolla.com/)**  
  Official CLI in public beta for exploring the Dwolla API, seeding sandbox data, and automating webhook workflows from terminal and AI coding agents . **Output formats**: pretty, JSON, YAML, table, and **TOON** (token-efficient for AI agents) . **Built-in workflows**: `send-money`, `receive-money`, `me-to-me`, `facilitate-payment`, `onboard-*`, and `seed-sandbox` . **Webhook listening** via public tunnel with signature verification and automatic subscription cleanup . **Safety**: refuses mutating commands against production credentials . **Best for**: developers and AI agents wanting terminal-driven ACH and payment API exploration.

- **[Marqeta](https://www.marqeta.com/)**  
  **Core API** (RESTful) for card program management with webhooks for real-time events; **DiVA API** for programmatic access to production data . **Public sandbox** (single-user, for evaluation), **Private Sandbox** (multi-user, for integration validation), **Production** (live, card network integrated) . **UX Toolkit** injects iframes for PAN/expiry/CVV2 so servers don't handle card data . **Commando Mode** handles JIT Funding failures with defined business rules and stored unsent webhooks . **Best for**: developers building card issuing programs needing sandbox-to-production lifecycle and PCI-compliant UI components.

- **[Checkout.com API](https://api-reference.checkout.com/)**  
  **Unique base URLs per environment** derived from your `client_id` prefix (e.g., `https://vkuhvk4v.api.checkout.com`) . **Authentication**: Secret API keys (`sk_sbox_...` for sandbox, `sk_...` for production) or **OAuth 2.0** access tokens with expiry . JSON request/response, standard HTTP codes. **Best for**: enterprise developers wanting OAuth-based authentication and environment-isolated endpoints.

- **[Mollie](https://docs.mollie.com/)**  
  **Advanced access tokens** with scoped permissions (`test mode`, `live mode`, or both); **request signing** for certain Business Account scopes . **Business Account APIs** for treasury/ERP integration—onboarding, account info, draft transfers, payee verification (some capabilities app-only) . **Best for**: European developers wanting scoped API access with request signing for sensitive operations.

- **[RazorpayX](https://razorpay.com/docs/)**  
  **Test Mode** (no KYC, dummy data, keys `rzp_test_...`) and **Live Mode** (KYC required, keys `rzp_live_...`) . **API key generation** restricted to Owner and Admin roles; Key Secret visible only at generation time . **Team Management** for role-based dashboard access; **Webhooks** configured via Developer Controls . **Best for**: developers in India and Southeast Asia wanting test/live mode separation and role-based key management.

## Open-Source GitHub Projects

- **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)**  
  Open-source payments platform (Rust-based) from Juspay, processing **300M+ daily transactions** and **$1T annualized TPV** . **Two offerings**: **Payments Suite** (end-to-end orchestration with checkout, dynamic routing, retries, redundancy) and **Payment Modules** (intelligent routing, vault, reconciliation, cost observability, smart retries, APM widgets) . **Architecture**: strongly typed Rust, horizontally scalable to **~10K TPS**, works with external or in-house vault, integrates with connectors beyond PSPs . **Observability**: business/tech metrics, point debugging, custom alert pipelines, remote monitoring for self-hosted merchants . **Best for**: teams wanting enterprise-grade payment orchestration without vendor lock-in.

- **[Mojaloop](https://github.com/mojaloop)**  
  Open-source **instant payments software** for inclusive instant payment systems (IIPS) . **Core functions**: alias resolution, clearing, settlement orchestration . **Hub** processes payments 24/7, validates liquidity and net debit caps, updates participant positions in real time . **Indirect participation model** extends access to MFIs and non-bank entities not eligible for national RTGS . **Overlay services**: Account Lookup Service, Merchant Payments module with QR codes, ISO 8583 integration for ATMs . **Best for**: central banks, scheme operators, and fintechs building interoperable instant payment networks.

- **[gopay](https://pkg.go.dev/module/gopay)**  
  Go-based **flexible, modular payment processing system** supporting fiat and cryptocurrency transactions . **Components**: Payment, Transaction, PaymentIdentity (for splitting fees or platform intermediaries), TransactionType, PaymentStatus, PaymentType . **Design advantages**: seamless audit trail (transaction captures real-money movement with links to Payment), extensibility via Transaction Meta, custom workflow support . **License**: GPL3 . **Best for**: Go developers wanting a payment domain model with identity-linked transactions and fiat/crypto modes.

- **[openupi](https://pypi.org/project/openupi/)**  
  Python **server SDK for OpenUPI merchant gateway** (standard library only) . **Features**: `create_order` with idempotency (same order id and amount returns same order), **webhook verification** via `verify_webhook`, `get_order` for confirmation . **Important**: webhook signature proves sender, not money arrival—confirm with `get_order` before shipping . **Note**: OpenUPI is a **demo network** with demo banks and no real money . **Best for**: Python developers wanting a minimal, dependency-free UPI gateway SDK for demos and learning.

### Additional Strong Open-Source Options

- **Braintree SDKs** — Open-source mobile/web SDKs (the client libraries are open-source; the gateway itself is proprietary) .
- **Plaid Postman collection** — Available for API explorer-style functionality in Postman or Bruno instead of Sandbox Studio .

**Frameworks for building custom systems**: For **enterprise-grade payment orchestration**, **Hyperswitch** is the most complete open-source platform—Rust-based, ~10K TPS, modular vault/routing/reconciliation . For **instant payment scheme infrastructure**, **Mojaloop** provides clearing, settlement, and alias resolution for financial inclusion . For **Go-based payment domain modeling**, **gopay** demonstrates identity-linked transactions with fiat/crypto modes . For **minimal UPI SDK**, **openupi** provides a dependency-free Python server SDK . **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity and acquiring.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Developer tools vs. payment platforms are distinct**: Stripe Developer Tools, Adyen Developer Portal, and Square Developer are **proprietary tooling around proprietary APIs**—you cannot self-host Stripe's payment processing. **Hyperswitch**, **Mojaloop**, **gopay**, and **openupi** are **open-source software** you can deploy and modify .
- **SDKs are often open-source; gateways are not**: Braintree's iOS SDK is open-source , but the Braintree gateway is proprietary. Open-source client libraries do not imply open-source payment processing.
- **OpenUPI is a demo network**: It has demo banks and no real money . Do not deploy it for production payments.
- **Hyperswitch is maintained by Juspay engineers**: Only Juspay engineers push to the repo; merchants contribute feature ideas and enhancements . This is a vendor-led open-source model—evaluate governance and roadmap control against your needs.
- **Mojaloop targets scheme operators**: It is designed for central banks and instant payment scheme operators, not merchants wanting a simple checkout integration . Evaluate scope against your role.

---

**Made for payment engineers, platform architects, and developers evaluating payment developer tooling and open-source payment infrastructure.**  
Let's be honest about the gap between proprietary developer tooling and self-hosted payment platforms.
