
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

Case A: Google
Case B: Netflix

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

---

## 2) Case A — Data‑centre operator: Google

### 2.1 What they report (energy, carbon by scope, water)
According to Google Environment Report 2026:
1. Electricity consumption increased by 37% in 2025.
2. Scope 1 emissions. 86,100 tonnes of CO₂e. 
3. Scope 2 (market-based): approximately 2.8 million tonnes of CO₂e. 
4. Scope 3 emissions (ambition-based) increased by 25%.
5. Google singed agreements for over 12 GW of clean energy capacity.

### 2.2 LB vs MB in practice (2–4 sentences)
Google Cloud Carbon Footprint reporting methodology 2026 shows that location-based emissions depend on the local electricity grid. Market-based emissions consider energy purchasing agreements and renewable energy certificates. LB helps engineers choose cleaner locations and operating times. Google Cloud's Carbon Footprint tool provides both measurements. 

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Data centers in cleaner energy regions may increase latency if they are far from users (Google 2026 Environmental report and Google Cloud Carbon Footprint reporting methodology 2026). Water-based cooling reduces electricity demand but increases water consumption. Air colling saves water but may require more electricity. Hot weather can increase cooling requirements and water demand. 

## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
Google: Publish regional carbon emissions, water usage effectiveness and peak-day water consumption through a public dashboard. This would support better engineering decisions and reduce environmental risks.
Netflix: Schedule video encoding and data processing when cleaner energy is available to reduce emissions without affecting streaming quality.

---

## References (numbered list with links)
Google (2026) Environmental Report. Available at: https://sustainability.google/files/1699a2e19277e478b38a659f00cb38398a836e8c/download-1699a2e1.pdf (Accessed: 11 December 2026).
Google Cloud (2026) Carbon Footprint reporting methodology. Available at: https://docs.cloud.google.com/carbon-footprint/docs/methodology (Accessed: 11 December 2026).
Netflix (2025) Environmental, Social & Governance report. Available at: https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf (Accessed: 11 December 2026).
