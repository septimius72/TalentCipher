# TALENT_CIPHER // High-Signal Technical & Executive Recruiting

A single-file, zero-build-step landing page for **TalentCipher**—an executive and technical recruiting firm connecting Series A–C engineering leadership with the top 1% of Staff+ Individual Contributors across AI/ML, Distributed Infrastructure, and Security.

Built with **HTML5**, **Tailwind CSS (CDN)**, and dependency-free **Vanilla JavaScript**. Open locally in any browser or deploy directly to GitHub Pages, Netlify, or Vercel with zero backend or build pipeline required.

---

## Key Features

* **Dual-Funnel Persona Toggle:** Dynamically switches the hero copy, telemetry proof strip, interactive calculators, closing CTA, and intake modal between **Hiring Leaders (Founders / VPEs)** and **Staff+ Engineers (L6–L8)**.
* **Unified Light & Dark Mode:** Defaults to a crisp off-white (`#FAFAFA`) grid with a navbar theme toggle persisted via `localStorage`. Automatically swaps light/dark logos and browser favicons.
* **Ambient Moving Background:** Lightweight CSS-animated cryptographic grid with sweeping emerald/teal radar beams (automatically respects `prefers-reduced-motion`).
* **Command Palette (`Cmd+K` / `Ctrl+K`):** Linear-style keyboard navigation overlay to jump straight to any calculator, decrypt case studies, or toggle themes.
* **Hiring Funnel Leak Simulator:** Interactive 5-stage pipeline comparing *Standard Agency + LeetCode* attrition against the *TalentCipher Protocol*.
* **Click-to-Decrypt Dossiers:** Anonymized placement case studies featuring clickable `[ENCRYPTED]` compensation and fee-savings badges with cryptographic decode animations.
* **One-Click Copy Ledger Summaries:** Every interactive calculator includes a **Copy Ledger Summary** button that copies a formatted breakdown to the clipboard for Slack or email.
* **Frictionless Intake Modal:** Persona-aware conversion modal with client-side validation and an encrypted reference ID confirmation state.

---

## Interactive Leverage Suite (8 Live Ledgers)

### For Hiring Leaders (Founders & VPEs)
1. **19% vs. 25% Agency Savings Calculator:** Models direct recruiting fee savings (`$100k–$550k` avg base in `$5k` increments, 1–10 hires), engineering screening hours saved, and spring-animated cost comparison bars.
2. **Bad-Hire Blast Radius:** Calculates total sunk mis-hire cost (comp + severance, lost agency fee, team drag, and roadmap slip) by role level (`L6–L8`), months before exit, and team size vs. TalentCipher's `96.8%` 18-month retention benchmark.
3. **Interview Loop Grader:** Toggleable audit of common hiring bottlenecks (LeetCode trivia, 5+ rounds, hidden comp, unpaid take-homes) outputting a live **Staff+ Drop-Off Probability %** gauge and rewritten loop blueprint.
4. **Open-Seat Burn Diagnostic:** Exposes structural hiring myths and estimates monthly/90-day seat burn based on target role, company stage, and current bottleneck.

### For Staff+ Engineers (AI / Infra / Security)
1. **2026 Comp Band Decryptor:** Reveals Base, Annualized Equity, and Sign-On ranges across Domain, Level (`L6–L8`), and Company Stage, plus two immediate negotiation leverage points.
2. **Competing Offer & Equity Waterfall:** 4-year total comp comparison between Public Big Tech RSUs and Series B/C Startup Options across Bear (`0.35x`), Base (`1.2x`), and Bull (`3.0x`) exit scenarios.
3. **Equity Dilution & Tax Ledger:** Models paper grant value, future funding round dilution, exit multiples, estimated tax bite, AMT risk flags, and 10-year exercise window value.
4. **Time-to-Ship Velocity:** Quantifies Year-1 earnings captured and extra sprints shipped by closing in 21 days via backchannel mandates vs. 114 days via cold ATS loops.

---

## File Structure

Place the following local image and icon assets in the same root directory as `index.html` so dynamic Light/Dark theme swapping works out of the box:

```text
.
├── index.html                  # Complete self-contained application
├── logo-circular-light.png     # Navbar & footer logo (Light Mode)
├── logo-circular-dark.png      # Navbar & footer logo (Dark Mode)
├── favicon-light.ico           # Browser tab favicon (Light Mode)
├── favicon-dark.ico            # Browser tab favicon (Dark Mode)
└── README.md                   # Project documentation
