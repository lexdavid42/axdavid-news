---
title: "Chrome will distrust P‑256 TLS certificates — fix your site"
description: "Chrome will stop trusting some TLS certificates that use the P‑256 elliptic‑curve algorithm, which could make affected sites show security errors."
date: 2026-12-05T14:04:07.962Z
image: /images/chrome-will-distrust-p256-tls-certificates-fix-your-site-1205.jpg
imageAlt: "Chrome will distrust P‑256 TLS certificates — fix your site"
source: "The420 Staff"
sourceUrl: "https://the420.in/google-chrome-cryptography-security-warning/"
---

**TL;DR:** Chrome will stop trusting some TLS certificates that use the P‑256 elliptic‑curve algorithm, which could make affected sites show security errors.

**Why it matters:** Visitors may see “not secure” warnings or get blocked from sites that still use P‑256 certificates. That can kill sales, harm client trust, and break integrations that rely on HTTPS.

**What to do:**
- Check your site and APIs now to see if your certificate uses the P‑256 curve.
- Ask your hosting provider, CDN, or certificate issuer to reissue certificates with a supported algorithm or curve.
- Optional: test user flows in the latest Chrome builds and update uptime/SSL monitoring.

Source: [The420 Staff](https://the420.in/google-chrome-cryptography-security-warning/)
