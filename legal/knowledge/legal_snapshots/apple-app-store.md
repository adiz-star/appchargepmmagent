# Snapshot — Apple App Store Review Guidelines

**source:** Apple App Store Review Guidelines
**url:** https://developer.apple.com/app-store/review/guidelines/

**last_fetched:** 2026-03-25
**content_hash:** iap-rules-3.1-external-link-entitlements-subscriptions-nfts-crypto
**version:**
**effective_date:**

---

## snapshot

## 3.1 Payments — In-App Purchase Rules

### 3.1.1 In-App Purchase

Core Requirement: Must use in-app purchase to unlock features or functionality within your app, including:
- Subscriptions
- In-game currencies
- Game levels
- Access to premium content
- Full version unlocks

Prohibited Alternatives: Apps may not use their own mechanisms to unlock content or functionality, such as license keys, augmented reality markers, QR codes, cryptocurrencies and cryptocurrency wallets.

Consumable/Currency Rules:
- Credits or in-game currencies purchased via IAP may not expire
- Must provide a restore mechanism for any restorable in-app purchases
- Gifting of IAP items permitted; refunds only to original purchaser, no exchanges

Disclosure Requirements:
- Loot boxes or other mechanisms providing randomized virtual items for purchase must disclose the odds of receiving each type of item prior to purchase
- Digital gift cards, certificates, vouchers, and coupons redeemable for digital goods or services can only be sold using in-app purchase

Free Trials:
- Non-subscription apps may offer a free time-based trial period via Non-Consumable IAP at Price Tier 0
- Naming convention: "XX-day Trial"
- Must clearly identify: duration, content access loss, downstream charges

NFTs: Apps may use in-app purchase to sell and offer services related to non-fungible tokens (NFTs), such as minting, listing, and transferring.

### 3.1.1(a) Link to Other Purchase Methods

External Purchase Link Entitlements: Developers may apply for entitlements to provide a link in their app to a website they own or maintain responsibility for to purchase digital content or services. These entitlements are not required for developers to include buttons, external links, or calls to action in US storefront apps.

StoreKit External Purchase Link Entitlements: Apps in specific regions may offer in-app purchases and use a StoreKit External Purchase Link Entitlement to include a link to the developer's website informing users of other purchasing methods.

Music Streaming Services Entitlements: Music streaming apps in specific regions can use Music Streaming Services Entitlements to include a link (buy button) to the developer's website for other purchasing methods.

Violation: Misleading marketing practices, scams, or fraud result in app removal and developer expulsion.

### 3.1.2 Subscriptions

Apps may offer auto-renewable in-app purchase subscriptions regardless of category. Subscription period must last at least seven days and be available across all the user's devices.

- Subscriptions may include consumable credits, gems, in-game currencies, and discounted consumable goods
- Auto-renewable subscriptions may offer free trial periods via App Store Connect
- Price transparency required before subscription
- When changing to subscription-based model, don't remove primary functionality existing users already paid for

### 3.1.3 Other Purchase Methods

Apps in specific categories may use purchase methods other than in-app purchase, but cannot encourage users to use alternative methods within the app (except US storefront apps and as specified in 3.1.1(a) and 3.1.3(a)).

Permitted categories: Reader apps, Multiplatform services, Enterprise services, Person-to-person services, Goods and services consumed outside the app, Free standalone companion apps, Advertising management apps.

### 2.3.2 In-App Purchase Disclosure

Screenshots and previews must clearly indicate if featured items require additional purchases. Display Name, Screenshot, and Description must be appropriate for a public audience.

### 4.10 Monetizing Built-In Capabilities

Prohibited: Monetizing Apple hardware/OS capabilities (push notifications, camera, gyroscope) or Apple services (Apple Music, iCloud storage, Screen Time).
