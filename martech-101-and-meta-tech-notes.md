# Martech Business 101 & Meta Business Agent Technical Notes

- **Master Guide:** [martech-hackathon-2026.md](martech-hackathon-2026.md)
- **Sources:**
  - *Martech Mentorship: Martech Business 101* (`business-mentorship.txt`, 15 Dec 2026, `1:08:40` — Steven Shih, President Director of 1ENGAGE & Coach Indra Alamsyah)
  - *Martech Hackathon_Kick Off & Guidebook.pdf* (Slides 13–14, 21–31 — Meta Business Agent platform & global case studies)

---

## Part 1 — Lecture Notes: *Martech Business 101* (Steven Shih, 1ENGAGE)

### 1. Speaker Context
- **Steven Shih** (President Director, 1ENGAGE): Originally from Taiwan, educated in the Philippines, 20+ years in Indonesia across IT (Accenture), fintech/e-money, insurance, Smartfren (2006), and now marketing technology at 1ENGAGE (a top-5 Meta Business Partner in Indonesia, member of Sinar Mas).

### 2. The 5-Decade Evolution of Business Communication
Steven traced how customer communication evolved—and emphasized that older channels didn't vanish; they now sit inside a connected digital loop:

| Decade | Dominant Channels | Customer Service Mode | Key Limitation / Shift |
| :--- | :--- | :--- | :--- |
| **1980s** | TV, radio, physical billboards, postal/direct mail | Telephone & postal mail | Pure one-way broadcast ("shouting"); no built-in feedback loop |
| **1990s** | Early internet, email newsletters, digital loyalty cards | Toll-free call centers & **IVR** (*"Press 1 for service..."*) | First automated menu routing; AI agents today are the faster, internet-native successor to IVR |
| **2000s** | Mobile phones, digital ads, SMS blasts | Early web live chat | One-way SMS from unknown numbers left users with no clear interactive next step |
| **2010s** | Facebook & Instagram replacing email for everyday users | Support migrates into social media | Smartphones overtake PCs across all socioeconomic tiers in Indonesia |
| **2020s (Now)** | Messaging-first & chat commerce (WhatsApp in ID/SG/IN/BR; LINE in TW/JP; Viber in PH; KakaoTalk in KR) | AI + conversational support inside chat | **80%** of CS moving to messaging; AI handles scale while preserving human escalation |

### 3. Five Structural Shifts (The Core Martech Mindset)
1. **1-to-Many Broadcast → 1-to-1 Conversation:** Move from static mass messages to tailored dialogue based on who is replying.
2. **Batch-and-Blast → Context-Targeted Engagement:** Stop blasting irrelevant offers (e.g., makeup billboards to non-buyers) hoping a tiny percentage converts.
3. **Reactive Support → Proactive Engagement:** Don't wait for an angry email/call—proactively check satisfaction, send timely updates, and resolve issues in-thread.
4. **Siloed Channels → Unified Omnichannel:** Unify WhatsApp, voice, email, Instagram, and Facebook into one customer view so agents and AI share context instead of operating in separate "water tanks."
5. **Scaling by Headcount → AI Triage + Smart Human Handoff:** Use AI to pre-filter, verify details, and collect context so live human agents never force customers to repeat themselves.

### 4. Funnel Math, Measurement & WhatsApp Economics
- **Marketing is a Measurable Science:** Even 1980s TV/billboard campaigns tried to measure ROI (Nielsen ratings, surveys). Every hackathon solution must define **quantifiable metrics**—never "build an AI chat and hope people engage."
- **Funnel Thinking:** Measure drop-off ratios from top of funnel (`impressions / QR scans / clicks`) → `active chat engagement` → `conversion`. Expect realistic drop-offs and design recovery loops.
- **Why WhatsApp Wins in Indonesia:**
  - **98% open rate on WhatsApp vs. ~20% on email** (email is increasingly treated as a documentation archive, while WhatsApp is real-time daily communication).
  - **2–3+ hours/day** smartphone screen time across generations (`Gen X` through `Gen Alpha`).
- **How to Argue ROI / Cost Efficiency (Zaki Q&A):**
  - Do **not** spend proposal space debating Meta's per-message pricing mechanics—every team competes under the same cost rules.
  - Instead, quantify **before-vs-after cost-to-serve** (e.g., reducing inbound call center/IVR traffic, manual field visits, and standalone app CAC).
- **Avoid *"Latah Aplikasi"* (App-Download Fatigue):**
  - Building and maintaining native apps carries heavy engineering, security, and install-acquisition costs. Put routine high-frequency journeys (registration/KYC, bookings, reminders, support triage) inside WhatsApp, leaving native apps for genuinely complex workflows (e.g., ride-hailing maps like Gojek/Grab).

### 5. Real 1ENGAGE Production Benchmarks in Indonesia
Use these real-world patterns when calibrating feasibility for your proposal:
- **Hospital MCU:** Verified blue-tick WhatsApp promo → interactive Q&A about medical check-up packages → in-chat appointment booking & rescheduling → `"Bicara dengan CS"` live agent handoff backed by a unified CS dashboard.
- **Decathlon Indonesia:** Verified blue-tick unified omnichannel (WhatsApp + Facebook + Instagram in one agent workspace) + internal sales/pre-sales ticketing + **WhatsApp CSAT scoring** + order tracking (`Tanya Resi`) + **real-time store stock checking**.
- **MoraRepublic / MyRepublic:** Unified **WhatsApp Chat + WhatsApp Voice** from one verified blue-tick number + technician appointment scheduler matching customer availability windows → **93% call pickup/success rate** (far above unknown phone numbers), higher CSAT, and lower service cost.
- **Chocolate Retailer (`[ASR: "Win nanko / win and co"]`):** WhatsApp Commerce catalog launch—browse products in-thread, add/edit cart quantities, review order estimate, place order, and dispatch via **3PL courier integration using WhatsApp Send Location**, with zero extra app downloads.

### 6. Critical Rules & Strategy from Mentorship Q&A
- **"Real-Time Experience is a Premium Luxury":** Avoid robotic, dead-end automation. Preserve a clear, seamless human touch whenever empathy, complexity, or high-value decisions require it.
- **No Passive "Last-Mile Notification Pipe" (`n8n` / Middleware Warning — Dandi Q&A):**
  - Orchestrators like `n8n` or custom backends are welcome *in the middle layer*, **but** building all logic off-platform and only using WhatsApp at the end to push a static bill reminder violates the hackathon spirit. **Meta Business Agent on WhatsApp must be the core interactive customer experience.**
- **Multi-LLM Flexibility with Strict Martech Focus (Luis Q&A):**
  - Combining external LLMs with Meta Business Agent is allowed, provided the goal stays **customer- and marketing-centric** (improving customer experience/conversion), not pure internal back-office automation disconnected from end users.
- **6-Stage Loop — Breadth vs. Depth:** Covering the full 6-stage infinite loop is ideal, or go deep and best-in-class on specific stages without creating broken customer handoffs.
- **Proposal Polish & Engagement Points (Coach Indra Q&A):**
  - Creative/colorful covers and team branding are allowed—just don't let visual flair crowd out scored text; standard Martech Hackathon, 1ENGAGE, and Meta logos are shared in the WhatsApp group.
  - **Leaderboard bonuses:** Join live Zoom sessions on time for **50-pt** attendance forms, and submit social insight videos tagging `1engage.ai` via the WA group form (**200 pts** team collab / **100 pts** individual; up to **700 pts** total mentioned).
  - **Use-case allocation:** Organizers rank teams by the **strength of their reasoning** (not speed) to balance quality across all 6 brands, and winners are distributed across use cases rather than all coming from one brand.

---

## Part 2 — Deep Technical Notes: Meta Business Agent & Global Case Studies (Guidebook Slides 13–14, 21–31)

### 1. Platform Architecture & Core Capabilities (Slides 21–28)
- **Developer Documentation Map (Slide 24 — `whatsappbusiness.com/developers/developer-hub/`):**
  - Core docs areas to reference in Proposal Section 5 (*Technical Feasibility & Ecosystem Architecture*): **API Reference**, **Webhooks**, **Error Codes**, **Policy Enforcement**, **Rate Limits**, **Opt-in**, and **Changelog**.
- **Solution Scope of Work (Slide 21):**
  `External Entry Points` (Click-to-WhatsApp ads, offline booths, landing pages) → `WhatsApp + Meta Business Agent` (API provided at Phase 3 Hackathon Day; dummy apps & dummy data acceptable during development) → `Analytics / Dashboard Report`.
- **Platform Capabilities to Highlight in Proposal Sections 3–5 (Slides 25–28):**
  1. **AI-Enabled Funnel Capture (`Zoomture` demo, Slide 25):** Click-to-WhatsApp Facebook/Instagram ads and marketing messages launch pre-configured automated greetings that qualify group size, dates, budget, and preferences in-thread before proposing curated bundles.
  2. **Cross-Session Memory & Loyalty (`LaLueur` demo, Slide 26):** Remembers prior purchases across sessions (e.g., *"6 weeks since your Rose Glow Serum order—ready for a refill?"*), triggers behavioral abandoned-cart / reorder nudges, handles in-thread cart edits (`Add to cart`, `Loyalty bundle -15% off`), tracks loyalty points, and manages post-sale tracking/returns/exchanges.
  3. **24/7 Multilingual Scale & Intelligent Handoff (`Wind & Wool` demo, Slide 27):** Trained on brand tone + knowledge base; auto-translates FAQs into customer language; triggers proactive post-delivery care tips + cross-sells (`View item`); escalates complex/sensitive cases to human agents with **full conversation context** preserved.
  4. **Enterprise Security & Connector Hub (`CS Mutual` demo, Slide 28):**
     - **Connector Hub:** Plugs into existing CRM, Order Management Systems (OMS), product catalogs, and internal APIs with **no rip-and-replace**.
     - **Anti-Hallucination & Grounding (Slide 35 + 28):** Ground responses against verified knowledge bases and structured business APIs.
     - **AI Transparency & Consent:** Visible AI disclosure banner + `AI` message badges, explicit opt-in, and ability for users to mute AI responses anytime.
     - **Compliance:** Custom SLAs, **GDPR/CCPA**, and **ISO 27001** compliant (critical for `Sinar Mas Sekuritas`, `Sinar Mas Multifinance`, and `SIMinvest` KYC/financial data).

### 2. Three Illustrative Meta Reference Architectures (Slides 29–31)

| Reference Case | Region & Vertical | Trigger & Discovery Pattern | Key Technical Building Blocks Shown | Checkout / Conversion Handoff |
| :--- | :--- | :--- | :--- | :--- |
| **Trendyol** *(Slide 29)* | MENA · Retail & E-commerce *(Erk Kalender, Head of CRM)* | **Post-order trigger:** Order confirmation activates cross-sell AI (`Complete the look`, `Show matching items`) | Context-aware product catalog matching; side-by-side multi-item text + image comparison (`Compare the first two`) | **One-tap in-app checkout WebView** inside WhatsApp (`Order Placed Successfully!`, order `#TR-9928410`) |
| **Movida** *(Slide 30)* | LATAM · Auto Rentals *(Gustavo Moscatelli, CEO)* | Returning customer recognized immediately with pre-filled preferences (replaced old AI with **30–60s delays**) | **1. 3P Authentication:** In-thread WebView selfie/face verification (`Success! Close window and return to WhatsApp`)<br>**2. Native UI Form Components (WhatsApp Flows):** Native date/time pickup & drop-off pickers inside chat<br>**3. Returning-user state** | **Native in-thread payment** using saved credit card (`Pay now`, itemized `R$ 2.308,23`, `Card •••• 1234`, `Review payment`) |
| **Deliveroo** *(Slide 31)* | EMEA · Food Delivery *(Salim Dewani, VP Product)* | **Churned-user re-acquisition:** Click-to-WhatsApp Facebook ad catches users who deleted the app (`Help me order sushi`) | **20+ real-time API integrations** (live restaurant availability + menu); native WhatsApp **`Send location`** button; interactive dish cards (`View Cart (2)`) | **Deep-link handoff** straight into pre-filled Deliveroo checkout basket (`Go to checkout`) |

### 3. Mapping These Patterns Directly to the 6 Hackathon Use Cases
- **ESTABIZ (XLSMART):** Combine *LaLueur* (cross-session reorder reminders + loyalty bundles) + *Trendyol* (side-by-side catalog comparison & post-order cross-sell) + *Chocolate Store / 3PL* (split digital instant activation vs physical SIM logistics via `Send location`).
- **MyRepublic (MoraRepublic):** Combine *1ENGAGE MyRepublic* (**WhatsApp Voice + Chat** blue-tick caller ID + technician visit scheduler) + *Wind & Wool* (proactive outage/maintenance alerts + context-preserving human escalation).
- **GWS Wellness:** Combine *Wind & Wool* (empathetic tone + knowledge-base grounded guidance + post-purchase care instructions) + *Trendyol* (step-by-step SKU comparison/bundling for `wund+™` healing stages).
- **Sinar Mas Sekuritas & SIMinvest:** Combine *Movida* (**3P WebView selfie/e-KYC authentication** + **WhatsApp Flows** structured form capture for NPWP/bank/risk profile instead of messy chat text) + *CS Mutual* (**ISO 27001** security + AI disclosure) + *LaLueur* (step-aware abandoned-KYC recovery nudges).
- **Sinar Mas Multifinance:** Combine *Movida* (native one-tap `Pay now` / payment-channel guidance + saved preferences) + *Wind & Wool* (empathetic hardship triage + context-rich escalation to human officers) while enforcing **POJK 22/2023 Pasal 62** disclosures & timing limits.
