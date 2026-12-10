# TV tracker assumptions audit (55" Mini-LED/QLED, Bangalore, Dec 2026)

Research date: 2026-12-10. Many Indian spec aggregators (Smartprix, 91mobiles, Samsung's own site) returned HTTP 403 to direct fetches. Some findings therefore come from search-result excerpts and could not be read in full. Where that matters, it is flagged.

## Is the TCL 55Q6CS (Flipkart) the same TV as the TCL 55Q6C (Amazon)?

### Takeaway
No. The evidence says the 55Q6CS is a cut-down sibling, not the Flipkart SKU of the Q6C. The clearest difference is refresh rate: 60 Hz native on the Q6CS against 144 Hz native with VRR on the Q6C. The Q6CS also lists about 10,000 rupees less. The tracker should treat them as separate products and stop counting the Q6CS as "the baseline TV, cheaper on Flipkart".

### Cited Findings
- Cashify's side-by-side lists the 55Q6CS at **60 Hz** and the 55Q6C at **144 Hz**. Both have 40 W speakers, Dolby Atmos, 3 HDMI ports and a 2-year warranty. Listed prices are Rs 41,990 (Q6CS) and Rs 51,990 (Q6C). The processor field reads "AiPQ" for the Q6CS and "Quad Core" for the Q6C. Dimming zones and brightness are not listed. — [Cashify compare](https://www.cashify.in/compare-smart-tvs/tcl-55q6cs-55-inch-139-cm-qd-mini-led-4k-vs-tcl-55q6c-55-inch-139-cm-qd-mini-led-4k)
- TCL India's Q6C page gives a "4K 144Hz native refresh rate", MEMC up to 4K 144Hz VRR, and HDMI 2.1. Gaming support is AMD FreeSync Premium Pro with Game Master. HDR covers Dolby Vision, HDR10+, HDR10 and HLG. Audio is an ONKYO 2.1 system with a rear bass unit, plus the AiPQ Pro processor. The page claims "up to 512 Precise Dimming zones", but says that figure is for the 98" model and that specs vary by size. No nit figure is given. — [TCL India 55Q6C](https://www.tcl.com/in/en/tvs/55q6c)
- tcl.com/in/en/tvs/55q6cs returned 404. TCL India does not seem to host a public page for the Q6CS, which fits a marketplace-only variant. — (fetch attempt, 2026-12-10)
- A Flipkart-linked deal listing describes the 55Q6CS as having "312+ dimming zones", a 40 W ONKYO 2.1 system and IMAX Enhanced. — [DesiDime deal](https://www.desidime.com/deals/tcl-55q6cs-mini-led-tv-2025-model-imax-enhanced-certified-40w-onkyo-speakers) (seen only as a search excerpt; marketing-sourced)
- Zone count for the 55" Q6C: Geekman (Indian blog) reports an owner who counted about 128 zones on the 55". It says the 512+ figure "suits the 75 inch" and lists blooming, a reflective screen and blur in fast sport as weaknesses. VSC Times gives 180 zones for the 55". — [Geekman](https://www.geekman.in/tcl-q6c-55-inch-mini-led-tv-price-in-india/); [VSC Times](https://vsctimes.com/tcl-q6c-mini-led-tv-review/). Neither source gives a counting method, so both figures are unverified.
- What Hi-Fi measured **242 zones** on the 65" UK Q6C (65Q6C-UK). This is a global/UK variant at a different size. — [What Hi-Fi](https://www.whathifi.com/us/tv-home-cinema/televisions/tcl-q6c-65q6c-uk)
- Geekman says the Amazon "55Q6C" and the Flipkart "55C6K" are the same TV under two names, with 144 Hz and Dolby Vision IQ. If so, the true Flipkart equivalent of the baseline is the **C6K**, not the Q6CS. — [Geekman](https://www.geekman.in/?p=54928) (search excerpt; not confirmed by TCL)
- At launch (20 May 2025), TCL India gave the C6K a 144 Hz native refresh rate. The C6K series started at Rs 53,990 and the C6KS at Rs 51,990. No refresh rate was stated for the C6KS. — [FoneArena](https://www.fonearena.com/blog/?p=454090)

### Inferences
- Pattern: TCL India's "S" suffix (Q6CS, C6KS) seems to mark marketplace-channel variants with a lower refresh rate (60 Hz) and possibly different zone counts. Audio and branding stay similar. The 10k price gap fits a cheaper panel and TCON.
- For a buyer who doesn't game, a 60 Hz Mini-LED can still be fine. But the tracker's "same TV, cheaper" assumption is wrong, and any price-drop alert comparing the Q6CS to the Q6C baseline is not like for like.
- Refinement: key products by exact model code, never by family name. Add a "native refresh" field, and either (a) track the Flipkart C6K (55C6K) as the true Flipkart twin of the Q6C, or (b) list the Q6CS as its own rival.

### Gaps
- No measured zone count or peak brightness for the Indian 55Q6C or 55Q6CS. The 128/180/312+ figures are unverified or marketing.
- Warranty: both are listed at 2 years (Cashify), but I could not confirm whether the panel warranty differs between the two SKUs.
- I could not open TCL's official Q6CS spec sheet (404) or the Flipkart listing to confirm 60 Hz first-hand.

## Is each candidate a true FALD Mini-LED (how many zones), and is it native 120 Hz?

### Takeaway
At this budget, "Mini LED" covers everything from full-array sets with a few hundred zones to **edge-lit "Mini LED"** (Samsung M2E/M70H) and full-array sets with only about 50 zones (Xiaomi FX). Most of the cheaper candidates are **60 Hz** native. Among those confirmed, only TCL Q6C/C6K and Hisense E8S are 144 Hz. Samsung's 144 Hz model is the M80H, which costs about Rs 68k, above budget.

### Cited Findings
**Xiaomi FX Mini LED 55 (L55MC-FSMIN)**
- Full-array Mini LED with **54 local dimming zones** on the 55" (36 on the 43", 76 on the 65", 104 on the 75"). — [Digit](https://www.digit.in/features/tvs/xiaomi-tv-fx-mini-led-series-2026-launches-in-india-5-key-highlights-worth-noting.html); [Gogi.in](https://www.gogi.in/xiaomi-tv-fx-mini-led-series-review-mini-led-meets-fire-tv-at-a-price-that-actually-makes-sense.html)
- **60 Hz native**, with "DLG 120Hz". 5500:1 contrast. Rs 44,999 (introductory Rs 39,999). — [Gogi.in](https://www.gogi.in/xiaomi-tv-fx-mini-led-series-review-mini-led-meets-fire-tv-at-a-price-that-actually-makes-sense.html)
- Digit said it had "not reviewed or tested" the series. I found no independent measured review. — [Digit](https://www.digit.in/features/tvs/xiaomi-tv-fx-mini-led-series-2026-launches-in-india-5-key-highlights-worth-noting.html)
- Do not confuse it with the pricier Xiaomi TV S Mini LED, which claims up to 512 zones and was reviewed with 384 zones at 65". — [Business Standard](https://www.business-standard.com/technology/tech-reviews/xiaomi-tv-s-mini-led-review-126062900247_1.html); [MansWorld India](https://www.mansworldindia.com/lifestyle/tech/i-spent-nearly-336-hours-with-xiaomi-s-mini-led-tv-and-my-eyes-have-thoughts)

**Samsung Vision AI M2E/M2EH (UA55M2EHAULXL) and M70H**
- Launch coverage (May 2026) says the lower models in Samsung's 2026 India Mini LED range use **edge-lit Mini LED** backlights with **60 Hz** panels. Only the M80H has up to 144 Hz. Launch prices for the 55": M2EH Rs 44,990, M70H Rs 60,990, M80H Rs 67,990. — [Qoo10 reprint of launch article](https://www.qoo10.co.id/en/gadget/96629/samsungs-new-mini-led-lineup-stretches-from-inr-33990-to-a-144hz-flagship-with-7-year-updates/); also covered by [SamMobile](https://www.sammobile.com/news/samsung-mini-led-tvs-launched-india-four-models/) (403 on fetch) and [Digit](https://www.digit.in/news/tvs/samsung-launches-2026-tv-lineup-mini-led-tvs-price-in-india-starts-at-rs-42990.html)
- Refresh-rate listings conflict: a retailer lists the 75" M2EH at 60 Hz with "DLG 120Hz". Digit's 65" M2EH page says 120 Hz. 91mobiles' 65" page says 50 Hz. — [Smartprix 75" M2EH](https://www.smartprix.com/tvs/samsung-m2eh-75-inch-ultra-hd-4k-smart-mini-ppd1tasuaf75); [Digit M2EH](https://www.digit.in/tvs/samsung-mini-led-m2eh-4k.html); [91mobiles 65"](https://www.91mobiles.com/samsung-ua65m2ehau-65-inch-4k-mini-led-tv-price-in-india-177559?ty=specs) (search excerpts)
- Samsung markets "Supreme Mini LED Dimming" but publishes no zone count. — [Samsung India Mini LED](https://www.samsung.com/in/tvs/mini-led-tv/)

**TCL C6KS (55")**
- The Flipkart listing claims "312+ dimming zones". Smartprix shows Rs 42,990 and Flipkart Rs 43,990. Refresh rate is not stated, and TCL India's C6KS page notes that specs vary by size. — [Flipkart C6KS](https://www.flipkart.com/tcl-c6ks-139-cm-55-inch-ultra-hd-4k-mini-led-smart-google-tv/p/itm4ab2129763b8b); [TCL India C6KS](https://www.tcl.com/in/en/tvs/c6ks); [Smartprix](https://www.smartprix.com/tvs/tc-c6ks-55-inch-ultra-hd-4k-smart-mini-led-ppd1n9t4yki4) (search excerpts)
- The C6K (non-S) is 144 Hz native per TCL's launch material. 91mobiles lists the 55" C6K at 120 Hz, which conflicts. — [FoneArena](https://www.fonearena.com/blog/?p=454090); [91mobiles 55C6K](https://www.91mobiles.com/tcl-55c6k-55-inches-inch-4k-qd-mini-led-tv-price-in-india-169426)

**TCL T89D (55T89D)**
- Smartprix lists the 55" T89D as a **"4K QLED"** Google TV (not Mini LED), at Rs 51,999 (price updated 3 Jul 2026). I found no zone count or review. — [Smartprix T89D](https://www.smartprix.com/tvs/tcl-t89d-55-inch-ultra-hd-4k-smart-qled-tv-ppd1s9884i4c)
- The tracker calls it "QD-Mini LED". That conflicts with the Smartprix classification, so it needs checking against the product page.

**Motorola Envision X Spectra 55" Mini LED (55UHDGMMWKRQ, Flipkart)**
- The Flipkart and Smartprix listings both show a **60 Hz** refresh rate. No zone count is published. Smartprix listed it at Rs 36,999 (Nov 2025). — [Flipkart](https://flipkart.com/motorola-envisionx-spectra-140-cm-55-inch-ultra-hd-4k-mini-led-smart-google-tv-2024-dolby-vision-atmos/p/itm1513156ffebd0); [Smartprix](https://www.smartprix.com/tvs/motorola-envision-x-spectra-55-inch-ultra-ppd1jck3lkx5)
- No independent review found.

**Hisense E8S / U7Q**
- The E8S is a 144 Hz ULED Mini-LED with full-array local dimming. The 55" launched at Rs 57,990 (Amazon/Flipkart exclusive) and was later about Rs 50,490 on Flipkart. Hisense does not disclose the zone count. — [FoneArena E8S](https://www.fonearena.com/blog/485364/hisense-e8s-price-india-features.html); [91mobiles](https://www.91mobiles.com/hub/hisense-e8s-mini-led-tv-launched-india/); [Geekman E8S](https://www.geekman.in/hisense-e8s-55-inch-mini-led-tv-55e8s-price-in-india/)
- The U7Q 55" launched at Rs 59,999 and Smartprix later listed it at Rs 49,999. It is full-array local dimming with 4 HDMI 2.1 ports, and the zone count is undisclosed in India. — [Smartprix U7Q](https://www.smartprix.com/tvs/hisense-u7q-55-inch-ultra-hd-4k-smart-mini-ppd1bolr7luk)
- Both fall inside the ≤Rs 59,990 band at street price, and **neither is currently in the tracker's rival set**.

**LG QNED (global RTINGS data)**
- RTINGS rates the QNED85A (2025, US) as **edge-lit with only about 6 dimming zones**. Haloing is heavy and the reviewer recommends turning local dimming off. The older 2023 QNED85 was full-array with about 180 zones. — [RTINGS QNED85A](https://www.rtings.com/tv/reviews/lg/qned85a); [RTINGS QNED85 vs QNED85A](https://www.rtings.com/tv/tools/compare/lg-qned85-lg-qned85a/22975/92233)
- These are US variants. I did not verify India's QNED65/82 backlight specs. Lower QNED tiers are generally edge-lit with no meaningful dimming, which is my inference from the RTINGS QNED85A result.

**Coocaa 55MINI75Q, Haier 55M70UH, Philips 55MLED610, BPL 55MG540**
- I found no zone count, refresh-rate confirmation or review for these within the research budget.

### Inferences
- Rough tiers by evidence:
  - **Strong FALD, 144 Hz:** TCL Q6C/C6K, Hisense E8S, probably U7Q.
  - **FALD with a low zone count, 60 Hz:** Xiaomi FX (54 zones), Motorola (zones unknown), likely Q6CS/C6KS (claimed 312+, unverified).
  - **Edge-lit "Mini LED", 60 Hz:** Samsung M2E/M70H.
  - **Plain QLED:** T89D per Smartprix.
- The Samsung M2E ranks #3 mostly on brand and rating count. On paper its picture hardware is the weakest of the top 3: edge-lit, no published zones, 60 Hz.
- Price note: the tracker's ₹49,490 for the Samsung M2E sits above its Rs 44,990 launch price. That is plausible after promotions ended, but check it.

### Gaps
- No lab-measured zone counts or nits for any Indian 55" SKU here. RTINGS has not reviewed Indian-only models (Xiaomi FX, Motorola, Coocaa, Q6CS/C6KS).
- Samsung M2E's refresh rate conflicts across sources (50/60/120 Hz). The edge-lit claim rests on one launch report reprinted on Qoo10; I could not fetch SamMobile or Samsung.com/in directly.
- T89D: is it Mini LED or QLED? Sources conflict (the tracker vs Smartprix).

## Is a fixed ~1,000-ratings cutoff sensible, and what rule is better?

### Takeaway
A hard cutoff at 1,000 is arbitrary and causes artefacts. It dropped the Motorola (933) and C6KS (973) while keeping the Xiaomi at about 1,009, a gap of a few dozen ratings. Research suggests star averages correlate weakly with quality, and about 100 ratings is enough to stabilise an average. A **Bayesian-shrunk rating** with a low floor (e.g., ≥100–200 ratings) is more defensible. Apply it per platform, since Flipkart and Amazon ratings are not directly comparable.

### Cited Findings
- De Langhe's analysis of 1,272 Amazon products found a "very low correlation" between average star ratings and objective quality (Consumer Reports scores). He advises ignoring the average on small samples and suggests about **100 reviews** as a threshold when comparing products with similar ratings. — [Money.com](https://money.com/fake-online-reviews)
- A study of about 1,500 Amazon products that bought fake reviews found those sellers raised prices and saw sales rise about 27%. High ratings by themselves were poor indicators of manipulation. — [UCLA Anderson Review](https://anderson-review.ucla.edu/how-fake-customer-reviews-on-amazon-distort-markets); [NBER paper](https://conference.nber.org/conf_papers/f166391.pdf)
- Bayesian framing: rating count and prior matter when judging whether a high average is real. Fake reviews also inflate counts, so count alone is not a trust signal. — [Cornell INFO 2040 blog](https://blogs.cornell.edu/info2040/2019/12/04/taking-a-bayesian-perspective-on-fake-product-reviews) (secondary)
- A Pondicherry University study of about 24,700 Amazon and 17,800 Flipkart reviews found Amazon allows more negative content, while Flipkart shows more positive reviews. That suggests a positivity skew on Flipkart. — reported via [Quartz India](https://qz.com/india/1136043/misinformation-and-fake-reviews-are-flooding-indian-e-commerce) (search excerpt; older, about 2017)
- Fakespot says Amazon's displayed star figure is not a simple mean. Amazon uses a weighted model. — [Fakespot](https://Fakespot.com/post/the-truth-behind-the-stars) (vendor source)

### Inferences
- Suggested rule:
  - Compute `adj = (n·r + m·C)/(n + m)`, with C = platform-category mean (about 4.1 for 55" TVs on that platform) and m = 300–500.
  - Require n ≥ 150 as a hard floor. Rank by adj ≥ 4.0 rather than raw ≥ 4.0.
  - Example with m=400, C=4.1:
    - Motorola 4.4/933 → 4.31
    - C6KS 4.3/973 → 4.24
    - Xiaomi 4.1/1009 → 4.10
    - Q6CS 4.2/3180 → 4.19
    - Samsung 4.3/6440 → 4.29
    - T89D 4.3/4013 → 4.28
  - The arithmetic is mine, from the tracker's figures. On this rule Motorola and C6KS rank **above** Xiaomi on rating quality, which reverses the current exclusion.
- Compare ratings within a platform, or apply a Flipkart offset (about −0.1 to −0.2), given the documented Flipkart positivity skew. The size of that offset is an assumption, not a measured number.
- Add a sanity check: flag listings whose ratings are shared across sizes/variants, as Flipkart often pools them. Also flag sudden jumps in rating count. I did not verify the pooling for these specific listings.
- Ratings mostly capture delivery and installation experience in the first weeks. They do not capture panel failures at 18–36 months, so pair them with spec criteria (next section).

### Gaps
- I found no source confirming whether Amazon.in or Flipkart pool ratings across sizes for these specific listings.
- I found no recent (2025–26) quantitative study of fake-review prevalence specific to Indian electronics. The "60% fake" claim in an Entrepreneur India piece is unverified and excluded.

## Is "QLED" without Mini-LED a reasonable substitute, or should the criterion be tightened?

### Takeaway
Tighten it. "QLED" and even "Mini LED" are marketing labels that say nothing about backlight control. The meaningful criteria are full-array local dimming with a disclosed zone count, native refresh rate, and brightness. Plain QLED and edge-lit sets (including Samsung's edge-lit Mini LED and LG's edge-lit QNEDs with about 6 zones) should be a separate, lower tier, not substitutes for the Q6C baseline.

### Cited Findings
- RTINGS: the edge-lit LG QNED85A has local dimming across only a handful of zones, with heavy haloing, and RTINGS advises turning it off. It is an example of a "quantum-dot" label with no FALD benefit. — [RTINGS QNED85A](https://www.rtings.com/tv/reviews/lg/qned85a)
- Samsung's cheaper 2026 India "Mini LED" sets are edge-lit at 60 Hz. — [Qoo10 reprint of launch article](https://www.qoo10.co.id/en/gadget/96629/samsungs-new-mini-led-lineup-stretches-from-inr-33990-to-a-144hz-flagship-with-7-year-updates/)
- TCL's Q6C zone claim of 512 applies only to the 98" model, and specs vary by size, so headline zone counts can't be taken at face value. — [TCL India 55Q6C](https://www.tcl.com/in/en/tvs/55q6c)
- VSC Times notes that at this price, local dimming of any kind is still uncommon and worth having. — [VSC Times](https://vsctimes.com/tcl-q6c-mini-led-tv-review/)

### Inferences
- Proposed criterion for "rival to Q6C" (all must hold):
  - Full-array backlight, not edge-lit.
  - Disclosed or credibly reported zones ≥ about 100 at 55".
  - Native 120/144 Hz if gaming matters (60 Hz acceptable for a movie/TV-only buyer, but flagged).
  - HDR with Dolby Vision or HDR10+.
- Track "edge-lit Mini LED / QLED" in a separate, lower tier.
- On this rule, Q6CS, Xiaomi FX (54 zones, 60 Hz), Motorola (60 Hz) and Samsung M2E/M70H (edge-lit, 60 Hz) drop to tier 2. Q6C, C6K and Hisense E8S/U7Q become the real tier-1 rivals.

### Gaps
- No independent nits measurements for any Indian 55" candidate. I could not establish a brightness threshold from evidence.

## After-sales service quality in Bangalore

### Takeaway
The evidence is anecdotal, with no systematic ratings found. Complaints exist for every brand: TCL (installation delays and warranty neglect, 2025–26), Xiaomi (a Bangalore service ticket closed after about 20 days without a fix) and Samsung (a Bengaluru panel issue unresolved under warranty, 2024). I found nothing substantive for Motorola (a Flipkart-licensed brand) or Coocaa. Samsung's larger service network is commonly assumed to be an advantage, but I found no data proving it.

### Cited Findings
- TCL: a buyer of a 55" bought in March 2026 reports promised free installation still not done after 20 days, with "jurisdiction" disputes. — [ConsumerComplaints.in](https://www.consumercomplaints.in/tcl-denial-of-installation-misleading-sales-commitment-customer-harassment-c3540113). A 2025 complaint says TCL neglected warranty support. — [ConsumerComplaints.in](https://www.consumercomplaints.in/tcl-warranty-support-is-being-neglected-c3536268)
- Xiaomi: a Bangalore smart-TV service request stayed open about 20 days and was then closed without resolution. The complaint is marked "[Resolved]". — [ConsumerComplaints.in](https://www.consumercomplaints.in/xiaomi-india-poor-service-no-service-in-mi-for-smart-tv-c3354304)
- Samsung: a Bengaluru community thread (March 2024) describes a 65" TV the service centre could not fix under warranty. The moderator only redirected the user to the Members app. — [Samsung Community Bengaluru](https://r2.community.samsung.com/t5/Bengaluru/Worse-Service-Provider-Samsung-TV-Issue-Unresolved-Under/td-p/15843485)
- Team-BHP's budget-TV thread has mixed owner views. Some say "you cannot go wrong with TCL" on budget sets, and say service quality depends on the regional service partner. — [Team-BHP budget TV thread](https://www.team-bhp.com/forum/gadgets-computers-software/228740-budget-frugal-tv-thread.html)
- Flipkart publishes service-partner terms for brands it services. These apply to Flipkart-licensed brands such as Motorola, whose TVs are made under licence, not by Motorola/Lenovo. — [Flipkart service partner T&C](https://www.flipkart.com/pages/service-partner-tnc) (excerpt only)

### Inferences
- Because service quality can't be ranked from the evidence, the tracker could add a binary "brand has an own service network in Bangalore" flag (Samsung, Xiaomi, TCL, Hisense) and treat licensed brands (Motorola, Thomson, Blaupunkt, with Coocaa uncertain) as higher service risk. This is an inference, not a measured result.
- Also record panel warranty length per listing. Some TCL/Hisense sets carry 2–3 years against Samsung's typical 1+1, but that needs checking per listing. Cashify lists 2 years for both TCL 55Q6C and 55Q6CS.

### Gaps
- No Reddit threads were surfaced by search. No quantitative service-satisfaction data for India (e.g., LocalCircles surveys) was found within the budget.
- No Coocaa or Motorola-TV service experiences were found for Bangalore.
