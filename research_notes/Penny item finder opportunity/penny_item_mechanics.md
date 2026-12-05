# Penny item mechanics at Home Depot and Lowe's (US, state as of early December 2026)

Reading notes for the report writer:

- **Evidence labels used below.** [CONFIRMED-ISH] = multiple independent sources agree, including employees. [EMPLOYEE CLAIM] = self-identified employees on Reddit, unverifiable. [COMMUNITY LORE] = shopper blogs/groups. [VENDOR CLAIM] = a company that sells a penny/clearance finder and has a commercial interest in the claim.
- **Neither retailer has published anything.** No official Home Depot or Lowe's statement, policy page or press comment on penny items was found. Everything "internal" below is second-hand.
- **Source bias.** Most detailed 2026 guides (PennyCentral, PennyLoot, Scavenger, myStoreAlert, DealHawk, Penny app) are written by companies or sites that run penny/clearance finders. They are useful on mechanics but motivated to say the problem is solvable.
- **Reddit access.** Reddit threads were read in full via a comments API (top-level comments only, first page). Where only a search-result snippet was seen, it is marked "(snippet only)".
- Dates on Reddit comments are given so the writer can separate 2025 from 2026 statements.

## 1. Home Depot: clearance markdown cycle, what $0.01 means internally, and store policy on selling

### Takeaway
A Home Depot penny price is the terminal step of the clearance cadence: an inventory/accounting flag telling the store to pull the SKU and disposition it ("ZMA" it: destroy, return to vendor, or ship to a liquidation/returns centre), not a sale price. Policy on selling one that reaches the register is contested among employees, but several 2026 employee comments and PennyCentral say a corporate communication around May 2026 told stores to sell a penny item the customer already has in hand, while still forbidding staff from fetching one.

### Cited Findings

**What the penny means internally**
- [EMPLOYEE CLAIM, 2025-09] The penny is "the final step of the clearance process used to remove product from the stores inventory. Once it goes to a penny, it must be removed from the sales floor and taken to receiving. The product will be ZMA'd... directions will be given on what to do with the product. Directly ship to vendor, ship to the RLC or destroy in store." — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- [EMPLOYEE CLAIM, 2025-07, 171 upvotes] "It's an accounting and inventory strategy. You take all the markdown over time but still keep the .1 so the item stays on your inventory until the store dispositions it properly." — [r/HomeDepot "Can anyone explain the penny sku"](https://www.reddit.com/r/HomeDepot/comments/1mav459/can_anyone_explain_the_penny_sku/)
- [EMPLOYEE CLAIM, 2025-07] The accounting reason: the clearance markdowns are a "buyer's markdown" that hits the corporate merchant's P&L, whereas an in-store ZMA hits the store's P&L, "so clearancing product down to a penny allows stores to get rid of discontinued SKUs without really impacting their P&L." — [r/HomeDepot "Can anyone explain the penny sku"](https://www.reddit.com/r/HomeDepot/comments/1mav459/can_anyone_explain_the_penny_sku/)
- [EMPLOYEE CLAIM, 2025-09] "You can ZMA 100 units as damaged and lose one dollar." — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- [EMPLOYEE CLAIM, 2025-07] Vendor side: "Vendors buy them back for a penny. Most just say to destroy at the store. Some will pay to have you ship it back to them." A return-desk employee in the same thread says they "are supposed to be RTV and sent back to manufacturer for money. Not for sale." — [r/HomeDepot "Can anyone explain the penny sku"](https://www.reddit.com/r/HomeDepot/comments/1mav459/can_anyone_explain_the_penny_sku/)
- [EMPLOYEE CLAIM, 2025-09, self-described vendor] Vendors typically fund the markdown; "Every few weeks, the retail price will be reduced... If it hasn't sold after a certain number of weeks, it reaches a penny, at which point the store is supposed to remove it from the shelf and follow the instructions on what to do with it." — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- [COMMUNITY/VENDOR] Pulled penny items go to Receiving, then: destroyed in the trash compactor, returned to vendor for credit, sent to overstock resellers, or (fewer) donated at the store manager's discretion. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] The associate handheld ("First Phone", a Zebra device) shows a penny SKU with the $0.01 price, an "Exiting SKU" note, on-hand counts, overhead locations and sometimes "No Home Location Found" (PennyCentral shows a photo of such a screen). — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] "ZMA" handwritten on a box is not a guarantee the item is a penny. — [PennyCentral guide](https://www.pennycentral.com/guide)

**Who is responsible for pulling, and how often**
- [EMPLOYEE CLAIM, 2026-06] MET (the merchandising execution team) has first responsibility: "During bit when a price change comes down making a sku a penny the met associate doing the price changes should be emptying the shelf and any other locations, including crawling to the back of the shelf." Store associates who later come across one are also supposed to remove it. — [r/HomeDepot "Penny sku sop ?"](https://www.reddit.com/r/HomeDepot/comments/1tvv2dd/penny_sku_sop/)
- [EMPLOYEE CLAIM, 2026-06] Department supervisors "are tasked with finding their penny skus every Monday." — [r/HomeDepot "Why does HQ allow penny items to go through register?"](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIM, 2026-06] "THD stores get 4 months in advance knowledge that an item is going to be dropped to a penny." — [same thread](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIM, 2025-07] "There is a clearance report and the DH should be checking it to pull the product before we can't RTV it... if they are sold they come out on another report which looks bad to the store." — [r/HomeDepot "Can anyone explain the penny sku"](https://www.reddit.com/r/HomeDepot/comments/1mav459/can_anyone_explain_the_penny_sku/)
- [EMPLOYEE CLAIM, snippet only] "The MET team is supposed to pull those every morning." — [r/HomeDepot "Customer asked me to bring down this Penny SKU"](https://www.reddit.com/r/HomeDepot/comments/1s69m69/customer_asked_me_to_bring_down_this_penny_sku/). Note this conflicts with the "every Monday" claim above; cadence probably differs by role and store.

**Markdown cadence and price endings**
- [COMMUNITY LORE] Classic ending code: .06 = 25% off, .04 = 50% off, .03 = 75% off, .02 = 90% off. "Items with prices ending in .02, .03, or .04 typically drop to penny status 14 weeks after their clearance date. But this varies by store, with some taking 6-8 months." — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items)
- [COMMUNITY LORE, snippet only] An alternative reading: ".06 means it has been marked down and will drop again in six weeks; .03 means final markdown, after three weeks..." — [Everyday Home Repairs on Facebook](https://www.facebook.com/EverydayHomeRepairs/posts/all-my-favorite-diy-tools-httpsgeniusvyip51build-price-and-sell-your-first-shed-/1071905872072451/)
- [EMPLOYEE CLAIM, 2025-07] "It becomes a penny if left to sit 6 weeks after the third clearance price change. The Met team will change the price tag until the price drops to a penny." — [r/HomeDepot "Can anyone explain the penny sku"](https://www.reddit.com/r/HomeDepot/comments/1mav459/can_anyone_explain_the_penny_sku/)
- [COMMUNITY/VENDOR, 2026] PennyCentral says the ending ladder ($X.97, then .06/.04, then .03/.02, then $0.01) "is broken" in 2026: "the last two digits on a clearance tag no longer tell you the markdown stage. The date on the tag and the 'WAS' price tell you more." Its rough model: first markdown ~10-25% off; middle, several weeks in, ~30-50%; late, ~7-13 weeks in, ~60-90%; then penny, "varies by store." — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] Documented counter-example: one Honeywell thermostat (SKU 514261) photographed at $32.98, $29.00, $25.06, $16.00, $8.33; endings .98, .00, .06, .00, .33. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [VENDOR CLAIM] A .02 ending observed at only ~51% off ($69.02, was $139.99) in PennyLoot's own scans. — [PennyLoot app price check guide](https://www.pennyloot.com/blog/home-depot-app-price-check)
- [COMMUNITY/VENDOR] Real clearance tags carry a date and a "WAS" price; older tags do not print the word "Clearance", newer ones do; yellow alone is not proof (promo labels are yellow too) and clearance tags sometimes print on white stock. The barcode on the tag is a shelf-tag barcode, not the product UPC. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] Clearance and pennies are set store by store: "The same item can be a penny at one store, full price three miles away, and 50% off at another store nearby." — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] Many stores have phased out central clearance endcaps; clearance now often runs its cycle in the item's normal shelf location. — [PennyCentral guide](https://www.pennycentral.com/guide)

**Policy on selling at the register (conflicting)**
- [EMPLOYEE CLAIM, 2026-06] "SOP is to let the customer buy the penny item if they get to the register. There was an announcement in MyView communications last month about it." — [r/HomeDepot "Why does HQ allow penny items to go through register?"](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIMS, 2026-06, same thread] "If a customer makes it to the register with a penny-skud item they're allowed to buy it. That's always been the policy" (38 upvotes); "Customer gets a penny item off the shelf, customer gets penny item. Customer wants penny item out of the overhead, no"; "Providing the customer with penny items is a nono. Once they have it, policy is to sell it." — [same thread](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIMS, 2026-05] A May 2026 r/HomeDepot post (an image, not retrievable as text) titled "There's no reason to put up a fight at self checkout over penny items" drew replies such as "I'm more interested in the part where we can sell them at a penny now??" and "so all those videos where they said you can't buy that at the register they were against SOP", indicating the posted document was read by employees as a new or newly clarified instruction. — [r/HomeDepot thread](https://www.reddit.com/r/HomeDepot/comments/1tlcgqi/theres_no_reason_to_put_up_a_fight_at_self/)
- [COMMUNITY/VENDOR] "Home Depot's policy as of May 2026 does say that penny items reaching a point of sale should be sold. But training differs store by store, so no universal rule is followed." — [PennyCentral guide](https://www.pennycentral.com/guide)
- [EMPLOYEE CLAIM, 2025-09] "The HD manager guide says if customer completes a transaction with a penny item, just let them have it since they legally purchased it." (snippet only) — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- Contradicting, [EMPLOYEE CLAIM, 2026-06]: cashiers "are supposed to stop the sale if any make it to the register." — [r/HomeDepot "Penny sku sop ?"](https://www.reddit.com/r/HomeDepot/comments/1tvv2dd/penny_sku_sop/)
- Contradicting, [EMPLOYEE CLAIM, 2026-06]: "we're supposed to call a manager and refuse to sell them or risk being fired"; the commenter's assistant manager called police on a customer attempting to buy penny items. — [r/HomeDepot "Why does HQ allow..."](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- Contradicting, [EMPLOYEE CLAIM, 2026-05]: vendors "have actually sued my store specifically for it in the past... for even letting a single penny item 'escape' undestroyed." Single unverified comment. — [r/HomeDepot thread](https://www.reddit.com/r/HomeDepot/comments/1tlcgqi/theres_no_reason_to_put_up_a_fight_at_self/)
- Older, [EMPLOYEE CLAIM, 2024, snippet only]: "We would be terminated for selling penny items other than for last selling price." — [r/HomeDepot "Kill the TikTok trend"](https://www.reddit.com/r/HomeDepot/comments/1ftgsnu/kill_the_tiktok_trend/). FLAG: pre-dates the reported May 2026 communication.
- [EMPLOYEE CLAIM, 2026-05] Alternative handling at some stores: "We've always (well, my entire 7 years) just ZMA Damaged the item out and gave it to them for free." — [r/HomeDepot thread](https://www.reddit.com/r/HomeDepot/comments/1tlcgqi/theres_no_reason_to_put_up_a_fight_at_self/)
- [CONFIRMED-ISH] Employees (and their friends/family) may not buy penny items; cited SOP is "ADM 06-30 Associate Purchases"; multiple employees say the consequence is termination. Regular clearance requires a 24-hour wait after the last markdown. — [r/HomeDepot "Penny sku sop ?"](https://www.reddit.com/r/HomeDepot/comments/1tvv2dd/penny_sku_sop/); [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY] Shopper-facing guides still tell readers a store may refuse: "stores may refuse the sale if an item rings up for a penny... Policies can vary by location." — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items); "A store may refuse a penny sale." — [Scavenger penny policy](https://scavenger.ai/blog/home-depot-penny-policy)

**Register behaviour (self-checkout vs staffed)**
- [COMMUNITY/VENDOR + EMPLOYEE] The register does not block a penny SKU; it rings through at $0.01. The only hard register block is a "stop-sale", where no price returns and the screen says "Item is subject to a stop sale" (PennyCentral shows a photo). — [PennyCentral guide](https://www.pennycentral.com/guide). Employees in June 2026 ask why HQ does not add such a prompt for pennies, confirming none exists: "They can make a stop sale item not ring up." — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [COMMUNITY] Scanning the yellow tag's barcode instead of the package UPC "may trigger an employee assistance prompt"; scanning a QR code on the box can also trigger an associate-assist popup. — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items); [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] "The system can flag a penny sale to an associate's handheld. Some stores act on that alert fast and pull the rest of the stock; others never act on it at all." — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY] All guides recommend self-checkout and not asking staff; employees echo it ("Go through self checkout and you might get away with it"). — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items); [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1mav459/can_anyone_explain_the_penny_sku/)

### Inferences
- The penny is best modelled as a per-store inventory state ("exiting SKU, pull and disposition"), not a price tier. Any detector is really detecting "this store's system has pennied this SKU and still believes units exist or units physically remain."
- The opportunity window is purely an execution gap (MET/department missed units, overhead stock, mis-slotted items). Stores with good execution have essentially no pennies on the floor.
- After the reported May 2026 communication, the practical refusal risk probably fell for items the shopper physically holds, but enforcement remains store-by-store; the June 2026 threads show managers still refusing and even calling police.
- "Do not ask staff" is structural, not etiquette: a product that sends shoppers to ask associates for a SKU triggers the pull. Employees explicitly complain about customers arriving with SKU lists and asking for overhead stock.

### Gaps
- No primary document (the MyView communication, the SOP text, the image in the May 2026 post) was obtained; the May 2026 policy is known only through employee comments and PennyCentral.
- No quantitative data on how often penny sales go through at self-checkout versus a staffed register. Only anecdotes.
- The exact official cadence (weeks per step, number of steps) is not published; sources give 6 weeks after the third markdown, ~14 weeks from clearance date, and 6-8 months at slow stores.
- What "ZMA" literally stands for was not established; it is used by employees as the name of the markdown/write-off transaction.

## 2. Lowe's: clearance cadence, what the penny (and two-cent) price means, and store policy

### Takeaway
At Lowe's the removal flag most often described by employees is $0.02, not $0.01: an item on a quarterly non-productive-inventory (NPI) write-off list automatically goes to two cents on write-off day and is supposed to be pulled for donation, disposal or vendor chargeback. Employees citing training (AP4ME) say policy is to sell it to a customer who finds it, but stores frequently refuse, and penny finds at Lowe's are reported as much rarer than at Home Depot.

### Cited Findings
- [EMPLOYEE CLAIM, 2025-02, 126 upvotes] A $0.02 ring-up "means the item went onto a quarterly NPI (non productive inventory) write-off list. It was supposed to be sold off by a specific date and if still on hand past that date it's to be donated/disposed of." $0.02 is "the price one of these items automatically goes to in the system the day on write off day." — [r/Lowes "Help me understand please"](https://www.reddit.com/r/Lowes/comments/1ilky18/help_me_understand_please/)
- [EMPLOYEE CLAIM, 2025-02] "2¢ items are supposed to be pulled from the floor and given to the back end clerk who handles RMA's. Typically the items are destroyed and charged back to the vendor... For customer satisfaction, if a customer brings a 2¢ item to purchase, it is to be sold to the customer at 2¢. Then staff is to go find the rest of them and get them off the floor." The commenter says this is covered in AP4ME training "at least once a year." — [same thread](https://www.reddit.com/r/Lowes/comments/1ilky18/help_me_understand_please/)
- [EMPLOYEE CLAIMS, same thread, conflicting] "the directive is if a customer finds an item that rings up $0.02 the store is supposed to let you purchase it"; versus "We can't sell it because it is no longer part of our inventory", "They phased this item out of the system and it doesn't allow us to sell it", and "At my store if the item is .02 we can't sell it." The original poster was refused by a manager even when offering the sticker price. — [same thread](https://www.reddit.com/r/Lowes/comments/1ilky18/help_me_understand_please/)
- [EMPLOYEE CLAIM] Lowe's employees cannot buy these items. — [same thread](https://www.reddit.com/r/Lowes/comments/1ilky18/help_me_understand_please/)
- [EMPLOYEE CLAIM] An MST (merchandising) employee reports also seeing items listed at $10,000 and asks if that is the same kind of flag; unanswered. — [same thread](https://www.reddit.com/r/Lowes/comments/1ilky18/help_me_understand_please/)
- [VENDOR CLAIM, citing r/Lowes employees] Clearance cadence: roughly six weeks, 50% off for weeks 1-2, 75% off weeks 3-4, 90% off weeks 5-6; then disposal or the removal price. Unpublished and varies by department. — [Scavenger Lowe's guide](https://scavenger.ai/blog/lowes-penny-items-explained)
- [VENDOR CLAIM] Scavenger distinguishes $0.01 (end of clearance cycle, "typically" sold) from $0.02 (disposal/transfer flag, sale varies by manager and district). FLAG: this distinction is not corroborated by the employee thread, which only discusses $0.02; treat as weakly sourced. — [Scavenger Lowe's guide](https://scavenger.ai/blog/lowes-penny-items-explained)
- [COMMUNITY] Yellow clearance labels mark Lowe's clearance; the shelf tag keeps showing the earlier markdown price, not the removal price. — [Scavenger Lowe's guide](https://scavenger.ai/blog/lowes-penny-items-explained); [ConsumerAffairs, Jan 2026](https://www.consumeraffairs.com/news/the-lowes-money-saving-shopping-tricks-most-shoppers-miss-012226.html) (headline/snippet only)
- [COMMUNITY, snippet only] A shopper reports a refused sale at Lowe's because items "rang up as 2 c[ents]". — [Facebook post](https://www.facebook.com/michele.montgomery.90/posts/so-mad-rn-just-got-refused-sale-at-lowes-because-my-on-sale-items-rang-up-as-2-c/10244380312223973/)
- [COMMUNITY, snippet only] "You won't typically find pennies at Lowe's, but when you do, just like any other store they can deny sale." — [YouTube "Lowe's penny finds, paid 2 cents for a $49 product"](https://www.youtube.com/watch?v=Nt3LKNT1L9M)
- [COMMUNITY, snippet only] A Facebook group summary says Lowe's tags ending in .03 or .01 are treated as clues. Unverified. — [Facebook group post](https://www.facebook.com/groups/1580283962762367/posts/2187540422036715/)

### Inferences
- Lowe's removal pricing is tied to a quarterly write-off event rather than a rolling per-SKU cadence, so Lowe's "pennies" would be expected to appear in bursts shortly after quarter-end write-off dates and be rarer in between. This is an inference from one employee description.
- The community infrastructure for Lowe's is thinner: no equivalent of the Home Depot penny lists was found, and the main Lowe's-focused resources are a Facebook group and clearance aggregators.

### Gaps
- No reliable source for Lowe's clearance price-ending codes. The six-week 50/75/90 schedule is a vendor's paraphrase of Reddit employees, not read first-hand.
- Whether $0.01 exists at Lowe's as a distinct state from $0.02 is unresolved.
- No evidence found of a 2025-2026 Lowe's corporate communication changing the policy.
- No first-hand evidence on how Lowe's self-checkout handles a two-cent item (whether it prompts for an associate).

## 3. Does the penny price appear on the public website or app? What does the app show for a pennied item?

### Takeaway
The best available evidence says the Home Depot consumer app/website usually does not display $0.01 for a pennied item. The item more often shows a missing price, "see price in store", "unavailable"/"not available in store"/"out of stock", or zero stock, and sources disagree on whether a stale active price remains visible. The authoritative $0.01 lives in the store register, the in-aisle price scanners (few states) and the associate handheld. No first-hand evidence was found for Lowe's.

### Cited Findings
- [VENDOR CLAIM, Oct-Nov 2026] "Can the Home Depot app show penny prices? It rarely shows $0.01 plainly. A penny item more often shows no price, 'see price in store,' or unavailable, which is a hint worth checking at the register, not proof." — [PennyLoot app price check guide](https://www.pennyloot.com/blog/home-depot-app-price-check)
- [VENDOR CLAIM] Table of app results for late clearance: normal clearance price (still active); no price or "see price in store" (price may have been changed late in clearance); "unavailable" or "not sold in this store" (pulled from the system or never stocked); "0 in stock, but it's on the shelf" (count off or flagged for removal). — [PennyLoot app price check guide](https://www.pennyloot.com/blog/home-depot-app-price-check)
- [VENDOR CLAIM, concrete example] Houston-area store, October 2026: a pendant light showed clearance $49.98 (was $99.97); "Later, its price disappeared from Home Depot's site, and we flagged it 'likely penny.'" PennyLoot states it cannot say whether it actually rang at $0.01. — [PennyLoot "see price in store" guide](https://www.pennyloot.com/blog/home-depot-see-price-in-store)
- [VENDOR CLAIM] PennyLoot's own detection method is explicitly inferential: "When an item's price is removed online after a late markdown, it's flagged as a likely penny. Items with no online price that are still in stock get a 'Hidden price' flag." — [PennyLoot "see price in store" guide](https://www.pennyloot.com/blog/home-depot-see-price-in-store)
- [VENDOR CLAIM] A missing price has many non-penny causes: store-only items, discontinued items still at full price, items never on clearance, data glitches. — [PennyLoot "see price in store" guide](https://www.pennyloot.com/blog/home-depot-see-price-in-store)
- [COMMUNITY/VENDOR, differing detail] PennyCentral describes the signal as the app showing the item "with an active price and a quantity, but with a status banner reading 'Not available in store' or 'Out of stock'", calls it "one of the strongest secondary signals", and warns it can also mean "an item that is inactive but still selling at full price." It shows a screenshot of the banner. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] "Minus One rule": the consumer app often shows one fewer unit than the associate handheld (app "1 available" = handheld 2; app "0 / unavailable" = handheld 1). — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY, first-hand but truncated snippet] A Facebook group member: "I found an item that seemed like it could be a penny item. when I scanned it on my phones using the Home Depot app it said none available in store, but then I scanned it at one of the price [scanners]..." — [Facebook group post](https://www.facebook.com/groups/881114026974681/posts/1764728698613205/)
- [COMMUNITY] "The only real way to tell if an item costs a penny is to scan the barcode at self-checkout." In-store price scanners also show it, "but only a few states require stores to have price scanners, so most locations don't." — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items)
- [COMMUNITY/VENDOR] PennyCentral shows a photo of an in-aisle price scanner displaying $0.01 and says such scanners are common in states like Massachusetts that require them and "rare almost everywhere else." — [PennyCentral guide](https://www.pennycentral.com/guide)
- [EMPLOYEE CLAIM, 2025-09] Employees see pennies on the handheld: "Why can I see them in the phone under clearance?" answered "You can see them under clearance because they are clearance. You're meant to remove them." — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- [VENDOR CLAIM] "Do penny items show up online? Rarely, and not reliably. Penny pricing is a shelf-level, in-store phenomenon... not something reflected in homedepot.com's online pricing." Also: "most [third-party checkers] only reflect the advertised clearance percentage, not the true register price, and Home Depot's own public inventory data is frequently out of date." — [myStoreAlert guide](https://www.mystorealert.com/blog/home-depot-penny-items-guide)
- [VENDOR CLAIM] The shelf tag "usually won't show one cent"; confirm by scanning. — [Scavenger](https://scavenger.ai/blog/home-depot-penny-items-explained)
- [VENDOR CLAIM] For non-penny clearance, the app does carry store-specific prices: "Home Depot prices are set store by store, especially on clearance... The app lets you check that" by switching the selected store; app price "usually" matches the register "because the app pulls from the same store system." — [PennyLoot app price check guide](https://www.pennyloot.com/blog/home-depot-app-price-check)
- [VENDOR CLAIM, scale] PennyLoot reports seeing "about 517,000 clearance tags across 2,030 Home Depot stores" in November 2026, i.e. per-store clearance pricing is being harvested at national scale by at least one third party. — [PennyLoot](https://www.pennyloot.com/blog/will-home-depot-stop-penny-items)
- [VENDOR CLAIMS, Lowe's and Walmart] Scavenger says shoppers use "the Lowe's app's barcode scanner or... the price-check button at self-checkout", and that "The Walmart app's barcode scanner shows the actual system price regardless of what the shelf tag says." Neither statement confirms the Lowe's app displays a removal price. — [Scavenger Lowe's guide](https://scavenger.ai/blog/lowes-penny-items-explained); [Scavenger Walmart guide](https://scavenger.ai/blog/walmart-penny-items)

### Inferences
- For Home Depot, public data supports detecting penny candidates, not pennies: (a) an item with a recent deep per-store clearance price whose price then vanishes or whose status flips to unavailable/out of stock while a quantity or aisle location persists. Every existing finder that discloses its method (PennyLoot) labels the output "likely penny".
- The two accounts (PennyLoot: price disappears; PennyCentral: active price remains with an unavailable banner) may describe different product states or different app surfaces. A feasibility test should capture both the price field and the fulfilment/availability field per store over time.
- Ground truth requires a physical scan in the store (register, self-checkout, in-aisle scanner) or an employee handheld. Confirmed pennies therefore have to come from crowdsourced reports or receipts, which is how PennyCentral's "Report your find" list works.
- Stock counts are a weak signal in both directions: the system can show units that are gone and zero for units that exist (PennyCentral's tile example: system 5.71 cases, pallet label 32).

### Gaps
- No first-hand screenshot or capture was obtained of the Home Depot app/website for a SKU independently confirmed at $0.01 on the same day at the same store. This is the key unverified link; all evidence is from vendor blogs and one truncated shopper post.
- Whether the Home Depot app's in-store mode behaves differently from the remote view for a pennied SKU was not established.
- No evidence at all on what Lowes.com or the Lowe's app shows for a two-cent/penny item.
- Whether Home Depot has deliberately suppressed penny prices in the app (versus the item simply being de-listed) is unknown; no source claims a deliberate change.

## 4. How experienced penny shoppers find penny items today, and how reliable each method is

### Takeaway
The working method is signal stacking followed by a self-checkout scan of one unit: clearance tag date and "WAS" price, odd app status, old packaging or misplaced stock, then scan the package UPC. Shared SKU lists and paid Discord groups exist but are after-the-fact and store-specific; every source agrees only the register scan is definitive.

### Cited Findings
- [COMMUNITY/VENDOR] Method: "Stack 2-3 signals on one item: clearance tags, strange app messages, older packaging, or stock sitting where it does not belong. Take one item to self-checkout and scan the package UPC. If it rings for $0.01, buy that one first." Each signal alone is weak. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY] Look for tags ending .02/.03/.04, clearance endcaps, early mornings, after holidays and during seasonal transitions. — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items)
- [COMMUNITY/VENDOR] Price endings are unreliable in 2026; use the tag date and "WAS" price. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] Where missed items hide: overhead shelving first, mixed in with a newer replacement SKU, the wrong overhead slot, the next aisle. Clusters occur: whole product groups go to clearance together (example: seven penny tags from two lighting aisles in one trip). — [PennyCentral guide](https://www.pennycentral.com/guide)
- [COMMUNITY/VENDOR] Pitfall: the same SKU can carry different UPCs; the older UPC may ring $0.01 and the newer one full price. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [VENDOR CLAIM] App method: set the store, scan the product UPC (not the shelf tag), read price, stock, aisle/bay; switch stores to compare. Limits: one store at a time, no "all clearance at my store" view, drifting stock counts, odd results on late markdowns. — [PennyLoot app price check guide](https://www.pennyloot.com/blog/home-depot-app-price-check)
- [VENDOR CLAIM] Community lists are lagging: "by definition someone has to find it first before it gets posted, so these lists are almost always after the fact." — [myStoreAlert guide](https://www.mystorealert.com/blog/home-depot-penny-items-guide)
- [EMPLOYEE CLAIM, 2025-09] "There's a discord group where you pay money to have access to all the penny items, people are showing pictures with receipts"; another commenter refers to "the emoney discord". — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- [EMPLOYEE CLAIM, 2026-06, rumour] "I was told it's actually a higher up that releases the lists publicly online." Unverified hearsay. — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIM, 2026-05] Shoppers arrive with SKUs and ask staff to locate them; the employee looks it up, sees a penny, and says it has been pulled. — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1tlcgqi/theres_no_reason_to_put_up_a_fight_at_self/)
- [VENDOR LANDSCAPE] Existing finder products as of late 2026: PennyCentral (crowd-reported penny list plus a Home Depot Clearance Finder), PennyLoot (ZIP-based clearance with "likely penny" and "hidden price" flags, re-checked daily), Scavenger (Home Depot only, ZIP scan within 25 miles, has an iOS app), myStoreAlert (daily per-store scans, paid with 7-day trial), DealHawk (Dollar General, Walmart, Target, Lowe's, Home Depot guides and ZIP scans), Penny app (Home Depot clearance and Lowe's deals, free iOS app). — [PennyCentral](https://www.pennycentral.com/guide); [PennyLoot](https://www.pennyloot.com/blog/home-depot-see-price-in-store); [Scavenger](https://scavenger.ai/blog/home-depot-penny-policy); [myStoreAlert](https://www.mystorealert.com/blog/home-depot-penny-items-guide); [DealHawk](https://dealhawkpro.io/guides/dollar-general-penny-shopping); [Penny app](https://pennydeals.app/)
- [VENDOR CLAIM] Scavenger notes its own data caveat: "Pricing, inventory, clearance status, and penny-flag data come from third-party sources and can be inaccurate or outdated." — [Scavenger Lowe's guide](https://scavenger.ai/blog/lowes-penny-items-explained)

### Inferences
- Reliability ranking implied by the sources: register/self-checkout scan (definitive) > in-aisle price scanner (definitive where present) > app status anomaly combined with recent deep clearance (candidate) > tag date/WAS price (stage estimate) > price ending (weak in 2026) > shared SKU lists (item may be penny at another store only, or already pulled).
- The market for "tell me if my store has pennies" is already contested by at least six products, all Home Depot-centric; Lowe's coverage is described as "deals" rather than pennies.

### Gaps
- No measured hit rates for any method. No source quantifies how often a "likely penny" flag is confirmed at the register.
- TikTok/YouTube transcripts were not retrieved; creator methods are represented only through blogs and snippets.

## 5. How long a penny item stays on the shelf before being pulled, and store-to-store variation

### Takeaway
No source gives a measured duration. By design the answer is zero (MET is supposed to empty the shelf during the same price-change task that creates the penny), and what remains is whatever was missed; persistence depends on the store's execution, staffing and where the stock is hiding.

### Cited Findings
- [EMPLOYEE CLAIM, 2026-06] MET should empty the shelf at the moment the price change to a penny is executed; leftovers at the back of a bay are a miss. — [r/HomeDepot "Penny sku sop ?"](https://www.reddit.com/r/HomeDepot/comments/1tvv2dd/penny_sku_sop/)
- [EMPLOYEE CLAIM, 2026-06] Supervisors hunt penny SKUs weekly ("every Monday"); stores know about four months ahead. — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [VENDOR CLAIM] "Associates often pull soon-to-be-penny items to the back before a customer ever sees them... A lot of them never reach the sales floor at all." — [myStoreAlert guide](https://www.mystorealert.com/blog/home-depot-penny-items-guide)
- [COMMUNITY] "Some stores are more diligent about weeding through clearance shelves, which means penny items are less likely." — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items)
- [COMMUNITY/VENDOR] A single penny sale can alert staff via the handheld, after which some stores pull the remaining units quickly and others never act. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [VENDOR CLAIM] "How fast items get pulled. A store that pulls on time leaves nothing to find... That is why it can feel 'patched' in one town and normal in the next." — [PennyLoot](https://www.pennyloot.com/blog/will-home-depot-stop-penny-items)
- [EMPLOYEE CLAIM, Lowe's, 2025-02] Missed pulls are attributed to understaffing ("the 6 employees in the entire store are running 3 areas") and, in one case, weather keeping staff out of the outdoor garden area. — [r/Lowes](https://www.reddit.com/r/Lowes/comments/1ilky18/help_me_understand_please/)
- [COMMUNITY, Dollar General analogue] "Stores that are slow to reset keep penny items on the shelf longer, so smaller or busier stores can be better hunting grounds." — [DealHawk](https://dealhawkpro.io/guides/dollar-general-penny-shopping)

### Inferences
- Shelf life is bimodal: most units are gone at or before the penny date; survivors (overhead, mis-slotted, zeroed counts) can persist for an indeterminate time until found by staff or a shopper.
- Viral attention shortens the window in two ways: more hunters per store, and one sale alerting staff.
- Store-level "pull discipline" is likely a stable, learnable feature (some stores consistently leak, others never do), which a finder could estimate from crowd reports over time.

### Gaps
- No data on median or typical time-on-shelf after pennying, at either retailer.
- No data on what share of pennied SKUs have any units left on the floor.

## 6. System or policy changes in 2024-2026 aimed at penny shopping

### Takeaway
No public announcement from either retailer was found, and the Home Depot register still rings pennies through without a block as of mid-2026. The observable changes are operational: a reported May 2026 internal communication telling stores to sell pennies that reach the register, loss of the price-ending ladder as a reliable signal, fewer central clearance endcaps, and more aggressive pulling/refusal at some stores as the TikTok trend grew.

### Cited Findings
- [VENDOR CLAIM, 2026-11-30] "Nothing [has been announced]. Home Depot does not talk about penny items publicly... Anyone who says the company 'is shutting it down' is guessing." "Items still reach $0.01 at individual stores in 2026, but they are rare and stores can refuse to sell them." — [PennyLoot](https://www.pennyloot.com/blog/will-home-depot-stop-penny-items)
- [EMPLOYEE CLAIMS, 2026-05/06] No register block exists; employees ask for one ("program the registers to have a pop up similar to a stop sale"). — [r/HomeDepot, May 2026](https://www.reddit.com/r/HomeDepot/comments/1tlcgqi/theres_no_reason_to_put_up_a_fight_at_self/); [r/HomeDepot, June 2026](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIM + COMMUNITY] May 2026 MyView communication: sell the penny if the customer reaches the register. — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/); [PennyCentral guide](https://www.pennycentral.com/guide)
- [EMPLOYEE CLAIM, 2025-09] Older practice ended: "In the old days an assistant manager could make them go to the price before mark down to zero but that stopped." — [r/HomeDepot "Question about penny items"](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- [COMMUNITY/VENDOR] Price endings no longer follow the ladder in 2026; clearance endcaps phased out in many stores. PennyCentral does not claim either was done to stop penny shoppers. — [PennyCentral guide](https://www.pennycentral.com/guide)
- [VENDOR CLAIM] Some stores now "hold every penny item at the register" after "too many problems with hidden items or arguments." — [PennyLoot](https://www.pennyloot.com/blog/will-home-depot-stop-penny-items)
- [EMPLOYEE CLAIM, 2026-06] One employee notes Target handles the equivalent differently: clearance-out items "won't ring up. Calls a cashier over." — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [EMPLOYEE CLAIM, 2026-06] Suggested rationale for no block: state laws against having unsellable product on the shelf ("bait and switch"). Speculation by one commenter. — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)
- [NEWS/BLOG] The trend drew mainstream and legal-blog coverage: Daily Dot pieces on viral Home Depot penny TikToks, and a July 2026 law-firm blog stating "the company intentionally sets a price of one cent in order to mark the product for removal." (titles/snippets only) — [Daily Dot](https://dailydot.com/home-depot-penny-deals-psa); [Daily Dot cabinets](https://dailydot.com/home-depot-cabinet-400-dollars-penny); [Robert Foley Law blog](https://www.robertfoleylaw.com/blog/2026/07/the-home-depot-one-penny-trick-is-it-legal/)
- [EMPLOYEE CLAIM, 2024, snippet only] Employee backlash to the TikTok trend dates to at least autumn 2024 ("Kill the TikTok trend"). — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ftgsnu/kill_the_tiktok_trend/)

### Inferences
- Platform risk for a penny finder is real but has not materialised as a technical block in two-plus years of viral attention. The cheapest fixes for Home Depot (a register prompt, or ending the penny step) are openly discussed by employees and could be implemented at any time.
- The May 2026 communication, if accurately reported, points the other way: corporate chose to de-escalate confrontations rather than block sales.

### Gaps
- No Lowe's-specific change in 2024-2026 was found.
- No official Home Depot or Lowe's statement to press was found; news articles were seen only as titles/snippets.
- Whether the app's handling of pennied items (price removal, availability banner) changed over 2024-2026 is not documented anywhere found.

## 7. Other US retailers with penny systems (brief)

### Takeaway
Dollar General is the most structured: a weekly, widely shared community penny list tied to Tuesday removals. Walmart uses $0.01 as an unpublished removal flag similar to Home Depot. Evidence for Target, Staples and Office Depot was not gathered beyond one employee remark.

### Cited Findings
- **Dollar General.** Penny items scan at $0.01 because the chain has told stores to pull them (discontinued, old packaging, stale seasonal). No signs, no official list; shopper groups share weekly lists; new pennies most often reported Tuesday. Official position is that penny items are not for sale and employees may decline. The DG app has a price scanner used to pre-check. — [DealHawk](https://dealhawkpro.io/guides/dollar-general-penny-shopping)
- **Dollar General.** [EMPLOYEE CLAIM] "Tuesday morning is when they get the list of items to look for in the store to pull off the shelf... If a customer finds one we are not supposed to refuse them." Conflicts with the DealHawk statement above. — [r/HomeDepot comment](https://www.reddit.com/r/HomeDepot/comments/1nmejeu/question_about_penny_items/)
- **Dollar General.** Described by a competitor as "the most structured penny system of the major retailers, a community-tracked weekly list, updated every Tuesday." — [Scavenger](https://scavenger.ai/blog/lowes-penny-items-explained)
- **Dollar Tree.** Krazy Coupon Lady says Home Depot pennies work "pretty much" like the Dollar General and Dollar Tree penny lists. A Facebook group snippet suggests Dollar Tree and Dollar General lists have recently changed in how they function (detail not retrieved). — [The Krazy Coupon Lady](https://thekrazycouponlady.com/tips/store-hacks/home-depot-penny-items); [Facebook group post](https://www.facebook.com/groups/475925301996868/posts/1131565959766129/)
- **Walmart.** $0.01 is an internal disposal flag at the end of the markdown cycle; the shelf tag never shows it; no official program or list. Clearance stickers are yellow; prices ending in 1 (e.g. $3.91) "often signal a final markdown stage"; most markdowns reportedly land in the first five days of the month. The Walmart app scanner "shows the actual system price regardless of what the shelf tag says." All vendor claims. — [Scavenger Walmart guide](https://scavenger.ai/blog/walmart-penny-items)
- **Target.** [EMPLOYEE CLAIM, Home Depot employee] "Target has similar clearance items that won't ring up. Calls a cashier over." — [r/HomeDepot](https://www.reddit.com/r/HomeDepot/comments/1ue0w6i/why_does_hq_allow_penny_items_to_go_through/)

### Inferences
- Dollar General differs structurally from Home Depot: removals are chain-wide and weekly, so a shared list generalises across stores, whereas Home Depot/Lowe's pennies are per-store and per-SKU, which is why a per-store detector is the harder and more valuable problem there.
- Target appears to be an example of the register-block design that Home Depot employees are asking for.

### Gaps
- Staples and Office Depot: not researched; no sources retrieved.
- Target's clearance mechanics (markdown percentages, salvage process) not sourced beyond the one remark.
- Whether the Walmart and Dollar General apps actually display $0.01 for a pennied item was not verified first-hand.
