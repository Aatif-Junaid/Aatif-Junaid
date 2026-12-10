# Appliance tracker assumptions audit: pricing, timing and data collection (Bangalore, Dec 2026)

Research date: 2026-12-10. All dates are marked **[ANNOUNCED]** (confirmed by retailer or multiple outlets) or **[EXPECTED]** (inferred from past patterns). Fewer than 20 tool calls were used, so some questions were only partly answered; these are listed under Gaps.

## 1. Bank offers and "price after offers" (assumption a)

### Takeaway
Bank offers on Amazon.in and Flipkart depend on the card, the bank and the payment mode. They have minimum transaction values and fixed rupee caps, and they often pay more on EMI than on a full swipe. Co-brand card cashback, such as Flipkart Axis, arrives on a later statement and is not an instant discount. Using "best bank offer on the page" as one effective price overstates the saving for a buyer who does not hold that card. The tracker should rank by list price (or list price minus coupons available to anyone). It should show bank offers separately, filtered to the cards the buyer actually holds, and model each offer's cap and minimum value.

### Cited Findings
- Amazon bank offers have minimum transaction thresholds. Examples: one Standard Chartered Amazon offer required at least INR 12,000 for credit-card EMI; Axis listed "10% instant discount on minimum transaction of INR 5,000, maximum discount of INR 750 on full swipe and INR 1,000 on EMI" — [Standard Chartered T&C](https://www.sc.com/in/terms-and-conditions/amazonfeb); [Axis Amazon offer T&C](https://www.axisbank.com/docs/default-source/default-document-library/amazon-offer-tc-17-06-25.pdf)
- Caps are fixed rupee amounts that vary by bank and payment mode. Examples: an Amex EMI offer capped at ₹2,000; an ICICI debit-card EMI offer capped at Rs 1,250 per card — [Amex Amazon T&C](https://www.americanexpress.com/content/dam/amex/en-in/benefits/Amazon_TnCs.pdf); [ICICI Amazon EMI offer](https://icicibank.com/offers/amazon-emi-offer.page)
- On a TV costing about ₹40,000 or more, a "10% off" offer capped at ₹750 to ₹2,000 is really worth about 2 to 5%. This is an inference from the caps above.
- On No Cost EMI, the bank charges the full interest and the merchant gives an instant discount equal to that interest. This makes the EMI interest-neutral, but it is not a price reduction. Some bank offers say they stack with Exchange and/or No Cost EMI — [Amex Amazon T&C](https://www.americanexpress.com/content/dam/amex/en-in/benefits/Amazon_TnCs.pdf); [ICICI Amazon offer](https://icicibank.com/offers/credit-n-debit-card-ofr/amazon-great-indian-sale-offer)
- Exclusions: Axis says the instant discount does not apply if part of the payment uses Amazon Pay Balance. ICICI excludes downpayment EMI. IndusInd claws back the discount from the refund if the order is cancelled. ICICI warns that foreclosure charges apply even if the EMI is cancelled within 15 days — [Axis](https://www.axisbank.com/docs/default-source/default-document-library/amazon-offer-tc-17-06-25.pdf); [IndusInd](https://www.indusind.bank.in/in/en/personal/offer-tnc/amazon-credit-card-emi-offer.html); [ICICI](https://icicibank.com/offers/amazon-emi-offer.page)
- Festive-sale bank offers are card-specific. In Flipkart Big Billion Days 2026, Axis and ICICI cards got "up to 10%" instant discount — [91mobiles](https://www.91mobiles.com/hub/flipkart-big-billion-days-sale-2026-date-offers-revealed/); [Gizbot](https://www.gizbot.com/deal-of-the-day/flipkart-big-billion-days-2026-confirmed-sale-dates-bank-offers-and-early-access-shopping-details-014-128565.html)
- Flipkart Axis Bank co-brand card: 5% cashback on Flipkart. It is **credited on the next statement, not at checkout**. EMI transactions and purchases converted to EMI are **excluded**, and cashback is reversed if a purchase is converted to EMI — [Flipkart cashback T&C](https://flipkart.com/pages/cbc-cashback-product-tnc)
- Conflict on caps: Flipkart's T&C page still says "There is no limit on earnings of cashback". Axis's own revision (effective 20 June 2025) and third-party coverage report a cap, cited as 5% capped at ₹4,000 per quarter — [Flipkart T&C (appears stale)](https://flipkart.com/pages/cbc-cashback-product-tnc); [Axis revised T&C](https://www.axis.bank.in/docs/default-source/default-document-library/cashback-tncs---final.pdf); [Business Standard](https://www.business-standard.com/amp/finance/personal-finance/flipkart-axis-bank-credit-card-key-changes-in-fees-surcharges-cashback-125013100363_1.html); [DesiDime](https://www.desidime.com/news/flipkart-axis-devaluation-4000-capping-no-lounge-access-more)
- The Flipkart co-brand offer excludes Card-on-Delivery orders. It was reported paused from 16 to 23 January 2026, which was the Republic Day sale window — [BankBazaar](https://www.bankbazaar.com/flipkart-credit-card-offers.html)
- Digit warns that a festive listing can show the MRP, sale price, bank discount, coupon value, cashback and exchange bonus side by side. Judging each saving separately can make the deal look better than it is — [Digit](https://www.digit.in/features/home-appliances/stay-safe-while-chasing-festive-sale-online-7-things-to-check-before-during-and-after-you-buy.html)

### Inferences
- Refinement: store `list_price`, `coupon_any_user`, and a list of `bank_offers[{bank, card_type, mode: full_swipe|EMI, pct, cap, min_txn, instant|cashback}]` as separate fields. Compute `effective_price_for_buyer` using only the cards the buyer holds (a config list), and only full-swipe offers unless the buyer opts into EMI. Rank and run budget checks on list price, and show the buyer's effective price next to it.
- Cashback paid on a later statement (co-brand cards, Amazon Pay ICICI) should be shown as "post-purchase cashback" and kept out of the price at checkout.
- A daily read of "best bank offer" from a product page is unreliable anyway. Offers often show only at checkout and change by card BIN.

### Gaps
- I did not verify current (Dec 2026) SuperCoins redemption rules or the cap on SuperCoins at checkout.
- I did not verify the Amazon Pay ICICI card terms for 2026, or whether coupons need login or Prime.

## 2. MRP inflation and whether "% off MRP" is meaningful (assumption b, "Good offer" rule)

### Takeaway
"% off MRP" is a weak signal. MRP is a ceiling set by the manufacturer, and listings routinely show 40 to 50% off. From **1 January 2027**, India's amended e-commerce rules require any announced price reduction to show a "prior price", defined as the lowest price in the preceding 30 days. That makes a "30-day low" reference better than MRP. The "≥40% off MRP = Good offer" rule should be dropped or downgraded.

### Cited Findings
- The Consumer Protection (E-commerce) (Amendment) Rules, 2026 were reported as notified on about 10 September 2026, in force **1 January 2027**. Where a price reduction is announced, "the reduced price and prior price must both be displayed". Prior price means "the lowest price at which the goods or services were offered during the 30 days preceding the announcement" — [MediaNama](https://www.medianama.com/2026/09/223-consumer-protection-ecommerce-amendment-rules-2026/); [Storyboard18](https://www.storyboard18.com/advertising/india-tightens-ecommerce-rules-targets-dark-patterns-and-pricing-ws-l-110476.htm); [StartupFeed](https://startupfeed.in/e-commerce-rules-2026-prior-price-dark-pattern-audit/)
- The same rules make the CCPA's 2023 Dark Patterns Guidelines binding. They require an annual self-audit and a displayed certificate of compliance. The 2023 guidelines list 13 dark patterns, including drip pricing and false urgency — [MediaNama](https://www.medianama.com/2026/09/223-consumer-protection-ecommerce-amendment-rules-2026/); [Deccan Herald](https://www.deccanherald.com/amp/story/india%2Fgovernment-cracks-down-on-dark-pattern-of-e-commerce-3752936)
- The MediaNama summary does not mention MRP or bank or conditional offers. The rules as reported do not regulate a "price after offers" display — [MediaNama](https://www.medianama.com/2026/09/223-consumer-protection-ecommerce-amendment-rules-2026/)
- Example of a large MRP gap: during BBD 2026, a Samsung 9 kg front-load washer was listed at ₹29,249 against an MRP of ₹50,990, about 43% off MRP. That is a typical everyday-style gap, not an exceptional one — [Outlook India](https://www.outlookindia.com/xhub/featured-insights/flipkart-big-billion-days-2026-biggest-deals-of-the-year)
- One report says the CCPA penalised Zepto for drip pricing and basket sneaking. It came from a weakly identified source and is unconfirmed — [search summary; see Deccan Herald](https://www.deccanherald.com/amp/story/india%2Fgovernment-cracks-down-on-dark-pattern-of-e-commerce-3752936)

### Inferences
- Refinement: replace "Good offer if ≥40% off MRP" with "Good offer if the price is at or below the platform's displayed 30-day prior price (after 1 Jan 2027) or the tracker's own 30-day low". Without history, show "no history, MRP discount is not a reliable signal".
- After 1 Jan 2027, the tracker can scrape the platform's strike-through "prior price" as a regulated 30-day-low proxy, which partly fixes the "no history" problem.

### Gaps
- I did not read the official gazette text. Details come from news reports, so check them against egazette.gov.in.
- I did not find specific CCPA enforcement orders about fake MRP on TVs or appliances.

## 3. Sale calendar: 2026 actuals and 2027 expectations (assumption c)

### Takeaway
No 2027 Republic Day sale dates had been announced as of 10 Dec 2026. Going by 2026, expect Amazon to start about 16 January and Flipkart about 17 January, with one day of early access for members. Festive sales (October) are generally the deepest window for TVs, fridges and washers. January is a smaller clearance window, mainly for last year's models.

### Cited Findings
- **Amazon Great Republic Day Sale 2026 [ANNOUNCED, past]:** started 16 January 2026 and ended 22 January (Amazon Business events page). The 2025 edition started 13 January — [Amazon India](https://www.aboutamazon.in/news/retail/amazon-great-republic-day-sale-2026); [Amazon Business](https://business.amazon.in/en/events/great-republic-day-sale)
- **Flipkart Republic Day Sale 2026 [ANNOUNCED, past]:** 17 to 26 January 2026, with early access for Plus and Black members on 16 January — [Trak.in](https://trak.in/stories/flipkart-announces-republic-day-sale-2026-on-smartphones-appliances-starts-january-17/); [India TV](https://www.indiatvnews.com/technology/news/flipkart-republic-day-sale-2026-starts-january-17-huge-discounts-expected-on-iphones-samsung-and-more-2026-01-10-1025290)
- **2027 Republic Day sales [EXPECTED]:** no official dates found. One GrabOn page lists "17th to 26th January 2027" under a 2026 label, so it is unreliable. In 2026, Flipkart confirmed its dates around 10 January — [GrabOn](https://www.grabon.in/indulge/shopping-tips/flipkart-upcoming-sales/); [Amazon search summary, no 2027 announcement](https://www.aboutamazon.in/news/retail/amazon-great-republic-day-sale-2026)
- **Amazon Great Indian Festival 2026 [ANNOUNCED, past]:** started 8 October 2026, with Prime early access reported from 7 October. No end date was published in the sources found — [Amazon India](https://www.aboutamazon.in/news/retail/amazon-great-indian-festival-2026-dates); [Outlook Business](https://www.outlookbusiness.com/corporate/amazon-great-indian-festival-2026-to-begin-october-8-prime-members-to-get-up-to-10-extra)
- **Flipkart Big Billion Days 2026 [ANNOUNCED, past]:** started 9 October 2026, with early access on 8 October. The end date conflicts (one source says 18 October, another says it was not announced) — [YourStory](https://yourstory.com/2026/10/flipkart-big-billion-days-sale-oct-9-myntra-cleartrip-announce-similar-sales); [Digit](https://www.digit.in/news/general/flipkart-big-billion-days-2026-date-offers-and-more-details.html)
- Seasonality: guides call the festive season (Sept to Nov) the best time for refrigerators and TVs. January is mainly clearance of last year's models. Summer sales are also cited for fridges. Prices tend to rise just after a sale ends — [Bajaj Finserv](https://www.bajajfinserv.in/best-time-to-buy-refrigerator); [Analytics Insight](https://www.analyticsinsight.net/refrigerators/best-time-to-buy-a-refrigerator-in-india-deals-discounts-and-offers); [GrabOn sale guide](https://www.grabon.in/indulge/shopping-tips/indias-biggest-sale-seasons-shopping-guide/)
- Black Friday (late November) is emerging as an appliance sale season in India — [MySmartPrice](https://www.mysmartprice.com/gear/refrigerators/refrigerators-features/black-friday-becomes-a-serious-appliance-season-in-india-as-premium-demand-rises/)

### Inferences
- Refinement: keep a calendar with fields `{event, retailer, start, end, status: announced|expected, source}`. Check it weekly and flip status from expected to announced when it changes. Currently due within 60 days of 10 Dec: Republic Day sales, expected about 13 to 17 January 2027 to about 22 to 26 January.
- Other expected windows to include, all inferred from typical patterns and not announced: Holi (March), summer and Amazon summer sale (April to May, relevant for the fridge), Prime Day (July), and the festive window (late September to October 2027).
- The "Wait" rule should weight the sale type. A January sale is a moderate signal for 2026-model TVs (clearance before new models around Q2). The festive window is the strongest. Most sources are blogs or lender content, so confidence is moderate.
- The Flipkart Axis offer was paused during the 2026 Republic Day window. Card-specific sale offers can disappear during a sale, which makes "wait for sale" less certain for a given card holder.

### Gaps
- I did not find quantitative data comparing January and October discount depth for TVs, fridges and washers.
- I did not verify the timing of TV model-year launches in India (for example, Samsung and LG 2027 lineups).
- I did not find Croma, Reliance Digital or Vijay Sales event calendars for 2027.

## 4. Price-history services: coverage and what "lowest price" means (assumption d)

### Takeaway
pricebefore.com officially covers Amazon.in, Flipkart, Myntra and Nykaa, with some Croma category pages. It records listed prices without bank offers, which suits a list-price rule. Keepa covers Amazon.in only. price-history.in tracks Amazon, Flipkart and Croma daily. BuyHatke claims Reliance Digital and 100+ stores. pricehistory.app covers Amazon and Flipkart. No service was confirmed for Vijay Sales.

### Cited Findings
- pricebefore.com describes itself as a free price tracker for India covering Amazon.in, Flipkart, Myntra and Nykaa. Croma category pages exist, such as Croma coffee makers. Prices are shown as listed, before card or bank offers — [PriceBefore About](https://www.pricebefore.com/help/about/); [PriceBefore Croma page](https://www.pricebefore.com/coffee-makers/croma)
- price-history.in records prices at Amazon.in, Flipkart and Croma every day for tracked products, with 12 months of history and the lowest price — [price-history.in](https://price-history.in/); [About](https://price-history.in/page/business)
- Keepa supports Amazon India, along with US, DE, UK and others — [Keepa Chrome listing](https://chrome.google.com/webstore/detail/keepa-amazon-%20price-tracke/neebplgakaahbhdphmkckjjcegoiijjo?hl=en); [Sunday Guardian](https://sundayguardianlive.com/?p=161955)
- BuyHatke is listed as covering Amazon India, Flipkart, Myntra, Reliance Digital and 100+ stores — [Sunday Guardian roundup](https://sundayguardianlive.com/?p=161955)
- pricehistoryapp.com and pricehistory.app (AI Price History) cover Amazon and Flipkart, with charts and alerts — [pricehistoryapp Flipkart](https://pricehistoryapp.com/flipkart-price-history); [YourStory](https://yourstory.com/companies/aipricehistory)

### Inferences
- Refinement: label any outside "lowest price" as a list-price low that excludes bank offers. Use pricebefore.com or pricehistoryapp for Flipkart, Keepa for Amazon.in, and price-history.in for Croma. Reliance and Vijay Sales have no reliable outside history, so they rely on the tracker's own log.
- Outside lows often come from sale days, such as flash and lightning deals. "Within 5% of the all-time low" is therefore stricter outside sale periods.

### Gaps
- I did not confirm whether these sites redistribute data under ToS, or whether they have APIs. Smartprix price-history coverage was not verified.

## 5. Is "within 5% of the lowest known price" a sensible buy signal? (assumption b)

### Takeaway
I found no published Indian study on price dispersion or volatility for appliances. The evidence above shows that big drops cluster in sale events and are often card-specific. Prices rise after sales. A fixed 5% band against an all-time low that may be sale-only, or fake, will rarely trigger outside sales. Use a 30- or 90-day low and a sale-aware threshold instead.

### Cited Findings
- Prices after a sale ends tend to be higher, and guides advise waiting a few weeks — [search summary of buying guides; Bajaj Finserv](https://www.bajajfinserv.in/best-time-to-buy-refrigerator)
- Regulation now defines the reference price as the 30-day low (from 1 Jan 2027) — [MediaNama](https://www.medianama.com/2026/09/223-consumer-protection-ecommerce-amendment-rules-2026/)

### Inferences
- Suggested rule: "Buy now" if list price ≤ the 90-day low × 1.03, or if the buyer's card-specific effective price ≤ the all-time list low. "Wait" if more than 7% above the 90-day low and an *announced* sale is within 45 days, or an *expected* one within 30 days. Keep both thresholds configurable. These numbers are judgement calls, not evidence-based.
- Track per-store lows separately and compare like-for-like model numbers. Appliance SKUs differ by colour, year and variant.

### Gaps
- I found no quantitative data on how prices of Indian TVs, fridges or washers move over a year.

## 6. Legitimate data access when sites block automated reads (assumption e)

### Takeaway
Amazon has deprecated PA-API 5 and replaced it with the Creators API, which needs new credentials and an active Associates account (with sales-based eligibility). The Flipkart Affiliate API still has versioned Product Feed and Search endpoints (v1.0), and only the unversioned endpoints are deprecated. Both are the ToS-compliant route compared with scraping. Croma, Reliance Digital and Vijay Sales have no public API, so use the retailers' own alerts or third-party trackers.

### Cited Findings
- Amazon's documentation: PA-API 5 is deprecated and replaced by the Creators API "with the same functionality… enhanced authentication". Dates conflict: deprecation on 30 April 2026 versus 15 May 2026, which one developer reconciles as migration cutoff versus endpoint retirement. Old keys do not work — [Amazon deprecation page](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/paapiv5-deprecation); [Migration guide](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/migrating-to-creatorsapi-from-paapi); [DEV write-up](https://dev.to/th3nate/amazon-pa-api-v5-is-shutting-down-april-30-2026-here-is-what-changes-at-the-auth-layer-22ek)
- PA-API had an India locale (webservices.amazon.in). Credentials are tied to Associates eligibility and may stop working if the account loses eligibility — [PA-API India locale](https://webservices.amazon.ca/paapi5/documentation/locale-reference/india.html); [sign-up](https://webservices.amazon.ca/paapi5/documentation/troubleshooting/sign-up-as-an-associate.html)
- Flipkart Affiliate API: unversioned Product, Delta Feed and Search endpoints are deprecated, and versioned `/1.0/feeds/...` endpoints replace them. Feed URLs expire within 10 hours, and the rate limit is 20 calls per second per affiliate — [Flipkart changelog](https://affiliate.flipkart.com/api-docs/af_changelog.html); [Product API reference](https://affiliate.flipkart.com/api-docs/af_prod_ref.html); [FAQ](https://affiliate.flipkart.com/api-docs/af_faq.html)

### Inferences
- Refinement: for Amazon, use the Creators API if the user has or can get Associates eligibility. Otherwise fall back to Keepa (paid API) or user-run alerts. For Flipkart, use the Affiliate API v1.0 (search by keyword or product). The affiliate API returns seller price and MRP, but probably not bank offers.
- The "not checked" handling is correct, but the tracker should still show the last known price with a timestamp, and outside history where available, instead of no old price at all. The stale data should be labelled.
- Do not work around 403, 429 or 503 responses with rotating proxies or headless evasion. It likely breaches retailer terms of use. This is an inference, since I did not read the ToS texts.

### Gaps
- I did not confirm whether the Flipkart affiliate API is still issuing keys to new affiliates in 2026, or what the Creators API minimum-sales thresholds are for India.
- I did not review the retailers' ToS texts on automated access.

## 7. Pincode delivery, installation and exchange (assumption f)

### Takeaway
Flipkart product pages show a "Delivery Check: Enter pincode" widget with delivery and "Installation & Demo" dates, without login. Installation is usually free, but TV wall mounts often cost extra, and complaints describe upselling. I found nothing on Croma or Reliance policies or exchange values.

### Cited Findings
- Flipkart listings show Installation & Demo as Free by a date, done by an authorised engineer (TCL washer example). A Mi TV listing charges extra for the wall mount (Rs 399 for 32") — [Flipkart TCL washer](https://www.flipkart.com/tcl-7-kg-fully-automatic-front-load-in-built-heater-white/p/itm15d6239f88475); [Mi Installation & Demo](https://www.flipkart.com/mi-installation-demo/p/itme63236767f531)
- LG's free basic installation covers placement, inlet and outlet fitting, and a test run, but no plumbing (LG Malaysia page, given as an analogue) — [LG](https://www.lg.com/my/basic-installation)
- Consumer complaints report installers asking buyers to buy stands, filters or wall mounts despite "free installation" — [ConsumerComplaints](https://www.consumercomplaints.in/flipkart-flipkart-jeeves-team-not-coming-to-installing-purchased-tv-and-demandding-to-purchase-unnecessary-things-for-installation-c3427622); [ConsumerComplaints 2](https://www.consumercomplaints.in/flipkart-tvinstallation-costs-c2797761)

### Inferences
- Refinement: add a `delivery_verified` flag per store and SKU. Set it with a manual or occasional pincode check. Add a fixed "landed cost" adder: wall mount ~₹400 to ₹1,500 for a 55" TV, and a stand or inlet for the washer. Mark these as estimates.
- Exchange offers should be shown separately and never folded into the effective price, the same as bank offers.

### Gaps
- Croma, Reliance Digital and Vijay Sales pincode-check and installation policies were not researched within the call budget.
- I found no typical exchange-bonus values for Bangalore.
