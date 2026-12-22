# 10-Second Checkout Link Drop-In Guide (Creem.io / Payoneer)

The landing page (`docs/index.html`) already works immediately via structured `mailto:lashvkb@gmail.com` booking links so zero leads are lost.

To switch the `$299` and `$499` buttons to instant one-click card checkout via **Creem.io** (3.9% + $0.40, direct Alipay withdrawal):

1. Create 2 one-time products in Creem.io:
   - **Core Async Audit (24h HTML Report)** — `$299 USD`
   - **Audit + Merge-Ready Fix Pack (48h)** — `$499 USD`
2. Open `docs/index.html` and scroll to the bottom `<script>` block:
   ```js
   const CHECKOUT_CONFIG = {
     core: "https://www.creem.io/payment/prod_YOUR_299_ID",
     fixpack: "https://www.creem.io/payment/prod_YOUR_499_ID"
   };
   ```
3. Commit and push to `main` — GitHub Pages auto-updates within ~30 seconds.
