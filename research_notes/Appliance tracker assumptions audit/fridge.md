# Refrigerator tracker assumptions audit (2-person household, Bangalore, Dec 2026)

Scope checked: single door, 180–200 L, 3 star or better, ≤ ₹12,000 after bank offers, ranked by rating then price. Current top 3 on Flipkart: Candy 190 L 5★ inverter (~₹11,740 effective, 4.4 from ~103 ratings), Haier 190 L 4★ (~₹11,990, 4.4 from ~30k), Haier 190 L 3★ 2026 (~₹12,940, 4.3 from ~2.8k).

Note on sources: no official BEE Gazette PDF or KERC tariff-order text could be retrieved (the BESCOM-hosted KERC PDF returned 403 or was a solar paper). The star-band formulas and tariff figures below come from consultancy, news and retailer pages and should be checked against the primary documents before being hard-coded.

## 1. BEE star labelling for direct-cool (DCR) fridges: what changed in 2026, star equivalence, kWh and rupee cost

### Takeaway
New BEE tables for frost-free and direct-cool fridges apply from 1 Jan 2026 to 31 Dec 2028, and star labelling for DCR became mandatory. For a ~190 L DCR, the reported 2026 bands put 5★ below ~123 kWh/yr, 4★ at ~123–140, 3★ at ~140–159 and 2★ at ~159–180. Compared with the old (2016-era) table, where a 190 L 5★ allowed ~155 kWh, a new 3★ is roughly as efficient as an old 5★. The money is small, though. At about ₹6.4/unit, 3★ vs 5★ is about ₹200–250 a year, and 3★ vs 2★ about ₹130–280 a year. Because the 2★ Haier currently costs *more* than the 3★ Haier, the 3-star floor costs nothing to keep.

### Cited Findings
- BEE revised the star rating tables for frost-free refrigerators, direct-cool refrigerators and ceiling fans, effective 1 Jan 2026 to 31 Dec 2028. All existing labels for these products expired on 31 Dec 2025. — [Complinity](https://complinity.com/legal-update/bureau-of-energy-efficiency-revises-star-rating-standards-for-frost-free-refrigerators-ffr-direct-cool-refrigerators-dcr-and-ceiling-fans-20432/); [C-PRAV](https://c-prav.com/2025/10/06/important-update-bee-revises-star-rating-standards-for-refrigerators-ceiling-fans/); [Standphill](https://www.standphillindia.in/product/bee-certification-for-refrigerators.php)
- From 1 Jan 2026 both FFR and DCR come under *mandatory* star labelling. Direct-cool labelling had previously been optional. — [Standphill](https://www.standphillindia.in/product/bee-certification-for-refrigerators.php); [Angel One](https://www.angelone.in/news/economy/government-mandates-star-labelling-for-refrigerators-televisions-and-other-appliances-from-january-1-2026); [Croma Unboxed](https://www.croma.com/unboxed/upgraded-bee-star-rating-system-in-india-2026)
- Reported 2026–2028 DCR bands, where AEC is annual energy consumption in kWh/yr and Vtot = fresh-food volume + 1.31 × freezer volume:
  - 5★: AEC < 0.070·Vtot + 109
  - 4★: 0.070·Vtot + 109 to 0.080·Vtot + 124
  - 3★: up to 0.091·Vtot + 141
  - 2★: up to 0.103·Vtot + 160
  - 1★: up to 0.115·Vtot + 179

  Only one secondary listing gave the 4★ row. It reportedly came from notification S.O. 4490(E) of 11 Oct 2024, which I could not verify. — [search summary of vsctimes / complinity / vincular listings](https://vsctimes.com/bee-star-ratings-refrigerator/); [Vincular](https://www.vincular.in/new-star-rating-table-introduced-for-household-products)
- Under the older (2016-era) BEE label, a 190 L direct-cool fridge was rated 5★ at ~155 kWh/yr and 1★ at ~379 kWh/yr. — [BEE "Know your Star Label" session deck](https://www.beestarlabel.com/Content/Files/Session_2.pdf)
- The new norms are stricter: an old 5★ may no longer qualify as 5★. News coverage gives a one-star shift (5→4, 4→3, 3→2) for ACs only and does not state a mapping for fridges. — [Business Today](https://www.businesstoday.in/india/story/5-star-acs-refrigerators-to-get-costlier-from-january-2026-heres-why-508978-2025-12-31); [Croma Unboxed](https://www.croma.com/unboxed/upgraded-bee-star-rating-system-in-india-2026)
- Godrej expected fridge prices to rise 3–5% because of the label changeover. — [Business Today](https://www.businesstoday.in/india/story/5-star-acs-refrigerators-to-get-costlier-from-january-2026-heres-why-508978-2025-12-31)
- Actual rated kWh for current ~190 L models:
  - Haier 190 L 5★ inverter: 120 kWh/yr. Haier 195 L 5★ inverter: 106 kWh/yr. A Haier 190 L 2★: ~194 kWh/yr. — [Haier India blog](https://www.haierindia.com/blog/how-much-electricity-does-a-5-star-refrigerator-use-running-cost-star-rating-explained/)
  - Other 5★ single doors: IFB 197 L 113, Samsung 189 L 115, LG 185 L 115, Voltas Beko 183 L 118 kWh/yr. Bosch 207 L **3★**: 159 kWh/yr. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
  - Haier 190 L 4★ models: HED-204TDSA-N 136 units/yr. HRD-1954 (190/195 L) 128 kWh/yr. — [Smartprix](https://us.smartprix.com/refrigerators/haier-hed-204tdsa-n-190-l-4-star-single-door-ppd1gomg0utx); [Flipkart](https://flipkart.com/haier-195-l-direct-cool-single-door-4-star-refrigerator/p/itm5fa1a2d07817e)
- BESCOM tariff, per news reports:
  - A March 2025 KERC multi-year order set the domestic energy charge at ₹5.80/unit for FY26 and FY27, with higher fixed charges.
  - A FY25 true-up of **+56 paise/unit** applies from the first meter reading after 1 May 2026 and is recovered across FY27.
  - Reported, unverified: BESCOM floated a 35 paise/unit refund plan for 2027 bills.
  
  — [Asianet Newsable](https://newsable.asianetnews.com/karnataka-news/kerc-issues-true-up-tariff-order-bescom-consumers-to-pay-56-paise-more-per-unit-articleshow-03ssvtv); [Deccan Herald](https://www.deccanherald.com/india/karnataka/bescom-electricity-bills-set-to-be-dearer-from-may-3972080); [Hans India](https://www.thehansindia.com/news/cities/bengaluru/bescom-floats-35-paise-per-unit-refund-plan-for-2027-bills-1146476)
- Gruha Jyothi gives up to 200 free units a month. Each household's free limit is its FY23 average plus a bonus (originally 10%, later changed to a flat +10 units, with conflicting reports on how this works). Tenants are eligible, and new connections get a default baseline (reported as 53 units + 10%). — [CSIS India States](https://indianstates.csis.org/articles/2024-02-01-karnataka-modifies-the-rules-governing-the-%E2%80%9Cgruha-jyothi%E2%80%9D-scheme/karnataka-modifies-the-rules-governing-the-gruha-jyothi-scheme); [ClearTax](https://cleartax.in/s/gruha-jyoti-scheme-karnataka); [Housing.com](https://housing.com/news/all-about-karnatakas-gruha-jyothi-scheme/)

### Inferences
- **Band limits at Vtot ≈ 195** (a typical 190 L with a ~16 L freezer, so ~174 + 1.31×16): 5★ < 122.7, 4★ < 139.6, 3★ < 158.7, 2★ < 180.1, 1★ < 201.4 kWh/yr. My calculation from the reported formulas. Real listings fit these bands: 5★ at 106–120, 4★ at 128–136, Bosch 3★ at 159 on a larger Vtot. That cross-check gives moderate confidence in the formulas.
- **Equivalence:** a 2026 3★ (≤ ~159 kWh) is about the same as a 5★ under the 2016-era label (~155 kWh at 190 L). I could not find the 2023–2025 DCR table, so I cannot say whether a 2026 3★ equals a 2025 4★ or 5★. Treat "2026 3★ ≈ older 4/5★" as roughly right against labels from about 2019 or earlier, and unproven against 2023–25 labels. The Haier 2★ at 194 kWh would fall in 1★ under the new table, so that figure is probably from an older label. Old-stock listings can show stale stars, so the tracker should prefer the "label year" or the kWh figure over the star count.
- **Running cost at ₹6.36/unit** (₹5.80 + ₹0.56; excludes fixed charges, which don't depend on the fridge, and taxes):

  | Star | Typical kWh/yr | Cost per year | Cost over 10 years |
  |---|---|---|---|
  | 5★ | ~118 | ~₹750 | ~₹7,500 |
  | 4★ | ~132 | ~₹840 | ~₹8,400 |
  | 3★ | ~150 | ~₹955 | ~₹9,550 |
  | 2★ (new label) | ~170 | ~₹1,080 | ~₹10,800 |
  | 2★ (old label) | ~194 | ~₹1,235 | ~₹12,350 |

  - 5★ vs 3★: about ₹200/yr, or ₹2,000 over 10 years undiscounted.
  - 4★ vs 3★: about ₹90/yr.
  - 3★ vs 2★: about ₹130–280/yr.
  - At the Haier blog's ₹8/unit, scale these up by about 25%.
- **Gruha Jyothi changes the marginal cost.** If the household stays inside its free-unit entitlement, extra fridge kWh can cost **₹0**. If it is already above the 200-unit cap, every unit is billed. For a 2-person flat, assume the marginal cost sits somewhere between ₹0 and ~₹6.4 per unit, and make it a tracker setting.
- **Is the 3★ floor worth it?** Yes, and it costs nothing today. The excluded 2★ Haier 190 L lists at ₹13,390, which is *more* than the 3★ Haier at ₹12,940 effective. 5★ vs 3★ saves at most ~₹2,000 over 10 years, which works out to about ₹1,500 in present value. So paying more than ~₹1,500–2,000 extra for 5★ purely for energy does not pay back. Also, 4★ and 5★ units in this class are mostly inverter models with their own benefits (section 5).

### Gaps
- Could not open the official BEE Gazette or schedule PDF to confirm the 2026 DCR formulas and the 4★ row. The notification number S.O. 4490(E) is unverified.
- No 2023–2025 DCR band table found, so the exact equivalence with labels sold in 2024–25 is unproven.
- Could not read the KERC tariff order text. The ₹5.80 base rate and current slab structure come from news reports. Fixed charge per kW and the FY27 tax/FPPCA are not confirmed.
- No source found on real-world kWh vs rated kWh in Bangalore's climate.

## 2. Is 180–200 L right for two people? 220–250 L single door or a small frost-free double door?

### Takeaway
180–200 L single door is the standard recommendation for two people (two to three per reviewers), so the size band is sound. The catch is the freezer. Single doors have a ~14–18 L ice-box freezer, and they are manual-defrost. A 3★ frost-free double door around 240 L costs roughly ₹21–24k in 2026, about double the budget. So it fits a different budget rather than being better value at ₹12k.

### Cited Findings
- A 180–200 L single door suits two to three people. Below ~180 L is second-fridge or bachelor territory. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- A typical 190 L single door (Haier HED-205TGCBA-N) has a 14 L freezer and manual defrost. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- 5★ single doors from 207–236 L cost ₹20,050–22,990 (Whirlpool 207 L, 236 L). The Samsung 215 L 5★ costs ₹20,890. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- Frost-free double doors around 240 L: Haier 240 L about ₹21,190 (star rating not stated) and Haier 240 L **1★** about ₹22,190. Godrej 223 L 3★ costs ₹23,890. No verified 3★ 240 L under ₹22k was found. — [Zoutons](https://zoutons.com/news/best-refrigerators-reliance-digital-2026); [MySmartPrice](https://www.mysmartprice.com/appliance/pricelist/double-door-refrigerators-below-20000-price-list-in-india.html); [Bajaj Finserv](https://www.bajajfinserv.in/godrej-double-door-refrigerator)
- Frost-free double-door 5★ bands are less strict per litre (5★ AEC < 0.090·Vtot + 140) than DCR (0.070·Vtot + 109), so frost-free units use more energy at a given star. — [search summary of 2026–28 tables](https://vsctimes.com/bee-star-ratings-refrigerator/)

### Inferences
- Keep 180–200 L as the base criterion. Consider widening to **180–215 L** so Samsung 189/215 L and Bosch/Whirlpool 207 L models show up when they go on sale. That costs little and widens the pool.
- A frost-free double door makes sense only if the household freezes a lot (batch cooking, frozen meat) or hates manual defrost. At ₹12k it is out of reach. Running it as a separate tracker line in the ₹20–24k band is cleaner than mixing it into this one.
- Frost-free also costs more to run. At a similar star rating, a ~240 L FF uses roughly 160–190 kWh, about ₹250–450 a year more than a 190 L DCR at ₹6.36. This is an estimate from the band formulas and is not sourced to a specific model.

### Gaps
- No authoritative per-person litre rule (for example, BEE or a consumer body) was found. The guidance comes from review sites.
- No verified current price for a 3★ 240 L frost-free double door was found.

## 3. Is ₹12,000 realistic for a 3★+ 190 L single door in Dec 2026?

### Takeaway
Only after offers. **List/selling prices** for 3–4★ 190 L Haier single doors sit at ₹14,490–15,490, and 5★ inverter 185–197 L models at ~₹17,490. The best observed **bank-offer** prices are ₹11,390–12,525 for the Haier 4★. So ₹12k is achievable with bank/coupon offers or at sale time, but is not a list price. The "after bank offers" rule is reasonable, but it should record which card the price assumes.

### Cited Findings
- Haier HED-204TDSA-N 190 L 4★ (2026 model) is listed on Flipkart at ₹14,890 (crossed-out MRP ₹24,390). A related listing showed ₹11,390 with a bank offer. — [Flipkart](https://www.flipkart.com/haier-190-l-direct-cool-single-door-4-star-refrigerator/p/itmd9e7256ee6d5b)
- The same model appeared in a DesiDime deal post at ₹12,525 (49% off ₹24,390). The post is undated. — [DesiDime](https://www.desidime.com/deals/haier-190-l-4-star-2183656)
- Smartprix lists HED-204TDSA-N at ₹15,490 (as of March 2026), with other Haier 4★ 190 L models at ₹15,000–17,000. — [Smartprix](https://www.smartprix.com/refrigerators/haier-190l-fridge-list)
- Haier HED-204DS-P 4★: lowest seen ₹14,490 on Flipkart (MySmartPrice) and ₹14,790 (Cashify). — [MySmartPrice](https://www.mysmartprice.com/appliance/haier-hed-204ds-p-190-l-4-star-direct-cool-single-door-refrigerator-msf600282); [Cashify](https://www.cashify.in/haier-hed-204ds-p-190-ltr-single-door-refrigerator-price-in-india)
- 5★ inverter single doors at 185–197 L (LG, IFB, Samsung, Haier) list around ₹17,490–17,990. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- The label changeover was expected to push fridge prices up 3–5% from Jan 2026. — [Business Today](https://www.businesstoday.in/india/story/5-star-acs-refrigerators-to-get-costlier-from-january-2026-heres-why-508978-2025-12-31)

### Inferences
- The Candy 5★ at ~₹11,740 effective is unusually cheap for a 5★ inverter DCR, where peers cost ~₹17.5k. The price fits a newer, lower-awareness brand. Treat it as a deal to verify (kWh on the label, model year), not as typical pricing.
- Refinements for the tracker:
  - Store list price, best bank-offer price, and the *offer conditions* (card, minimum spend, EMI-only) separately.
  - Alert at ≤ ₹12,000 effective, but also flag any 4★/5★ at ≤ ₹12,500, since that is within one offer cycle.
  - Many Flipkart bank offers apply only on EMI or to specific cards. An "effective price" that needs a card the household doesn't hold is not real.
- Expect the lowest prices around Republic Day (late Jan) sales and the Big Billion Days / Great Indian Festival sales (Sept–Oct). I could not find dated 2026 sale prices for these models (see Gaps).

### Gaps
- No dated Big Billion Days 2026, Great Indian Festival 2026 or Republic Day 2026 prices for 190 L 3–4★ models were found. Price-history trackers would be needed.
- Reliance Digital's "no 3★ under ₹16,390" was not independently checked.

## 4. Candy brand: Haier link, reliability, service in Bangalore; is 4.4 from ~100 ratings trustworthy?

### Takeaway
Candy is an Italian brand that Haier bought in January 2019. In India, Candy fridges are made and serviced through Haier Appliances (India), with the same 1-year product and 10-year compressor warranty as Haier. So service access in Bangalore should match Haier's, though I found no Candy-specific service evidence. A 4.4 from ~103 ratings carries much less information than 4.4 from ~30,000 and should not outrank it.

### Cited Findings
- Qingdao Haier completed the acquisition of Candy on 8 Jan 2019, for about €475M. Candy also owns the Hoover brand. — [Haier/Smart-home PDF](https://smart-home.haier.com/media/x5ubt5jt/qingdao-haier-completes-the-acquisition-of-candy-to-strengthen-global-leadership-in-smart-home-appliances.pdf); [Jakarta Post](https://www.thejakartapost.com/news/2018/10/02/chinas-haier-to-aquire-italian-home-appliance-firm.html); [EC merger decision M.9139](https://ec.europa.eu/competition/mergers/cases/decisions/m9139_181_3.pdf)
- Croma's listing of a Candy 195 L 3★ DCR names Haier Appliances (India) Pvt. Ltd. as the manufacturer, with 12-month product and 10-year compressor warranties and onsite service. — [Croma](https://croma.com/candy-silent-forest-195-litres-3-star-direct-cool-single-door-refrigerator-with-diamond-edge-freezing-technology-csd1953bs-brushline-silver-/p/250762)
- Other Candy single doors (225 L 2★) also list 1-year product and 10-year compressor warranties. One Croma listing shows a 2.6 user rating. — [Smartprix](https://www.smartprix.com/refrigerators/candy-csd2252ms-225-l-2-star-direct-cool-ppd15oyltzan); [Croma](https://www.croma.com/candy-225-litres-2-star-direct-cool-single-door-refrigerator-built-in-stabilizer-csd2252ms-moon-silver-/p/256518)
- Haier India: 1-year product warranty plus 10-year compressor warranty (parts and service). Exclusions cover user damage, voltage issues and mishandling. — [Haier India blog](https://www.haier.com/in/blogs/decoding-warranty-the-haier-commitment-to-compressor-and-product-lifespan.shtml)
- Haier's own 190 L 5★ inverter has a 4.0 on Amazon (815 ratings), and 35% of its last 100 verified reviews are 1–2★. The field mean is 33%. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)

### Inferences
- **Statistics:** for 1–5 ratings with a typical SD of ~1.2, the standard error of a 103-rating mean is ~0.12, so a 95% interval is about 4.2–4.6. With 30,000 ratings it is ±0.01. New listings also get early-buyer and incentivised reviews, and failures (compressor, gas leaks) show up in reviews months later. The Candy 4.4 is therefore weaker evidence than Haier's 4.4.
- **Tracker fix:** rank on a **Bayesian / shrunk rating**:
  > score = (n·r + m·μ) / (n + m)
  
  with prior μ ≈ 4.1–4.2 (category mean) and m ≈ 500–1,000. At m = 1,000 and μ = 4.15, Candy (n = 103, 4.4) scores ~4.17, Haier 4★ (n = 30k, 4.4) ~4.39, and Haier 3★ (n = 2.8k, 4.3) ~4.26. Alternatively, require a minimum of ~500–1,000 ratings to rank at all.
- Candy's warranty and service run on Haier's, so the downside risk is lower than for an unknown brand. Brand reputation still shouldn't be read as model reliability.

### Gaps
- No Bangalore-specific service-centre count or turnaround data for Haier/Candy was found. Consumer-forum complaint volumes (for example, ConsumerComplaints.in or Reddit r/bangalore) were not checked.
- No India launch date or market-share data for Candy fridges was found.

## 5. Inverter vs non-inverter in a direct-cool single door; Bangalore voltage and "stabilizer-free"

### Takeaway
In this class, inverter compressors mostly show up as the step from 4★ to 5★ (~120 vs ~130–136 kWh/yr). That is only about 10–20 kWh, roughly ₹60–130 a year. The more useful real benefits are quieter running and a wider voltage tolerance. "Stabilizer-free" claims are real but limited. Samsung's own support page says a stabilizer is still needed below 210 V, despite a "100–300 V" marketing range.

### Cited Findings
- Inverter compressors vary speed to match the load, while fixed-speed compressors cycle on and off. Inverters are generally quieter. — [Desi Utility](https://desiutility.com/refrigerators/inverter-vs-non-inverter); [LG India](https://www.lg.com/in/magazine/what-makes-your-refrigerator-energy-efficient/)
- Rated kWh in the 183–208 L 5★ class: inverter models (LG 115, Samsung 115, IFB 113, Haier 120) vs **non-inverter** Voltas Beko 183 L (118) and 208 L (120). Fixed-speed units can reach 5★ at similar kWh. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- Samsung markets its DC inverter range as "100V to 300V". Its support page says the stabilizer-free function protects against fluctuation only, and that a stabilizer is needed if voltage is below 210 V. — [Samsung India support](https://www.samsung.com/in/support/home-appliances/what-is-stabilizer-free-operation-of-samsung-refrigerator/); [Samsung India support 2](https://www.samsung.com/in/support/home-appliances/stabilizer-free-operation-in-samsung-refrigerator/)
- The Haier 190 L 5★ inverter is rated for 110–300 V stabilizer-free operation. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- Haier's compressor warranty excludes damage from voltage issues. — [Haier India blog](https://www.haier.com/in/blogs/decoding-warranty-the-haier-commitment-to-compressor-and-product-lifespan.shtml)
- Web claims of 30–40% inverter savings are inconsistent and mostly come from sellers. — [Desi Utility](https://desiutility.com/refrigerators/inverter-vs-non-inverter); [Lazada blog](https://www.lazada.com.ph/blog/inverter-refrigerator-power-cost-savings/)

### Inferences
- Use the BEE label's kWh, not "inverter: yes" or "inverter: no", as the energy input. The label already prices in the inverter benefit.
- **Bangalore:** urban BESCOM supply is mostly within range, but brownouts and spikes happen in some layouts. Even an inverter fridge carries a voltage exclusion in its compressor warranty. A cheap fridge stabilizer (~₹1,500–2,500, unsourced estimate) or a surge protector is still sensible on non-inverter units. Inverter "stabilizer-free" claims reduce the need but don't remove it. The tracker could add about ₹2,000 to the effective cost of non-inverter models if the household wants a like-for-like comparison. That is a judgment call.
- Noise matters in a small flat where the fridge sits near living or sleeping space. This favours inverter models, but no dB figures were found.

### Gaps
- No independent (lab) dB or real-world kWh comparison of inverter vs fixed-speed 190 L DCR in India was found.
- No BESCOM voltage-quality data for Bangalore residential feeders was found.
- Could not confirm the Candy 190 L 5★'s voltage range or whether its inverter claim holds up.

## 6. Ranking: "rating then price" vs 10-year energy cost / warranty

### Takeaway
"Rating then price" overweights tiny rating differences and lets a 100-review listing outrank a 30,000-review one. A better rank uses a shrunk (Bayesian) rating as a quality gate or tiebreaker, then **10-year total cost of ownership** = effective price + 10 × kWh × tariff. Compressor warranty adds little to the ranking because nearly everyone offers 10 years. Product warranty length (1 vs 2–4 years) is the warranty term that actually varies.

### Cited Findings
- Compressor warranty is 10 years across almost all single doors reviewed (LG, Samsung, IFB, Haier, Voltas Beko, Whirlpool, Bosch). Product warranty is 1 year, except IFB at 4 years. — [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/)
- Candy and Haier: 1-year product, 10-year compressor. — [Croma Candy listing](https://croma.com/candy-silent-forest-195-litres-3-star-direct-cool-single-door-refrigerator-with-diamond-edge-freezing-technology-csd1953bs-brushline-silver-/p/250762); [Haier India](https://www.haier.com/in/blogs/decoding-warranty-the-haier-commitment-to-compressor-and-product-lifespan.shtml)
- Energy cost gaps between stars in this class are ₹90–250/yr at about ₹6.4/unit (section 1 calculation using [Haier](https://www.haierindia.com/blog/how-much-electricity-does-a-5-star-refrigerator-use-running-cost-star-rating-explained/) and [ChefPicks](https://www.chefpicks.in/reviews/best-single-door-refrigerators-india/) kWh, and the tariff from [Asianet Newsable](https://newsable.asianetnews.com/karnataka-news/kerc-issues-true-up-tariff-order-bescom-consumers-to-pay-56-paise-more-per-unit-articleshow-03ssvtv)).

### Inferences
- **10-year TCO for the current top 3** at ₹6.36/unit, using estimated kWh. The tracker should read the real label figure.

  | Model | Effective price | Assumed kWh/yr | 10-yr energy | 10-yr TCO |
  |---|---|---|---|---|
  | Candy 5★ | ₹11,740 | ~118 | ~₹7,500 | **~₹19,240** |
  | Haier 4★ | ₹11,990 | ~132 | ~₹8,400 | **~₹20,390** |
  | Haier 3★ | ₹12,940 | ~150 | ~₹9,540 | **~₹22,480** |

  On TCO, the Candy leads by ~₹1,150 over the Haier 4★. Once the rating is shrunk (Candy ~4.17 vs Haier 4★ ~4.39), the Haier 4★ is the safer pick. The ₹1,150 gap is smaller than one repair visit.
- **Suggested ranking:**
  1. Hard filters: label year 2026 or later (or kWh within the new bands), 3★+, 180–215 L, rating count ≥ 300.
  2. Sort by shrunk rating, bucketed in 0.1 steps.
  3. Within a bucket, sort by 10-year TCO.
  4. Tiebreak by product-warranty years, then inverter (for noise).
- Make the tariff a setting with a default of ₹6.36/unit. Offer ₹0 for households fully inside their Gruha Jyothi entitlement and ₹8 as a pessimistic case. At ₹0 the ranking falls back to price.
- The "within budget" test should use the effective price with offers the household can actually use. A second "list price ≤ ₹12,000" flag would show a genuine no-strings deal.

### Gaps
- No India-specific failure-rate data by brand (for example, from a service-aggregator dataset) was found to turn reliability into rupees.
- The Candy's exact kWh and the Haier 3★ 2026 model's kWh were not retrieved. The TCO figures use band-typical estimates.
