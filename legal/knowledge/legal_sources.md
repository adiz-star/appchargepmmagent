# Legal & IAP Regulatory Sources

Sources monitored by `/legal-check` for changes affecting mobile gaming and in-app purchases.
Run: every day at 8am. Slack channel: `#legal-alerts`.

---

## Sources

### 1. Apple App Store Review Guidelines
- **URL:** https://developer.apple.com/app-store/review/guidelines/
- **Scope:** IAP rules, digital goods policy, payment requirements
- **Fetch notes:** Page is mostly static HTML. Focus on the "Payments" and "In-App Purchase" sections for material changes. Look for version/date stamp near the top.
- **severity_default:** 🔴 Critical — Apple policy changes directly affect AppCharge's compliance obligations
- **last_checked:**

---

### 2. Google Play Policy Center — Payments
- **URL:** https://android-developers.googleblog.com/search/label/Google%20Play
- **Scope:** IAP and billing requirements, alternative payment systems, Play Store policy updates
- **Fetch notes:** Support pages are JS-rendered and return no content. Use the Android Developers Blog filtered by "Google Play" label — static and scrapeable. Filter headlines for: billing, payment, IAP, policy, Play Store rules.
- **severity_default:** 🔴 Critical — Google Play billing policy changes directly affect AppCharge's compliance obligations
- **last_checked:**

---

### 3. EU Digital Markets Act (DMA)
- **URL:** https://digital-markets-act.ec.europa.eu/index_en
- **Scope:** Platform regulation affecting app stores, IAP mandates for gatekeepers, gatekeeper enforcement actions
- **Fetch notes:** Official EC DMA homepage — static and scrapeable. Contains enforcement news, gatekeeper compliance reports, and proceedings updates. Focus on new proceedings opened, compliance decisions, and fines.
- **severity_default:** 🟡 Important — DMA enforcement actions create compliance windows AppCharge should monitor
- **last_checked:**

---

### 4. EU Digital Services Act (DSA)
- **URL:** https://digital-strategy.ec.europa.eu/en/policies/digital-services-act-package
- **Scope:** Platform obligations, transparency requirements affecting app distribution and digital services
- **Fetch notes:** Official EC DSA page — static and scrapeable. Contains enforcement news, compliance workshops, and Digital Services Coordinator updates. Focus on new enforcement actions, compliance deadlines, and platform obligations.
- **severity_default:** 🟡 Important — DSA obligations affect platform and distribution partners AppCharge relies on
- **last_checked:**

---

### 5. UK CMA — Mobile Ecosystems
- **URL:** https://www.gov.uk/cma-cases/mobile-ecosystems-market-study
- **Scope:** UK market investigation into Apple/Google, IAP and app store remedies
- **Fetch notes:** gov.uk pages are static and scrape cleanly. Note: original URL (/mobile-ecosystems) was 404 — corrected to /mobile-ecosystems-market-study. Check for new case updates, remedies, or follow-up investigation links.
- **severity_default:** 🟡 Important — CMA remedies could open or restrict alternative payment channels in the UK market
- **last_checked:**

---

### 6. FTC — Mobile and Online Commerce
- **URL:** https://techcrunch.com/tag/ftc/
- **Scope:** US consumer protection, dark patterns, subscription and IAP enforcement actions
- **Fetch notes:** ftc.gov blocks all WebFetch requests (403). Using TechCrunch FTC tag as a reliable proxy — covers all major FTC actions with dates. Filter headlines for: mobile, payments, app stores, subscriptions, IAP, deceptive practices. Ignore unrelated FTC actions (e.g. mergers in unrelated industries).
- **severity_default:** ⚪ Watch — FTC actions are US-focused and typically affect platform partners rather than AppCharge directly; upgrade to 🟡 if action directly targets subscription billing or IAP dark patterns
- **last_checked:**

---

### 7. PocketGamer Biz — Legal & Policy
- **URL:** https://www.pocketgamer.biz/news/
- **Scope:** Industry news on legal changes, App Store policy updates, IAP regulation coverage
- **Fetch notes:** News feed — look for headlines containing: regulation, law, policy, IAP, App Store, Google Play, DMA, antitrust, payment. Ignore game releases and business deals.
- **severity_default:** ⚪ Watch — industry coverage; upgrade to 🟡 if reporting on a new enforcement action or confirmed policy change
- **last_checked:**

---

### 8. Game Developer — Business & Legal
- **URL:** https://www.gamedeveloper.com/business
- **Scope:** Developer-facing coverage of legal, platform policy, and monetisation regulation
- **Fetch notes:** News feed — filter for legal/policy/regulation topics. Same filter keywords as PocketGamer above.
- **severity_default:** ⚪ Watch — industry coverage; upgrade to 🟡 if reporting on a new enforcement action or confirmed policy change
- **last_checked:**
