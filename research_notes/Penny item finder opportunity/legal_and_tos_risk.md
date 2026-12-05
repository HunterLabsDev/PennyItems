# Legal, Terms-of-Service and Platform Risk: Home Depot / Lowe's penny-item data business

> Background research only, not legal advice. Compiled 2026-12-05 by a non-lawyer research agent. US law only. A founder should have a US internet/IP attorney review the chosen data-collection approach before launch.
>
> Source-confidence key used below:
> - **[fetched]** = page opened and read in this session (Dec 2026).
> - **[snippet]** = only a search-result excerpt was seen; treat as lower confidence.
> - **[background]** = well-known primary source cited from the researcher's prior knowledge; the URL was NOT opened in this session and should be spot-checked.

## 1. What do the Home Depot and Lowe's Terms of Use say about automated access, scraping, commercial use and trademarks?

### Takeaway
Both retailers' terms cover the website AND mobile app in one document, limit use to personal/non-commercial purposes, and prohibit scraping "in connection with ... sale of products"; Lowe's additionally has an explicit, general anti-robot/spider/data-mining clause and an anti-reverse-engineering clause, while Home Depot's current text has no general robot clause (its only use of "scraping" sits inside the "reseller" definition). Both claim to require prior written permission for any use of their names/logos.

### Cited Findings

**Home Depot** (text extracted from the page's embedded content; copyright line reads "© 2016 – 2025"; no effective/last-updated date found on the page)
- Scope: "This website and mobile app (collectively, the “Site”) and the materials within it are © 2016 – 2025 The Home Depot." — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Use licence: "We grant you permission to view and use this Site and to print individual pages from this Site for your own personal, noncommercial use ... You may not modify, copy (except as set forth in the preceding sentence), distribute, transmit, display, perform, reproduce, publish, license, create derivative works from, transfer or sell any information, material, software, products or services from this Site." — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Load clause: prohibited uses include "Taking any action that imposes an unreasonable or disproportionately large load on our infrastructure." — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Scraping appears only inside the reseller clause: prohibited "Acting as a reseller ... Reseller activities include, but are not limited to: ... (iii) extracting, scraping, mining, copying or otherwise gathering information from this Site in connection with your sale or another party’s sale of products (whether purchased from us or another seller) through any channel to downstream customers." — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- A whole-page text search of the downloaded HTML found zero occurrences of "robot", "spider" or "data min[e/ing]", and zero of "arbitration". — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched; researcher's own string search]
- Assent mechanism claimed: "Your use of this Site constitutes your agreement and acceptance without modification of the notices, terms and conditions set forth herein." (i.e. browsewrap for logged-out visitors). — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Trademarks: "The Home Depot aggressively enforces its intellectual property rights to the fullest extent of the law. The Home Depot’s name, logo, or other The Home Depot formatives may not be used in any way, including in advertising or publicity pertaining to distribution of materials on this Site, without prior, written permission from The Home Depot. The Home Depot prohibits use of our logo as part of a link to or from any external website unless establishment of such a link is approved in advance by The Home Depot in writing. Fair use of The Home Depot’s Trademarks requires proper acknowledgment." — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Venue: Georgia law; "exclusive jurisdiction and venue of the state and federal courts in Fulton County or Cobb County, Georgia". — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Price data caveats: "we do not guarantee that any content is accurate or complete, including price information"; site footer: "Local store prices may vary from those displayed. Products shown as available are normally stocked but inventory levels cannot be guaranteed." — [Home Depot Terms of Use](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- robots.txt (fetched 2026-12-05): applies to `User-agent: *`; no blanket disallow; disallows on-site search (`/s/`, `/*Search?*`), cart/checkout, sign-in, account, `/p/qv/`, `/l/search/*`, `/l/detail/*`, compare and similar; ordinary product pages (`/p/...`) are not disallowed. — [homedepot.com/robots.txt](https://www.homedepot.com/robots.txt) [fetched]

**Lowe's** ("Effective Date: November 9, 2026")
- Scope: the terms govern "Lowes.com ... and any sites, applications, or mobile sites or applications, such as the Lowe’s applications available on your mobile device ... (collectively, the “Site”)"; "Your use of any of the Sites constitutes your unconditional agreement to be bound". — [Lowe's Terms and Conditions of Use](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Code of Conduct, you agree not to: "Modify, adapt, sublicense, translate, sell, reverse engineer, decompile or disassemble any portion of the Site"; "“Frame” or “mirror” any part of the Site without Lowe’s prior written authorization"; "Use any robot, spider, site search/retrieval application or other manual or automatic device or process to retrieve, index, data mine or in any way reproduce or circumvent the navigational structure or presentation of the Site or its contents"; "Harvest or collect information about Site visitors"; "Take any action that imposes an unreasonable or disproportionately large load on Lowe’s infrastructure". — [Lowe's Terms and Conditions of Use](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Reseller clause (near-identical to Home Depot's): reseller activities include "(iii) extracting, scraping, mining, copying or otherwise gathering information from the Site in connection with your sale or another party’s sale of products (whether purchased from Lowe’s or another seller) through any channel to downstream customers." — [Lowe's Terms and Conditions of Use](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Trademarks: "LF, LLC, requires prior written approval for the use of the “Lowe’s and New Gable Mansard Design®” (Lowe’s logo) or any other LF, LLC Trademarks, as part of a link to or from any website. LF, LLC, also requires prior written approval to use the Lowe’s logo, Lowe’s name and any other LF, LLC marks in any form of advertising or any other commercial use." — [Lowe's Terms and Conditions of Use](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Price caveat: "the online price may be different from the in-store prices for the same item and will be exclusive of store-specific sales, discounts, rebates or other markdowns available for in-store purchases." — [Lowe's Terms and Conditions of Use](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- The Lowe's terms contain an informal-dispute-resolution and arbitration section. — [Lowe's Terms and Conditions of Use](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- robots.txt: a plain scripted request on 2026-12-05 returned an Akamai "Access Denied" page instead of the file, i.e. Lowe's edge bot-protection blocks simple non-browser clients even for robots.txt. — [lowes.com/robots.txt](https://www.lowes.com/robots.txt) [fetched; blocked]

### Inferences
- A penny-alert service is not literally a "reseller", but its users often are; a retailer could argue the service gathers information "in connection with ... another party's sale of products". This reading is untested.
- Lowe's terms are materially stricter than Home Depot's on automated access (explicit robot/spider clause; explicit reverse-engineering ban covering the app). On paper, scraping Lowe's is the higher contract-risk activity; Lowe's also blocks basic bots technically.
- Both retailers' own wording says online prices do not reliably reflect store-specific markdowns. That is a product-accuracy problem as well as a legal one: scraped web prices may not reveal penny status at all.
- The trademark clauses are contractual assertions; they do not override trademark law's nominative fair use doctrine (see section 6), but they signal willingness to send demand letters ("aggressively enforces").

### Gaps
- Home Depot's terms page shows no effective date; I could not confirm when the current text was last revised or whether an earlier version had an explicit robot clause.
- Lowe's robots.txt contents could not be read (blocked). Needs a manual browser check.
- I did not locate separate mobile-app EULAs or the app-store listing terms for either retailer's app; the web terms state they cover the apps, but an in-app clickwrap may add terms.
- Neither retailer's developer/affiliate/API programme terms were reviewed (Home Depot's footer links an Affiliate Program; affiliate feeds may be a licensed data route).

## 2. Current state of US web-scraping law for publicly accessible data (as of late 2026)

### Takeaway
Settled-ish: scraping logged-out public pages is very unlikely to be a federal computer crime (CFAA), and raw prices/stock counts are uncopyrightable facts. Unsettled: breach-of-contract exposure from website terms, which has replaced the CFAA as the main weapon and turns on whether the scraper actually assented (accounts, clickwrap, or actual notice such as a cease-and-desist letter).

### Cited Findings
- **Van Buren v. United States (US Supreme Court, 2021)**: narrowed "exceeds authorized access" in the CFAA to entering parts of a system that are off-limits to the user ("gates-up-or-down"), not misuse of data one may access. — [Supreme Court opinion](https://www.supremecourt.gov/opinions/20pdf/19-783_k53l.pdf) [background]; described as the "gates-up-or-down" analysis in [ZwillGen/Legal 500, Sept 2026](https://www.legal500.com/intelligence/united-states/technology/web-scraping-digest-9th-circuit-addresses-agentic-ai) [fetched]
- **hiQ Labs v. LinkedIn, final outcome**: often cited as "scraping public data is legal", but hiQ ultimately lost. LinkedIn won summary judgment on breach of contract in Nov 2022; on Dec 7, 2022 the parties stipulated to a $500,000 judgment against hiQ covering breach of LinkedIn's user agreement, a CFAA violation "based on hiQ’s data collection practices and based on hiQ’s direct access to password-protected pages on LinkedIn’s platforms using fake accounts", California's computer-access law, and trespass to chattels and misappropriation, plus a permanent injunction. — [Privacy World (Squire Patton Boggs), Dec 2022](https://www.privacyworld.blog/2022/12/linkedins-data-scraping-battle-with-hiq-labs-ends-with-proposed-judgment/) [snippet]; [Proskauer](https://www.proskauer.com/blog/hiq-and-linkedin-reach-proposed-settlement-in-landmark-scraping-case) [snippet]. (Older material: 2022.)
- **Meta Platforms v. Bright Data (N.D. Cal., Jan 2024, Judge Chen)**: summary judgment for Bright Data on breach of contract. The court held Meta's terms govern "your use" of its products and "Bright Data did not ‘use’ Facebook and Instagram when it engaged in public logged-off scraping"; also, once Bright Data terminated its accounts Meta could not bind it to the prohibition going forward. — [Farella Braun + Martel](https://www.fbm.com/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/) [snippet]; [Quinn Emanuel client alert](https://www.quinnemanuel.com/media/n23fedyh/client-alert_-meta-v-bright-data-significant-decision-for-web-scraping-industry.pdf) [snippet]
- Meta then dropped its one remaining claim (tortious interference with contract) and waived appeal (Feb 2024), so the ruling is an unappealed district-court decision. — [Law360 case page](https://www.law360.com/cases/63b8bf2c5135aa01e9864a8e/articles) [snippet]
- **X Corp. v. Bright Data (N.D. Cal., May 2024)**: complaint dismissed; the court held X's state-law claims over scraping of public posts were preempted by federal copyright law (X does not own users' content and cannot use contract/tort to create its own exclusion right). — [Skadden, May 2024](https://www.skadden.com/insights/publications/2024/05/district-court-adopts-broad-view) [snippet]
- **Ryanair DAC v. Booking.com (D. Del.)**: in July 2024 a jury found Booking.com violated the CFAA (the claims centred on access to the login-gated "myRyanair" portion of the site) and awarded $5,000; in Jan 2025 Judge Bryson granted judgment as a matter of law for Booking.com because Ryanair "did not meet its burden of proving at least $5,000 of loss attributable to Booking.com, which is a prerequisite to any finding of civil liability under the CFAA." — [Opinion, D. Del.](https://www.ded.uscourts.gov/sites/ded/files/opinions/20-1191_1.pdf) [snippet]; [Cooley](https://www.cooley.com/news/coverage/2025/2025-01-22-cooley-secures-decisive-win-for-bookingcom-in-computer-fraud-and-abuse-act-case) [snippet]
- Ryanair appealed to the Third Circuit; EFF and the Reporters Committee filed amicus briefs in July 2025 arguing the conduct was a policy violation, not "without authorization" access. — [EFF, July 2025](https://www.eff.org/deeplinks/2025/07/ryanairs-cfaa-claim-against-bookingcom-has-nothing-do-actual-hacking) [snippet]; [RCFP](https://www.rcfp.org/briefs-comments/ryanair-v-booking-com/) [snippet]
- **Amazon v. Perplexity (2025-2026), the main new ruling**: Amazon sued in Nov 2025 under the CFAA and California's CDAFA over Perplexity's AI shopping agent; the N.D. Cal. granted a preliminary injunction in March 2026 (likely unauthorised access to password-protected accounts); on Aug 4, 2026 the Ninth Circuit vacated it, holding that the user's browser, not Perplexity, "accessed" Amazon and "it is a tool, not a person for statutory purposes." The court left open different facts/more developer control, did not decide authorisation or the $5,000 loss issue, and the case continues on remand. — [ZwillGen via Legal 500, Sept 2026](https://www.legal500.com/intelligence/united-states/technology/web-scraping-digest-9th-circuit-addresses-agentic-ai) [fetched]
- The Ninth Circuit "expressly noted that its ruling does not prevent Amazon from regulating access through private terms of service", and commentators stress that "other claims (e.g., including contract, copyright, DMCA, and tort theories) may be effective." — [ZwillGen via Legal 500](https://www.legal500.com/intelligence/united-states/technology/web-scraping-digest-9th-circuit-addresses-agentic-ai) [fetched]; same point in [Ropes & Gray, Aug 2026](https://www.ropesgray.com/en/insights/alerts/2026/08/tool-or-intruder-what-amazon-v-perplexity-means-for-agentic-ai-and-the-cfaa) [snippet]
- Trend: AI-driven scraping has produced a new wave of suits, including attempts to use DMCA section 1201 (anti-circumvention) as "CFAA by another name". — [ZwillGen, "How Artificial Intelligence is Shaping Web Scraping Litigation"](https://www.zwillgen.com/alternative-data/how-artificial-intelligence-shaping-web-scraping-litigation/) [snippet]
- **CFAA civil threshold**: a private plaintiff generally needs at least $5,000 of qualifying "loss" in a one-year period. — statute at [18 U.S.C. § 1030](https://www.law.cornell.edu/uscode/text/18/1030) [background]; applied in [Ryanair opinion](https://www.ded.uscourts.gov/sites/ded/files/opinions/20-1191_1.pdf) [snippet]
- **Copyright in price data**: facts are not copyrightable; a compilation is protected only in its original selection/arrangement (Feist v. Rural, 1991). A price, SKU, store number or on-hand count is a fact. Product photos, marketing descriptions and reviews are copyrightable and should not be copied. — [Feist, 499 U.S. 340](https://supreme.justia.com/cases/federal/us/499/340/) [background]
- **Browsewrap vs clickwrap**: courts routinely enforce clickwrap (affirmative "I agree") and are reluctant to enforce pure browsewrap (a footer link) without actual or constructive notice (e.g. Nguyen v. Barnes & Noble, 9th Cir. 2014). Actual knowledge of the terms, for instance after receiving a cease-and-desist letter or after repeatedly using the site as a sophisticated commercial party, can supply assent (e.g. Register.com v. Verio, 2d Cir. 2004). — [Nguyen v. Barnes & Noble](https://law.justia.com/cases/federal/appellate-courts/ca9/12-56628/12-56628-2014-08-18.html) [background]; [Register.com v. Verio](https://law.justia.com/cases/federal/appellate-courts/F3/356/393/603378/) [background]
- **Trespass to chattels**: requires actual impairment of the servers; commentators rate it low-risk for low-volume scraping and a real risk only for aggressive crawling (origin: eBay v. Bidder's Edge, N.D. Cal. 2000). — [webscraping.ai 2026 overview](https://webscraping.ai/blog/is-web-scraping-legal) [snippet; vendor blog, lower authority]
- **State-law claims** commonly pleaded with scraping: state computer-crime statutes (e.g. California CDAFA), unfair competition, misappropriation, unjust enrichment, tortious interference with contract. — CDAFA pleaded in [Amazon v. Perplexity](https://www.legal500.com/intelligence/united-states/technology/web-scraping-digest-9th-circuit-addresses-agentic-ai) [fetched]; misappropriation and trespass in the [hiQ consent judgment](https://www.privacyworld.blog/2022/12/linkedins-data-scraping-battle-with-hiq-labs-ends-with-proposed-judgment/) [snippet]; interference in [Meta v. Bright Data](https://www.fbm.com/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/) [snippet]

### Inferences
- Settled (as far as anything here is): (a) price and inventory facts are not copyrightable; (b) logged-out access to public pages is very unlikely to be CFAA "without authorization" in the Ninth Circuit, and courts nationally are reluctant to stretch the CFAA.
- Open: (a) whether a logged-out scraper is bound by browsewrap terms. Meta v. Bright Data turned on Meta's specific wording ("your use") and is one unappealed district ruling; Home Depot and Lowe's terms are worded as binding on any "use of this Site". (b) How far copyright preemption (X Corp.) protects scrapers when the data is the site owner's own (a retailer's own prices are not user content, so the X Corp. reasoning maps imperfectly). (c) The Third Circuit's answer in Ryanair.
- X Corp.'s preemption logic is weaker for a retailer: preemption applies when the state claim is equivalent to copyright in copyrightable-type content. Retail price facts are not protected by copyright at all, so a contract claim over them may or may not be preempted; this is unresolved.
- Home Depot's Georgia forum clause and Lowe's North Carolina base mean a dispute would likely be outside the scraper-friendlier Ninth Circuit (Eleventh and Fourth Circuits respectively). Favourable California district rulings are persuasive only.
- The realistic exposure for a small startup is not a damages verdict but a cease-and-desist letter followed by IP blocking, and the cost of defending even a weak suit. After a C&D, continued scraping is far riskier because actual notice of the terms is established.

### Gaps
- Outcome of the Third Circuit appeal in Ryanair v. Booking.com: not found; status as of Dec 2026 unknown.
- Later history of X Corp. v. Bright Data after the May 2024 dismissal (amended complaint, any appeal) was not verified.
- I found no reported decision in which Home Depot or Lowe's litigated a scraping claim.
- The Van Buren, Feist, Nguyen and Register.com citations are from background knowledge; URLs were not opened this session.
- Several 2026 "is scraping legal" pages surfaced are vendor marketing blogs (scraping companies); they were not relied on for legal conclusions.

## 3. Does logging in, or reverse-engineering a mobile app's private API, change the risk?

### Takeaway
Yes, substantially. Every scraper-friendly ruling depends on the data being public and accessed logged-out; creating an account or installing the app supplies clear contractual assent, and getting past a login or technical protection is where CFAA, state computer-crime and DMCA anti-circumvention claims become plausible.

### Cited Findings
- Meta v. Bright Data was decided on the premise that there was no evidence of logged-in scraping; the court held the terms did not reach "public logged-off scraping". — [Quinn Emanuel](https://www.quinnemanuel.com/media/n23fedyh/client-alert_-meta-v-bright-data-significant-decision-for-web-scraping-industry.pdf) [snippet]
- hiQ's stipulated CFAA liability was tied to "direct access to password-protected pages on LinkedIn’s platforms using fake accounts". — [Privacy World](https://www.privacyworld.blog/2022/12/linkedins-data-scraping-battle-with-hiq-labs-ends-with-proposed-judgment/) [snippet]
- The Ryanair jury verdict concerned access to the login-gated "myRyanair portion of Ryanair’s website". — [Ryanair opinion (Justia)](https://law.justia.com/cases/federal/district-courts/delaware/dedce/1:2020cv01191/73139/516/) [snippet]
- In Amazon v. Perplexity the district court's injunction rested on likely unauthorised access to "password-protected Amazon accounts". — [ZwillGen via Legal 500](https://www.legal500.com/intelligence/united-states/technology/web-scraping-digest-9th-circuit-addresses-agentic-ai) [fetched]
- Lowe's terms expressly cover its mobile applications and forbid users to "reverse engineer, decompile or disassemble any portion of the Site". — [Lowe's Terms](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Home Depot's terms define "Site" to include the mobile app and limit use to "personal, noncommercial use". — [Home Depot Terms](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Litigants are increasingly pleading DMCA § 1201 (circumvention of technical access controls) against scrapers. — [ZwillGen](https://www.zwillgen.com/alternative-data/how-artificial-intelligence-shaping-web-scraping-litigation/) [snippet]

### Inferences
- Risk ladder (lowest to highest): licensed feed or permission; crowd-sourced user reports; logged-out scraping of public pages at low volume honouring robots.txt; logged-out scraping that evades bot defences (rotating residential proxies, CAPTCHA solving, spoofed headers); calling the app's private API with keys/tokens extracted from the app; scraping while logged in to an account (own, fake or users' accounts).
- Private mobile APIs are the most likely place where store-level price/stock is exposed, but using them typically requires having installed the app (assent to terms), extracting embedded credentials, and defeating protections such as certificate pinning or app attestation. Each of those weakens the "public data, no contract" defence and adds anti-circumvention and computer-access theories.
- The "user is the one accessing" reasoning from Amazon v. Perplexity may help a design where each user's own device queries the retailer for that user's own purposes (a client-side tool), versus a central server harvesting at scale. That holding is preliminary, CFAA-only, and explicitly does not address contract claims.
- Evading IP blocks after being blocked or warned is treated as an aggravating fact in scraping disputes; it undercuts any good-faith narrative.

### Gaps
- No case found that squarely decides liability for calling a retailer's undocumented mobile API without logging in. This is an open question.
- I did not verify what technical protections the Home Depot and Lowe's apps actually use.

## 4. Have retailers sent C&Ds to, sued, or blocked inventory/price checkers (BrickSeek, PopFindr, etc.)?

### Takeaway
I found no public record of a lawsuit or published cease-and-desist by Home Depot, Lowe's, Walmart or Target against BrickSeek, PopFindr or similar tools; the documented retailer response is technical: changing or degrading the data feeds and blocking bots, which breaks the tools without litigation.

### Cited Findings
- In 2022 BrickSeek's Walmart checker stopped working properly: BrickSeek said "a change in the quantity data reporting from Walmart isn’t being updated appropriately" and that some items would show stock status "unknown"; users speculated Walmart had "blocked Brickseek". The article says BrickSeek launched in 2014 and tracked "Target, Walmart, Home Depot, and more". — [The U.S. Sun, 2022](https://www.the-sun.com/money/6272602/walmart-brickseek-shoppers-clearance-best-deals/) [snippet; tabloid source, older material]
- BrickSeek is still operating in Dec 2026, with a live Target inventory checker and paid tiers. — [brickseek.com](https://brickseek.com/) [snippet]; [BrickSeek Target Inventory Checker](https://brickseek.com/target-inventory-checker) [snippet]
- BrickSeek later announced "The Walmart Inventory Checker is back and now live in our Discord", i.e. the feature went away and returned in a different channel. — [BrickSeek Facebook post](https://www.facebook.com/brickseek/videos/the-walmart-inventory-checker-is-back-and-now-live-in-our-discord-you-can-view-s/1635747701091021/) [snippet]
- Community reports describe recurring outages and inaccuracy of third-party checkers. — [Mattel Creations forum](https://community.creations.mattel.com/forums/topic/111826-has-anyone-noticed-that-brickseek-is-not-working-correctly/) [snippet]; [r/legodeal](https://www.reddit.com/r/legodeal/comments/7sp3b8/brick_seek_accuracy_walmart_vs_target/) [snippet]
- Lowe's actively blocks simple automated clients at the network edge (Akamai "Access Denied" on a scripted robots.txt request, 2026-12-05). — [lowes.com/robots.txt](https://www.lowes.com/robots.txt) [fetched; blocked]
- Several penny-item finder sites/apps already operate publicly in 2026 (e.g. scavenger.ai, pennyloot.com), and mainstream deal publishers run Home Depot penny guides. — [scavenger.ai](https://scavenger.ai/blog/home-depot-penny-policy) [snippet]; [PennyLoot](https://www.pennyloot.com/blog/why-home-depot-employees-dislike-penny-shoppers) [snippet]; [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items) [fetched]

### Inferences
- Absence of public litigation is not proof that no demand letters were sent; C&Ds are private and services often comply quietly. The BrickSeek/Walmart episode is consistent with either a deliberate cut-off or an unrelated API change.
- The dominant, proven business risk for a scraping-based product is data-supply fragility (the retailer changes an endpoint or tightens bot defences and the product stops working overnight), more than a court judgment.
- That several penny-finder products operate openly suggests retailers have so far tolerated or not prioritised them, but tolerance can end without notice and offers no legal protection.
- Commercial data vendors openly sell scraped Home Depot data (a structured "home-depot" provider was offered in the research tooling used for this note; no public URL captured). Using such a vendor shifts operational work but, per section 9, not necessarily legal exposure.

### Gaps
- No reliable source found for any C&D or suit by Home Depot or Lowe's against an inventory checker. "None found" after roughly four targeted searches; not exhaustive (no court-docket search was run).
- PopFindr: no information found on any retailer action.
- How BrickSeek actually sources data (scraping vs feeds vs affiliate APIs) is not publicly documented in anything I found.

## 5. Legal position of a purely crowd-sourced model

### Takeaway
A model where shoppers voluntarily report what they personally scanned or bought in a store open to the public is the lowest-risk approach: no access to retailer computers, no website terms to breach, and the facts reported are uncopyrightable; Section 230 gives the platform strong (not total) protection for what users post.

### Cited Findings
- 47 U.S.C. § 230(c)(1): "No provider or user of an interactive computer service shall be treated as the publisher or speaker of any information provided by another information content provider." The immunity does not apply to intellectual-property claims (§ 230(e)(2)) or federal criminal law. — [47 U.S.C. § 230](https://www.law.cornell.edu/uscode/text/47/230) [background]
- Facts (a price observed at a register) are not copyrightable. — [Feist](https://supreme.justia.com/cases/federal/us/499/340/) [background]
- Retailer website terms bind (at most) people using the website/app; both retailers' terms are framed around "use of this Site". — [Home Depot Terms](https://www.homedepot.com/c/Terms_of_Use) [fetched]; [Lowe's Terms](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Home Depot does not publish a customer-facing penny policy; the widely repeated account is that penny-priced items "should have been removed" and that stores "may refuse the sale". — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items) [fetched]; [scavenger.ai](https://scavenger.ai/blog/home-depot-penny-policy) [snippet]

### Inferences
- Residual risks of crowd-sourcing, roughly in order:
  1. **Loss of Section 230 protection for the platform's own content.** Editorial summaries, "verified penny" labels, push-alert text and how-to guides written by the company are its own speech. Courts also deny immunity where a platform materially contributes to unlawfulness of content (Fair Housing Council v. Roommates.com, 9th Cir. 2008) [background, no URL opened].
  2. **Trademark/affiliation confusion** (section 6); Section 230 does not cover IP claims.
  3. **Defamation/trade libel**: low. True statements of price are not defamatory. Risk arises from users naming or filming individual employees ("penny police" videos) or accusing a named store of illegality. User posts are covered by Section 230; company-authored posts are not.
  4. **Inducement theories** (tortious interference, encouraging violation of store policy): weak. Shoppers have no contract with the store that forbids buying an item offered on the shelf, and employee SOPs bind employees, not customers. Risk rises if the app solicits leaks from employees (internal markdown lists, internal SKU systems), which could raise trade-secret and breach-of-duty issues, or coaches users to deceive staff.
  5. **Privacy**: user-submitted photos of receipts (loyalty IDs, partial card numbers), faces of staff/shoppers; and state privacy laws for the app's own user data.
  6. **Employee-submitted data**: an employee posting internal clearance data may breach confidentiality duties; the platform knowingly building on that is riskier than shopper reports.
- The crowd-sourced model also best matches the data reality: retailers' own terms say web prices exclude store-specific markdowns, so in-store scans are the ground truth.

### Gaps
- No case found involving a retailer suing a crowd-sourced deal/price-reporting community. Legal analysis here is by analogy, not precedent.
- Section 230's future scope is politically contested; any 2025-2026 amendments were not researched in this session.
- Whether scanning items with the retailer's own app in-store and reporting the result breaches the app terms' "personal, noncommercial use" limit for the reporting user is untested.

## 6. Trademark: using the names "Home Depot" and "Lowe's"

### Takeaway
Using the plain-text names to truthfully say which store a deal is at is classic nominative fair use and is generally lawful despite the retailers' "prior written permission" language; using their logos, orange/blue trade dress, or the names inside the app's own name, icon or domain is where the legal and app-store risk concentrates.

### Cited Findings
- Home Depot claims its "name, logo, or other The Home Depot formatives may not be used in any way ... without prior, written permission" and adds "Fair use of The Home Depot’s Trademarks requires proper acknowledgment." — [Home Depot Terms](https://www.homedepot.com/c/Terms_of_Use) [fetched]
- Lowe's (via LF, LLC) "requires prior written approval to use the Lowe’s logo, Lowe’s name and any other LF, LLC marks in any form of advertising or any other commercial use." — [Lowe's Terms](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Nominative fair use (Ninth Circuit test from New Kids on the Block v. News America, 1992; applied to domain names in Toyota v. Tabari, 2010): permitted where (1) the product/service is not readily identifiable without the mark, (2) only so much of the mark as is reasonably necessary is used, and (3) nothing suggests sponsorship or endorsement. — [New Kids on the Block, 971 F.2d 302](https://law.justia.com/cases/federal/appellate-courts/F2/971/302/286467/) [background]; [Toyota v. Tabari, 610 F.3d 1171](https://law.justia.com/cases/federal/appellate-courts/ca9/07-55344/07-55344-2010-07-08.html) [background]
- Google Play: "Trademark infringement is improper or unauthorized use of an identical or similar trademark in a way that is likely to cause confusion as to the source of that product. If your app uses another party’s trademarks in a way that is likely to cause confusion, your app may be suspended." Its "Don't" list: "Don't use another party's trademarks, such as logos or brand names without permission and/or in a way that could confuse users." — [Google Play Intellectual Property policy](https://support.google.com/googleplay/android-developer/answer/9888072?hl=en) [snippet of official page]
- Existing products use retailer names in plain text; BrickSeek's site displays retailer logos (e.g. a Target logo image on its homepage). — [brickseek.com](https://brickseek.com/) [snippet]

### Inferences
- Practical limits commonly applied: plain-text names only; no logos, no orange apron/blue gable imagery or colour schemes evoking the retailers; no retailer name in the app name, icon, developer name or primary domain (use it in descriptions/keywords sparingly); a visible disclaimer ("Not affiliated with, endorsed or sponsored by The Home Depot or Lowe's; trademarks belong to their owners"), which also answers Home Depot's "proper acknowledgment" phrase.
- The retailers' permission clauses are website-terms assertions; a party that never agreed to those terms is governed by trademark law, not by the clause. A party that scrapes or holds an account has a weaker position on that point.
- Circuits differ on the nominative-fair-use test (the Ninth Circuit's is the most defendant-friendly); a Georgia or North Carolina forum would apply its own circuit's likelihood-of-confusion approach.
- Other deal apps displaying logos is not evidence that it is safe; it may reflect affiliate-programme licences.

### Gaps
- The nominative fair use case citations are background knowledge; URLs not opened this session.
- No instance found of Home Depot or Lowe's bringing a trademark claim against a deal/penny site.
- Whether either retailer's affiliate programme grants a logo/name licence (and on what conditions) was not checked.

## 7. App store risk (Apple App Store, Google Play)

### Takeaway
App-store review is a more immediate chokepoint than the courts: Apple's Guideline 5.2.2 requires that an app displaying third-party service content be "specifically permitted" by that service's terms, which a scraping-based app cannot show, and both stores act on trademark complaints from brand owners.

### Cited Findings
- Apple Guideline 5.2: "Make sure your app only includes content that you created or that you have a license to use. Your app may be removed if you’ve stepped over the line and used content without permission." — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) [snippet of official page]
- Apple Guideline 5.2.2: "Third-Party Sites/Services: If your app uses, accesses, monetizes access to, or displays content from a third-party service, ensure that you are specifically permitted to do so under the service’s terms of use. Authorization must be provided upon request." — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) [snippet of official page]
- Apple provides a web form for rights-holders to file IP claims against apps. — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) [snippet of official page]
- Developers have long reported scraper-type apps being questioned under 5.2.2. — [r/iOSProgramming thread](https://www.reddit.com/r/iOSProgramming/comments/8saejw/submission_guidelines_scraper_app/) [snippet; anecdotal, older]
- Google Play: "We don’t allow apps or developer accounts that infringe on the intellectual property rights of others (including trademark, copyright, patent, trade secret, and other proprietary rights)." Trademark owners are told to contact the developer, then "submit a trademark complaint through this form." Developers with permission are told to "contact the Google Play team in advance of your submission". — [Google Play Intellectual Property policy](https://support.google.com/googleplay/android-developer/answer/9888072?hl=en) [snippet of official page]
- Google Play also prohibits "apps that mislead users by impersonating someone else." — [Google Play Developer Policy Center](https://play.google/developer-content-policy/) [snippet of official page]

### Inferences
- A crowd-sourced app can truthfully tell Apple review that its content is user-generated and not taken from the retailers' services, which sidesteps 5.2.2. A scraping app has no good answer if asked for authorisation, given that both retailers' terms forbid the activity.
- Apps with user-generated content must also meet the stores' UGC requirements (reporting/blocking tools, moderation, published contact info). This is a compliance cost of the crowd-sourced route. (Apple Guideline 1.2; not opened this session.)
- A retailer complaint to Apple/Google is cheap, fast and needs no lawsuit; store name in the app title or a retailer-like icon makes such a complaint easy to win. A web app/PWA plus email/SMS/push alerts reduces single-point dependence on app stores.

### Gaps
- No documented case found of a specific penny/inventory-checker app being removed from either store at a retailer's request. The risk is inferred from policy text.
- Exact current wording of Apple's UGC guideline (1.2) and Google's UGC policy was not fetched.

## 8. Consumer-side issues: legality of buying penny items, refusals, bans, and misconduct concerns

### Takeaway
Buying an item that rings up at $0.01 is an ordinary lawful purchase if the store completes the sale, but the store is generally free to refuse; penny items are, by the retailers' internal practice, goods meant to have been pulled. Anecdotes of refusals, confiscation at checkout and shoppers being told not to return exist on social media, and the reputational/legal exposure for an app lies in appearing to coach concealment, label-swapping or confrontation.

### Cited Findings
- "Home Depot penny items are clearance items that should have been removed, but weren’t. When clearance items don’t sell at their highest discount, employees are supposed to remove them from the shelves and the system." — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items) [fetched]
- "Do Home Depot employees have to sell you penny items? No, stores may refuse the sale if an item rings up for a penny because it may have been intended for removal before markdown completion. Policies can vary by location." — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items) [fetched]
- The same guide says Home Depot "doesn’t endorse them with an official penny list", advises scanning the item UPC at self-checkout rather than the yellow clearance tag because the tag "may trigger an employee assistance prompt. If that happens, they might take it from you or ring it up for its last clearance price", and tells readers "Don't ask employees where penny items are" and to "stay cool. Don’t get too excited or draw atten[tion]". — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items) [fetched]
- "Home Depot does not advertise a public penny-item program or customer-facing penny policy." — [scavenger.ai](https://scavenger.ai/blog/home-depot-penny-policy) [snippet; competitor blog]
- Employees themselves are unsure of the rule ("I can’t remember the SOP on pennied products. Are they still sellable to customers ... or are they supposed to be immediately ..."), and report penny items ringing up for customers. — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/16c0f8t/are_we_allowed_to_purchase_pennied_products/) [snippet]; [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ftnsng/when_things_ring_up_for_a_penny/) [snippet]
- Anecdotal incident reports (unverified social posts): a manager "saying she can’t sell penny items"; a shopper "told not to come back to a store because of looking/buying penny items"; videos titled "Penny Police takes my items at checkout" and "Employees didn't let me leave with my penny deals". — [Facebook group post](https://www.facebook.com/groups/881114026974681/posts/1650173173402092/) [snippet]; [Facebook group post](https://www.facebook.com/groups/881114026974681/posts/1700130915072984/) [snippet]; [Instagram reel](https://www.instagram.com/reel/DSlZgyNElqF/?hl=en) [snippet]; [Facebook video](https://www.facebook.com/100075468536973/videos/employees-didnt-let-me-leave-with-my-penny-dealsgo-to-hiddenclearancescom-to-fin/1160762029637333/) [snippet]
- "Employees report that penny items are meant to be pulled, and that some managers do not want them sold. It depends on the store." — [PennyLoot](https://www.pennyloot.com/blog/why-home-depot-employees-dislike-penny-shoppers) [snippet; competitor blog]
- Home Depot's online terms reserve the right to correct price errors and cancel orders, and to limit quantities. — [Home Depot Terms](https://www.homedepot.com/c/Terms_of_Use) [fetched]

### Inferences
- General US contract principle (not sourced this session): a shelf or scanner price is ordinarily an invitation to make an offer, and the sale is formed when the store accepts payment; a private retailer may decline a sale for any non-discriminatory reason and may revoke a person's licence to be on the premises, after which returning can be criminal trespass under state law. So "the store must honour the scanned price" is generally wrong.
- Some states have price-accuracy/scanner laws (often cited: Michigan, and various state/local weights-and-measures rules) that give remedies when an item scans HIGHER than the posted price; they do not generally force a sale of goods the store has withdrawn. Needs state-by-state legal check.
- Conduct that crosses into illegality and that an app must never suggest: switching or altering price tags/barcodes (fraud/theft), hiding merchandise to buy later (at minimum a ban-worthy policy violation; can support theft-by-deception narratives when combined with other acts), opening packaging, using self-checkout to deliberately bypass an employee instruction, or refusing to leave when told.
- Existing communities visibly coach low-profile tactics (do not ask staff, use self-checkout, do not draw attention). A company publishing that advice in its own voice is not protected by Section 230 and creates evidence of intent that a retailer could cite. Safer framing: report facts, state plainly that stores may refuse, and tell users to comply with staff.
- Typical community rules worth adopting (inferred from the pattern of complaints, not from a fetched rule set): no hiding items, no tag switching, no arguing with or filming/naming employees, no posting internal employee-only documents, no clearing shelves for resale boasts, accept refusals politely, verify at register only.

### Gaps
- No news-outlet reporting found of formal bans or trespass notices for penny shopping; only self-reported social-media anecdotes, which may be exaggerated for engagement.
- No official Home Depot or Lowe's public statement on penny items was found. Lowe's penny practices were not researched in any depth in this session.
- The actual written rules of the large penny-shopping Facebook groups were not retrieved (login-walled).
- The contract-law and state scanner-law statements are from general knowledge with no source fetched; they need legal verification.

## 9. Practical risk-reduction practices and comparison of the three approaches

### Takeaway
Ranked by exposure, lowest first: (1) crowd-sourced reports, (2) licensed/affiliate or vendor-supplied data with contractual indemnity, (3) careful logged-out scraping of public pages, (4) private-API or logged-in scraping, which should be avoided. Whatever the approach, the standard hygiene is: no logins, no circumvention, facts only, clear non-affiliation, a company entity, and a plan to comply quickly with a cease-and-desist.

### Cited Findings
- Logged-off, public-only access was the decisive fact for Bright Data. — [Quinn Emanuel](https://www.quinnemanuel.com/media/n23fedyh/client-alert_-meta-v-bright-data-significant-decision-for-web-scraping-industry.pdf) [snippet]
- Using a third party to do the scraping did not stop a claim in Ryanair v. Booking.com: the complaint alleged defendants acted "either directly or through their vendors", and the jury considered whether Booking.com "induced a third party to access" the gated site. — [Ryanair opinion (Justia)](https://law.justia.com/cases/federal/district-courts/delaware/dedce/1:2020cv01191/73139/516/) [snippet]
- Meta's last surviving claim against Bright Data was tortious interference with contract, a theory aimed at those who cause others to breach terms. — [Farella Braun + Martel](https://www.fbm.com/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/) [snippet]
- Server load matters to both contract and tort theories: both retailers prohibit imposing "an unreasonable or disproportionately large load" on their infrastructure. — [Home Depot Terms](https://www.homedepot.com/c/Terms_of_Use) [fetched]; [Lowe's Terms](https://www.lowes.com/l/about/terms-and-conditions-of-use) [fetched]
- Home Depot's robots.txt publishes specific disallowed paths (search, cart, account) and a sitemap, giving a concrete compliance baseline for any crawler. — [homedepot.com/robots.txt](https://www.homedepot.com/robots.txt) [fetched]
- CFAA civil claims need $5,000+ of qualifying loss, which low-volume polite scraping is unlikely to generate. — [Ryanair opinion](https://www.ded.uscourts.gov/sites/ded/files/opinions/20-1191_1.pdf) [snippet]
- Home Depot runs an affiliate programme (linked from its site footer), a possible permissioned channel for product data and name use. — [Home Depot Terms page footer](https://www.homedepot.com/c/Terms_of_Use) [fetched]

### Inferences
**Approach comparison**

| Approach | Main legal theories against you | Platform/operational risk | Overall |
|---|---|---|---|
| Crowd-sourced shopper reports | Trademark (if careless); own-content liability; UGC moderation duties | Low; no dependence on retailer systems; satisfies Apple 5.2.2 | Lowest |
| Third-party data API / vendor | Tortious interference or agency theories if vendor scrapes in breach of terms; vendor's assurances may be worthless | Vendor feed can break when the retailer changes defences; may not include store-level penny prices | Medium; depends on the vendor's data rights and an indemnity |
| Own logged-out scraping of public web pages | Breach of contract (browsewrap, stronger after a C&D); Lowe's explicit robot clause; trespass if heavy | High fragility (Lowe's already blocks bots); Apple 5.2.2 problem | Medium to high |
| Private mobile API / logged-in scraping | Contract (clear assent), CFAA/state computer-crime, DMCA § 1201, plus all of the above | Highest fragility and worst facts if sued | Avoid |

**Practices commonly used by data businesses in this space**
- Access: never log in or create accounts for collection; never use users' credentials; do not defeat CAPTCHAs, IP blocks, certificate pinning or app attestation; honour robots.txt; identify the crawler honestly; throttle hard (off-peak, cached, minimal requests); stop immediately on a block or written objection.
- Content: store and publish facts only (SKU/UPC, price, store number, timestamp, reporter); do not copy product photos, descriptions or reviews; use user-taken photos with a licence grant in your own terms.
- Sourcing: prefer permissioned channels (affiliate programme feeds, official APIs, written licence); if buying from a data vendor, get written warranties on how data is collected (logged-out, public, compliant) and an indemnity, and recognise the indemnity is only as good as the vendor.
- Brand: plain-text names only, no logos/trade dress, no retailer names in app name/icon/domain, prominent non-affiliation disclaimer.
- Corporate/legal: operate through an LLC or corporation (limits personal liability but does not shield a founder from personal torts or contracts personally assented to, e.g. via a personal retailer account); publish Terms of Service with community rules, accuracy disclaimers ("prices unverified; stores may refuse sale; follow staff instructions"), a user-content licence and a repeat-infringer policy; register a DMCA designated agent with the US Copyright Office to qualify for the § 512 safe harbour for user uploads; publish a privacy policy; consider media/cyber liability insurance.
- Community rules: ban advice on hiding items, tag switching, deceiving or harassing staff; ban employee leaks of internal documents; provide report/takedown tools (also needed for app-store UGC rules).
- Response plan: decide in advance that a retailer cease-and-desist will be answered through counsel and that any scraping of that retailer stops while it is assessed. Continuing after actual notice is what turns weak claims into strong ones.

### Gaps
- Whether any third-party data API actually exposes store-level penny pricing for Home Depot or Lowe's, and under what data-rights representations, was not investigated here (likely covered by another researcher).
- Terms of the Home Depot and Lowe's affiliate programmes (permitted uses of price data and names) were not reviewed.
- DMCA designated-agent mechanics and LLC liability limits are stated from general knowledge; no source fetched this session.
- No attorney has reviewed this note; several conclusions rest on district-court rulings from California that do not bind courts in Georgia or North Carolina.
