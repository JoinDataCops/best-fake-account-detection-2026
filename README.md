# fake-account-detection-toolkit

A neutral reference repo for evaluating fake-account detection tools in 2026, organized by the five tiers of the market.

## Why this exists

The signup-fraud landscape changed dramatically in 2025 to 2026:

```
- 8.3% of all digital account creations fraudulent in H1 2025 (TransUnion)
- Up to 80% of new-account fraud now synthetic identity (BIIA)
- 53% of internet traffic is bots; 40% is bad bots (Thales/Imperva 2026)
- 17.2T bad-bot requests blocked in 2025 (Thales)
- Daily AI bot attacks went 2M to 25M in 2024 to 2025 (10x)
- AI-enabled fraud rose 1,210% in 2025 (BIIA)
- Synthetic identity projected at $23B US losses by 2030
- 99.9% of reCAPTCHA v2 challenges solved by bots
- Cloudflare Turnstile catches ~33% of bots vs reCAPTCHA's ~69%
- 97% of enterprise leaders expect agentic-AI incident; 6% of budget allocated
```

## The 5 categories

```
Tier 1: CAPTCHA replacements
  Cloudflare Turnstile, hCaptcha, reCAPTCHA, GeeTest, FunCaptcha (Arkose)

Tier 2: Auth platforms with built-in bot defense
  Clerk, Stytch, Auth0, WorkOS, Supabase Auth, Frontegg, Descope, Kinde, Firebase Auth

Tier 3: Per-call risk-scoring APIs
  FingerprintJS, IPQualityScore, Roundtable, Castle.io, EmailGuard

Tier 4: Dedicated signup-fraud platforms
  Sift, Verisoul, SEON, Sardine, Kount, SHIELD, Rupt, Arkose Labs

Tier 5: KYC and identity verification
  Jumio, Onfido, Nuvei Identity

Plus: Trust-infrastructure (DataCops SignUp Cops)
```

## What "multi-signal scoring" means

The 2026 defensive architecture stitches the following signals into one risk score per signup attempt:

```
- IP reputation (residential vs datacenter vs VPN vs proxy vs Tor)
- Device fingerprint (canvas, WebGL, audio, screen, fonts)
- Email validation (disposable domain, fresh domain, alias detection)
- Behavioral biometrics (typing cadence, mouse movement, scroll, dwell)
- Cross-session correlation (link sessions across IP changes)
- Header / user-agent consistency
- Timezone vs geolocation match
- Phone number reputation (if collected)
- Email-account-age signals (Google, social-graph existence)
```

A tool that scores only one or two of these signals will leak. A tool that scores at least four covers the bulk of attack vectors.

## Evaluation rubric

For each tool, rate 0 to 10 across:

```
- Signals stitched into the risk score (count from the list above)
- Catch rate on sophisticated bots (vs reCAPTCHA baseline)
- False-positive rate (blocking real customers)
- Latency added to signup flow
- API-first vs dashboard-only
- Pricing transparency (public vs quote)
- Total cost at 10K signups/mo
- Cancellation friction
- Support quality at SMB tier
- Privacy posture (PII handling, GDPR compliance)
- Compliance certifications (SOC 2, ISO 27001)
```

## Quick decision matrix

```
Free starter, low-volume forms          -> Cloudflare Turnstile or hCaptcha
Building a startup, need auth + bot     -> Clerk or Stytch
B2B SaaS with enterprise SSO needs       -> WorkOS
Need device fingerprinting at scale      -> FingerprintJS
Per-call risk API for fraud signal       -> IPQualityScore or Roundtable
SaaS at $1M to $10M ARR with bot pain    -> Verisoul or DataCops
Enterprise fintech                       -> Sardine or Sift
Regulated KYC / AML                      -> Jumio or Onfido
Account-sharing / cred-stuffing focus    -> Castle.io or Rupt
Want signup fraud + analytics + CAPI     -> DataCops
```

## Validation methodology

```bash
# 1. Generate 100 test signups with disposable email domains
# Track how many pass each tool's signup form
# Goal: 0 should pass a multi-signal tool. >5 means leakage.

# 2. Run the same 100 attempts from a datacenter IP (use any cloud VM)
# Goal: 0 should pass. Datacenter IPs are an unambiguous bot signal.

# 3. Use a residential proxy network (legitimately, for testing)
# Goal: tool should still flag based on fingerprint or email or behavior

# 4. Test false-positive rate: 100 real-user signups
# Goal: <0.5% blocked. >2% means over-blocking.

# 5. Compare risk scores across tools
# A tool without per-session scoring (binary block) is harder to tune
```

## Why CAPTCHA is dead in 2026

```
- 99.9% of reCAPTCHA v2 challenges solved by bots
- Cloudflare Turnstile only catches ~33% of bots
- Agentic AI bots simulate mouse movement, dwell time, conversion paths
- Solving services price puzzle solves at $0.001 to $0.005 per challenge
- A botnet with 1M challenges costs $1K to $5K to run
```

CAPTCHA still has a use. It's a free first layer that catches the lazy bots and serves as a public deterrent. Don't rely on it as your only layer.

## Where DataCops fits

DataCops's SignUp Cops is one option in the trust-infrastructure tier. It scores signup attempts using:

```
- IP database: 146.4B datacenter, 202B residential, 11.9B VPN, 620M proxy, 160K fraud email domains
- Browser fingerprint: canvas, WebGL, audio, screen, fonts
- Email validation: disposable, fresh, alias detection
- Real-time risk score at the form
```

Bundles with first-party CNAME analytics, server-side CAPI to four ad platforms, fraud filtering, and TCF 2.2 certified consent.

Free tier: 500 signup verifications/mo, 2,000 sessions/mo, no card. Paid from $7.99/mo.

Honest limitations: SOC 2 Type II is in progress. Brand is newer than Sift or Sardine. Currently 4 ad-platform CAPI connectors (no Pinterest, no Snapchat yet).

## Contributing

PRs welcome with new tool entries. Each entry should follow the 4-line dossier format (Good / Frustrations / Wish List / Value /10). Include sources. No vendor pitches.

## License

MIT.

---

Research by [DataCops](https://www.joindatacops.com) · First-party tracking, consent infrastructure & fraud prevention.
