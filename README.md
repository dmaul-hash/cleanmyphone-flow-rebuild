# Growth Audit — CleanMy®Phone

**Live:** https://dmaul-hash.github.io/cleanmyphone-flow-rebuild/
(QR in the audit opens it directly on a phone: `?open=proto`)

A clickable prototype of CleanMy®Phone's onboarding and paywall, rebuilt in
CleanMy®Phone's own design — same purple gradient, same pink clock-hand icon,
same light-blue buttons, same video/photo tiles with their real GB badges and
checkmarks. Only the sequence changed.

## The five ideas

| # | Idea | Screen | Potential outcome |
| :-- | :-- | :-- | :-- |
| 1 | Show what's clogging their phone, before the price | Library size → Scan → Free space found | CR +15–20% |
| 2 | Name the exact number in your headline | Paywall | CR +10–15% |
| 3 | Put your own proof on the paywall | Paywall | CR +10–15% |
| 4 | Move notification & tracking prompts past the paywall | Permissions | CR +10–15% |
| 5 | Give the close button a real offer, not a repeat trial | Offer on close | ARPU +10–15% |

Combined potential: **CR +25% · ARPU +20%** (Adapty's expected effect from
teardowns and A/B tests across subscription apps — not measured lift for
CleanMy®Phone).

## Grounding

Every price, rating, award and feature line comes from CleanMy®Phone's own
App Store listing (apps.apple.com/us/app/id1277110040) and MacPaw's product
page (macpaw.com/cleanmyphone):

- **4.6★, 23K ratings** — App Store listing
- **7M downloads, App of the Day, Red Dot Design Award, UX Design Awards,
  "Featured in top tech blogs"** — macpaw.com/cleanmyphone proof strip
- **IAP pricing** — CleanMyPhone: Monthly Access $7.99 (3-day trial),
  CleanMyPhone: Yearly Access $36.99 (3-day trial), Unlimited access $34.99
  (one-time, no trial) — all from the public App Store IAP list
- **Onboarding and paywall screens** — screensdesign.com capture frames of
  the live app (app video id 2380)

No invented statistics, testimonials, or discounts. The offer screen's
$34.99 lifetime price is CleanMy®Phone's own published "Unlimited access"
SKU — not a markdown off the main paywall price.

## Run locally

```bash
cd cleanmyphone-flow-rebuild
python3 -m http.server 8921
# open http://127.0.0.1:8921/index.html
```

---

*Impact ranges are Adapty's expected effect from teardowns and A/B tests
across subscription apps — not measured lift for CleanMy®Phone.*
