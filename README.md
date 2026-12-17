<p align="center">
  <img src="assets/banner.svg" alt="Awesome Payment Developer Tools" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome-Payment-Developer-Tools 💳

## Top Payment Developer Tools Ecosystem 🏆


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on SDKs, Sandbox Environments & Self-Hosted Payment Infrastructure*  

**Last updated: March 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Payment Developer Tools**. These tools help developers integrate payments faster—providing SDKs, sandbox environments, CLI utilities, API explorers, and self-hosted platforms that expose payment capabilities through code rather than dashboards.

**Examples** include Stripe Developer Tools, Adyen Developer Portal, Square Developer, Braintree SDK, Plaid, Dwolla, Marqeta, Checkout.com, Mollie, RazorpayX, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the orchestration and infrastructure layer**, though the SDKs and developer portals from major PSPs are typically open-source client libraries rather than self-hosted platforms. **Hyperswitch** is the standout—a fully open-source payments platform from Juspay with enterprise-grade orchestration, modular vault, routing, and reconciliation . **Mojaloop** provides open-source instant payments infrastructure for inclusive payment schemes . **gopay** and **openupi** demonstrate Go and Python payment SDK patterns. The gap versus SaaS is **card network connectivity**—no open-source project is a registered acquirer, and PSP developer tools like Stripe's CLI and MCP server are proprietary tooling around proprietary APIs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Sector Overview & Market Dynamics 📊

The **Payment Developer Tools** sector sits within the broader **$2.2T+ global payments industry** (2024). The **developer tooling sub-segment** is estimated at **$15-25B** annually, growing at 20%+ CAGR driven by embedded finance, API-first architectures, and AI-assisted integration. The market is **moderately concentrated** at the enterprise tier (Stripe, Adyen, Checkout.com dominate Fortune 500 integrations) but **highly fragmented** in the SMB/mid-market where Square, Braintree, Mollie, RazorpayX, and regional players compete. Open-source orchestration (Hyperswitch) and instant payment infrastructure (Mojaloop) represent emerging disruption vectors challenging the "winner-take-most" dynamic of proprietary platforms.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Support](#support)
- [Disclaimer](#disclaimer)

---

## SaaS/Hosted Platforms 🏢

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) |
|----------|-------------|-------------------------|---------------------------|----------------------------------|
| **[Stripe Developer Tools](https://docs.stripe.com/)** | The most comprehensive developer toolchain in payments: **Stripe CLI** for local testing and sandbox creation (`stripe sandbox create`), **server-side SDKs** for every major language, **sample projects**, **API upgrades** tracking, and **Stripe MCP server + agent skills** for AI-assisted integration. **LLM-optimized documentation**: Stripe explicitly instructs AI agents to use PaymentIntents (never Charges), Payment Element (never Card Element), and dynamic payment methods. **Best for**: developers wanting the broadest tooling ecosystem and AI-agent-ready documentation. | **2.9% + $0.30** per successful card charge (US); custom volume discounts >$80K/mo; **Stripe Billing**: 0.5% on recurring; **Radar**: $0.05/screened txn | **Free forever**: Unlimited test mode with full API access, unlimited sandbox accounts, Stripe CLI local testing. **No production free tier** — pay-as-you-go from first live transaction. | **$65B valuation** (2024 Series I); **$14B+ ARR** (2024) |
| **[Adyen Developer Portal](https://docs.adyen.com/)** | **API Explorer** for interactive API reference, **server-side libraries** for every major language, **Postman collections** for all APIs, **API Diff Tool** for version comparison, **API Logs** for debugging past requests, and **test card numbers** for sandbox testing. **Best for**: enterprise developers wanting comprehensive API exploration and version management. | **Interchange++ pricing**: ~€0.10 + scheme fees per txn (EU); **$0.12 + interchange** (US); **Monthly minimums** from **€100/mo**; custom enterprise contracts | **Free trial**: 30 days full sandbox access with test credentials; **No forever free tier** for production — minimum €100/mo commit after trial. | **€12.5B+ revenue** (2023); **~€45B market cap** (Euronext: ADYEN) |
| **[Checkout.com API](https://api-reference.checkout.com/)** | **Unique base URLs per environment** derived from your `client_id` prefix (e.g., `https://vkuhvk4v.api.checkout.com`). **Authentication**: Secret API keys (`sk_sbox_...` for sandbox, `sk_...` for production) or **OAuth 2.0** access tokens with expiry. JSON request/response, standard HTTP codes. **Best for**: enterprise developers wanting OAuth-based authentication and environment-isolated endpoints. | **Interchange++**: ~1.2% + $0.25 (US cards); **€0.05 + 0.35%** (EU cards); **Custom pricing** for >$5M/mo volume; **No public standard pricing** | **Free trial**: 30 days sandbox with full feature parity; **No forever free tier** — requires signed contract and minimum volume commit after trial. | **$40B valuation** (2021 Series D); **~$1B+ ARR** (est. 2023) |
| **[Marqeta](https://www.marqeta.com/)** | **Core API** (RESTful) for card program management with webhooks for real-time events; **DiVA API** for programmatic access to production data. **Public sandbox** (single-user, for evaluation), **Private Sandbox** (multi-user, for integration validation), **Production** (live, card network integrated). **UX Toolkit** injects iframes for PAN/expiry/CVV2 so servers don't handle card data. **Commando Mode** handles JIT Funding failures with defined business rules and stored unsent webhooks. **Best for**: developers building card issuing programs needing sandbox-to-production lifecycle and PCI-compliant UI components. | **Custom quote only**: typically **$0.02-$0.05 per transaction** + **$500-$2,000/mo platform fee**; volume discounts at scale | **Free tier**: **Public sandbox** (single user, unlimited API calls, no card network connectivity); **Private Sandbox**: 90-day trial with multi-user access; **No production free tier**. | **$2.5B valuation** (2024); **~$500M+ ARR** (est. 2023) |
| **[Square Developer](https://developer.squareup.com/)** | **Sandbox environment** free of charge with unlimited API calls; up to **10 Sandbox test accounts** in addition to the default account. **Sandbox Square Dashboard** lets you see API results from the seller's perspective; **OAuth test account authorizations** let you test permission scopes without implementing OAuth flow. **Best for**: developers wanting a free, unrestricted sandbox with seller-perspective visibility. | **2.6% + $0.10** per in-person transaction; **2.9% + $0.30** online; **Square Online**: free plan + 2.9% + $0.30; **Invoices**: 2.9% + $0.30; **Terminal**: $299 hardware | **Free forever**: **Unlimited sandbox** (10 test accounts, unlimited API calls, full Dashboard access); **Production**: no monthly fee, pay-per-transaction only. | **$45B market cap** (NYSE: SQ); **$6.5B+ revenue** (2023 Block Inc.) |
| **[Plaid](https://plaid.com/)** | **Sandbox Studio** (no-code Dashboard tool) for exploring products without writing code or handling API secrets. **Test users** (pre-populated and custom), **Sandbox Profiles** for returning-user flows, **API explorer** with live Sandbox calls and cURL copy, and **guided multi-step scenarios**. **Best for**: developers wanting to test bank account linking and data aggregation without writing integration code. | **Pay-per-use**: **$0.30 per Link token create**; **$1.50 per active user/mo** (Auth, Balance, Transactions); **Assets**: $5.50/report; **Income**: $4.50/verification; **Custom enterprise** | **Free tier**: **Sandbox Studio** (unlimited test users, full product access, no code required); **Production**: **100 free Link token creates/mo**, then pay-per-use. | **$13.4B valuation** (2021 Series D); **~$1B+ ARR** (est. 2023) |
| **[Braintree SDK](https://github.com/braintree/braintree_ios)** | Open-source iOS SDK (and Android/web equivalents) accepting cards, alternative payments, and streamlined UI. **Swift Package Manager** primary (CocoaPods deprecated at v7.13.1); requires iOS 15.0+, Xcode 16.2+, Swift 5.10+. **Payment Buttons**: draw and render PayPal and Venmo buttons with discrete parameters; SDK handles loading/disable state and brand guidelines. **Best for**: mobile developers wanting native payment UI with PayPal/Venmo integration. | **2.9% + $0.30** per transaction (US); **3.4% + $0.30** (international); **No monthly fee**; **Venmo**: 3.49% + $0.49; **Custom** for >$80K/mo | **Free tier**: **Sandbox** (unlimited test transactions, full feature parity); **Production**: no setup/monthly fees, pay-per-transaction only. | **Part of PayPal** (**$70B+ market cap**, NASDAQ: PYPL); **Braintree processes $200B+ TPV/yr** |
| **[Dwolla CLI](https://developers.dwolla.com/)** | Official CLI in public beta for exploring the Dwolla API, seeding sandbox data, and automating webhook workflows from terminal and AI coding agents. **Output formats**: pretty, JSON, YAML, table, and **TOON** (token-efficient for AI agents). **Built-in workflows**: `send-money`, `receive-money`, `me-to-me`, `facilitate-payment`, `onboard-*`, and `seed-sandbox`. **Webhook listening** via public tunnel with signature verification and automatic subscription cleanup. **Safety**: refuses mutating commands against production credentials. **Best for**: developers and AI agents wanting terminal-driven ACH and payment API exploration. | **Scale plan**: **$250/mo** + **$0.25 per ACH transaction**; **Enterprise**: custom; **White-label**: custom | **Free tier**: **Sandbox** (unlimited test transactions, full API access, webhook simulator); **Production**: **No free tier** — minimum $250/mo Scale plan. | **$200M+ valuation** (2021 Series C); **~$50M+ ARR** (est. 2023) |
| **[Mollie](https://docs.mollie.com/)** | **Advanced access tokens** with scoped permissions (`test mode`, `live mode`, or both); **request signing** for certain Business Account scopes. **Business Account APIs** for treasury/ERP integration—onboarding, account info, draft transfers, payee verification (some capabilities app-only). **Best for**: European developers wanting scoped API access with request signing for sensitive operations. | **EU cards**: **1.8% + €0.25**; **iDEAL**: **€0.29**; **Bancontact**: **1.8% + €0.25**; **SEPA Direct Debit**: **€0.25**; **No monthly fee**; **Custom** for >€100K/mo | **Free tier**: **Test mode** (unlimited test transactions, all payment methods); **Production**: no monthly fee, pay-per-transaction only. | **€800M+ valuation** (2022); **~€200M+ revenue** (est. 2023) |
| **[RazorpayX](https://razorpay.com/docs/)** | **Test Mode** (no KYC, dummy data, keys `rzp_test_...`) and **Live Mode** (KYC required, keys `rzp_live_...`). **API key generation** restricted to Owner and Admin roles; Key Secret visible only at generation time. **Team Management** for role-based dashboard access; **Webhooks** configured via Developer Controls. **Best for**: developers in India and Southeast Asia wanting test/live mode separation and role-based key management. | **Domestic cards**: **2% + GST**; **Intl cards**: **3% + GST**; **UPI**: **0%** (up to ₹2,000), then **0.5%**; **Netbanking**: **1.5%**; **No monthly fee**; **Custom** for high volume | **Free tier**: **Test Mode** (unlimited dummy transactions, no KYC); **Production**: no setup fee, pay-per-transaction; **First ₹50,000/mo free** on payment gateway fees (promo). | **$7.5B valuation** (2022 Series F); **~$500M+ ARR** (est. 2023) |

---

## Open-Source GitHub Projects 🔓

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Hyperswitch (Juspay)](https://github.com/juspay/hyperswitch)** | [![GitHub Repo stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social)](https://github.com/juspay/hyperswitch/stargazers) | Open-source payments platform (Rust-based) from Juspay, processing **300M+ daily transactions** and **$1T annualized TPV**. **Two offerings**: **Payments Suite** (end-to-end orchestration with checkout, dynamic routing, retries, redundancy) and **Payment Modules** (intelligent routing, vault, reconciliation, cost observability, smart retries, APM widgets). **Architecture**: strongly typed Rust, horizontally scalable to **~10K TPS**, works with external or in-house vault, integrates with connectors beyond PSPs. **Observability**: business/tech metrics, point debugging, custom alert pipelines, remote monitoring for self-hosted merchants. **Best for**: teams wanting enterprise-grade payment orchestration without vendor lock-in. |
| **[Mojaloop](https://github.com/mojaloop)** | [![GitHub Repo stars](https://img.shields.io/github/stars/mojaloop?style=social)](https://github.com/mojaloop/stargazers) | Open-source **instant payments software** for inclusive instant payment systems (IIPS). **Core functions**: alias resolution, clearing, settlement orchestration. **Hub** processes payments 24/7, validates liquidity and net debit caps, updates participant positions in real time. **Indirect participation model** extends access to MFIs and non-bank entities not eligible for national RTGS. **Overlay services**: Account Lookup Service, Merchant Payments module with QR codes, ISO 8583 integration for ATMs. **Best for**: central banks, scheme operators, and fintechs building interoperable instant payment networks. |
| **[Braintree SDKs](https://github.com/braintree)** | [![GitHub Repo stars](https://img.shields.io/github/stars/braintree?style=social)](https://github.com/braintree/stargazers) | Open-source mobile/web SDKs (the client libraries are open-source; the gateway itself is proprietary). |
| **[gopay](https://pkg.go.dev/module/gopay)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gopay?style=social)](https://github.com/gopay/stargazers) | Go-based **flexible, modular payment processing system** supporting fiat and cryptocurrency transactions. **Components**: Payment, Transaction, PaymentIdentity (for splitting fees or platform intermediaries), TransactionType, PaymentStatus, PaymentType. **Design advantages**: seamless audit trail (transaction captures real-money movement with links to Payment), extensibility via Transaction Meta, custom workflow support. **License**: GPL3. **Best for**: Go developers wanting a payment domain model with identity-linked transactions and fiat/crypto modes. |
| **[openupi](https://pypi.org/project/openupi/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/openupi?style=social)](https://github.com/openupi/stargazers) | Python **server SDK for OpenUPI merchant gateway** (standard library only). **Features**: `create_order` with idempotency (same order id and amount returns same order), **webhook verification** via `verify_webhook`, `get_order` for confirmation. **Important**: webhook signature proves sender, not money arrival—confirm with `get_order` before shipping. **Note**: OpenUPI is a **demo network** with demo banks and no real money. **Best for**: Python developers wanting a minimal, dependency-free UPI gateway SDK for demos and learning. |
| **[Plaid Postman Collection](https://github.com/plaid/postman-collections)** | [![GitHub Repo stars](https://img.shields.io/github/stars/plaid/postman-collections?style=social)](https://github.com/plaid/postman-collections/stargazers) | Available for API explorer-style functionality in Postman or Bruno instead of Sandbox Studio. |

### Additional Strong Open-Source Options

**Frameworks for building custom systems**: For **enterprise-grade payment orchestration**, **Hyperswitch** is the most complete open-source platform—Rust-based, ~10K TPS, modular vault/routing/reconciliation. For **instant payment scheme infrastructure**, **Mojaloop** provides clearing, settlement, and alias resolution for financial inclusion. For **Go-based payment domain modeling**, **gopay** demonstrates identity-linked transactions with fiat/crypto modes. For **minimal UPI SDK**, **openupi** provides a dependency-free Python server SDK. **No open-source project is a registered card acquirer**—card payments require a licensed PSP for network connectivity and acquiring.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Developer tools vs. payment platforms are distinct**: Stripe Developer Tools, Adyen Developer Portal, and Square Developer are **proprietary tooling around proprietary APIs**—you cannot self-host Stripe's payment processing. **Hyperswitch**, **Mojaloop**, **gopay**, and **openupi** are **open-source software** you can deploy and modify.
- **SDKs are often open-source; gateways are not**: Braintree's iOS SDK is open-source, but the Braintree gateway is proprietary. Open-source client libraries do not imply open-source payment processing.
- **OpenUPI is a demo network**: It has demo banks and no real money. Do not deploy it for production payments.
- **Hyperswitch is maintained by Juspay engineers**: Only Juspay engineers push to the repo; merchants contribute feature ideas and enhancements. This is a vendor-led open-source model—evaluate governance and roadmap control against your needs.
- **Mojaloop targets scheme operators**: It is designed for central banks and instant payment scheme operators, not merchants wanting a simple checkout integration. Evaluate scope against your role.

---

**Made for payment engineers, platform architects, and developers evaluating payment developer tooling and open-source payment infrastructure.**

Let's be honest about the gap between proprietary developer tooling and self-hosted payment platforms.

---

## Support ❤️

Thank you for checking out **Awesome Payment Developer Tools**! If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository to show your support
- 🍴 **Forking** it to create your own curated list
- 📢 **Sharing** it with fellow developers and payment engineers
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution helps maintain and expand this resource

Your support keeps this list up-to-date and useful for the payment developer community!

---

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Payment-Developer-Tools&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Payment-Developer-Tools&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Payment-Developer-Tools&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Payment-Developer-Tools&type=date&legend=top-left)
