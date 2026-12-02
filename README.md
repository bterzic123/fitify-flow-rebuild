# Growth Audit — Fitify

**Live:** https://bterzic123.github.io/fitify-flow-rebuild/
**Prototype directly:** https://bterzic123.github.io/fitify-flow-rebuild/?view=proto

Fitify’s quiz learns 51 things about every new user. The paywall uses none of them. This audit rebuilds the screens between “Your plan is ready!” and the price, in Fitify’s own design and at Fitify’s published prices. There are three phones, one for each ad channel: Meta, AdMob and an Apple Ads search for “kettlebell”.

## The five ideas

| # | Idea | Screen | Expected effect |
| :-- | :-- | :-- | :-- |
| 1 | Move Sign Up to after the purchase | Your plan is ready! | CR +8% · ARPU +17% |
| 2 | Name their goal in the paywall headline | Paywall | CR +15–20% |
| 3 | Ask for reminders and Apple Health inside the app | My Plan | CR +10–15% |
| 4 | Make the loader read their answers back | Loader | CR +10–15% |
| 5 | Put the plans next to your reviews | Paywall | CR +10–15% |

Impact ranges are Adapty’s expected effect from teardowns and A/B tests across subscription apps, not measured lift for Fitify.

## Grounding

Screens and copy come from the Fitify iOS onboarding as recorded. Ratings, downloads and the $14.99 / $34.99 / $69.99 plans come from the US App Store listing (2 December 2026). The store lists no trial, so the prototype shows none. Review quotes, “20 million”, “87% success rate”, 4.8 ★ and 150.000+ reviews come from Fitify’s own in-app screens. Ads and Apple Ads share of voice come from Atlas (AppMagic data).

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Prepared by Adapty. Book a demo: https://calendly.com/d/cty4-37z-zqj
