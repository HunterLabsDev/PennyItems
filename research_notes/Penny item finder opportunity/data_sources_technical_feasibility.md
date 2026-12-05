# Technical feasibility of store-level price and inventory data for Home Depot and Lowe's (US, as of 5 Dec 2026)

Scope notes for the report writer:
- Nothing here was tested against homedepot.com or lowes.com. Every statement is what a third party published. Sources are mostly late-2026 pages; older ones are flagged.
- Many sources are vendors (scraping APIs, proxy sellers, penny-finder apps) describing their own product or a competitor's weakness. Vendor claims are marked "(vendor claim)".
- "Inferences" are my reasoning, not sourced facts. The scale and cost arithmetic in the scale section is all inference built on cited unit prices.

## 1. Home Depot: how the site and app fetch store-specific price and inventory, clearance fields, and anti-bot

### Takeaway
homedepot.com is served by an undocumented GraphQL "federation-gateway" that returns a per-store price and per-store on-hand quantity when given a `storeId` and ZIP, and it has an "In-Store Clearance" listing facet, so store-level clearance prices are readable from the web layer. It sits behind Akamai Bot Manager, throttles per-install tools, and caps paging at 720 results per query.

### Cited Findings
- The product grid is loaded by a POST to `https://apionline.homedepot.com/federation-gateway/graphql?opname=searchModel`, with variables that include `storeId`, `storefilter`, `additionalSearchParams.deliveryZip`, `navParam`, `pageSize`, `startIndex` and `isBrandPricingPolicyCompliant`; the browser also sends an `x-experience-name` header. — [ScrapeInsight tutorial](https://scrapeinsight.com/blog/scrape-the-home-depot-product/)
- The product page uses `opname=productClientOnlyProduct`; passing `storeId` and `zipCode` returns that store's `pricing.value` and a `fulfillment` block whose `fulfillmentOptions` carry `inventory.isInStock` and `inventory.quantity`. Some pages load fulfillment through a separate `fulfillment` operation. Reviews use a `reviews` operation. — [Roundproxies, "7 ways to scrape Home Depot in 2026"](https://roundproxies.com/blog/scrape-home-depot/)
- Pages also embed the Apollo cache as `window.__APOLLO_STATE__`, where store pricing appears under keys such as `pricing({"storeId":"121"})`, and a JSON-LD `Product` block whose price belongs to whichever store the session is localized to. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- "There's no national price to scrape: every number is tied to a store." Account-specific (Pro Xtra) prices and "price shows only in the cart" items are not exposed on the product page. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- A sample response captured by a browser-automation skill shows per-store fields: `price`, `was_price`, `priced_for_store`, and `stock` rows with `service: bopis`, `store_id`, `qty: 3`, `in_stock`, `limited`. — [browser-use Home Depot skill](https://browser-use.com/skills/home-depot)
- Home Depot's public sitemaps (`sitemap/main.xml` → `P/PIPs.xml`, 96 product files `PIP-0.xml` to `PIP-95.xml`) list every `/p/` URL and item ID and loaded without an Akamai challenge when the author pulled them on 4 Nov 2026. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- `robots.txt` allows `/p/` and `/b/` pages, disallows `/s/` search URLs, and blocks `/b/Featured-Products` and any URL carrying `NCNI-5` or `Ntt-`. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- Clearance listing exists on the site: the public Clearance category page (`/b/Clearance/N-5yc1vZ1z11adf?NCNI-5`) exposes an "In-Store Clearance" facet (`/b/In-Store-Clearance/Clearance/N-5yc1vZbwo6vZ1z11adf`) and an "In Stock at Store Today" filter. — [homedepot.com Clearance page](https://www.homedepot.com/b/Clearance/N-5yc1vZ1z11adf?NCNI-5)
- The `NCNI-5` URL suffix is widely circulated as the way to show only clearance in a category. — [Groupon blog](https://www.groupon.com/coupons/blog/finding-hidden-home-depot-deals-store-vs-online)
- An open-source monitor (HDScanner, MIT, last commits Aug 2026) "replicates Home Depot's internal GraphQL API" and raises alert types `CLEARANCE`, `IN_STORE_CLEARANCE`, `PRICE_DROP`, `DEEP_DISCOUNT`, `SPECIAL_BUY`, `BACK_IN_STOCK`, `OOS` and `PRICING_ERROR`. It scans two tiers: `storefilter=IN_STORE` (everything physically stocked at the store) and `storefilter=ALL` (full catalog, "which also carries ship-to-store clearance the in-store filter hides"). — [KenStager/HDScanner README](https://raw.githubusercontent.com/KenStager/HDScanner/main/README.md)
- HDScanner documents hard limits: "the API refuses to page past 720 results", keyword search "misses clearance structurally", brand facets need an opaque token (Milwaukee is `zv`), and Home Depot signals throttling with "HTTP 206 and an empty body, not 429". It ships at 0.5 requests/second and says "Home Depot's request allowance is shared across everyone running this rather than metered per install". — [HDScanner README](https://raw.githubusercontent.com/KenStager/HDScanner/main/README.md)
- Anti-bot: Home Depot's responses set Akamai cookies `_abck`, `bm_sz` and an `akavpau_prod` waiting-room cookie, and block pages come from `errors.edgesuite.net`. A plain `requests` call gets a 403 before any HTML. Datacenter IPs fail IP reputation; the author recommends US residential IPs, a Chrome TLS fingerprint, and one request every two to four seconds per session. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- A second vendor states HomeDepot.com "sits behind Akamai and returns a hard Access Denied page to any non-browser request, including Python requests, cURL, and Go HTTP clients". — [Scrape.do (vendor claim)](https://scrape.do/industries/ecommerce/homedepot-scraper/)
- "At least one 2026 Home Depot scraping write-up blames HUMAN (PerimeterX)"; Roundproxies says the cookies show Akamai. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- A third-party benchmark reported Zyte returned valid data on 36% of Home Depot requests with about 84 seconds average completion. — [AIMultiple benchmark](https://aimultiple.com/home-depot-scraping)
- In-store price vs web price: a clearance-monitoring vendor says the item page for a selected store "shows that store's price, and that includes its in-store clearance markdown", with three exceptions: ship-to-store/delivery-only listings, penny items, and markdowns made since the page last updated ("which the in-store app scanner catches first"). — [Endless (vendor claim)](https://endless.page/blog/home-depot-clearance-near-me-2026/)
- The same vendor measured, near one Sacramento-area ZIP, that 2,601 of 7,066 clearance prices (37%) had no pickup option at that store. — [Endless (vendor claim)](https://endless.page/blog/home-depot-clearance-near-me-2026/)
- A competing vendor says the opposite about pools: "Online clearance is a separate pool of inventory with its own pricing. The deep in-store markdowns, and all penny items, exist only on physical shelves at specific stores." It also says the system price changes before the shelf tag is reprinted. — [myStoreAlert (vendor claim)](https://www.mystorealert.com/blog/home-depot-clearance-guide)
- The consumer app often shows one unit fewer than the associate handheld ("Minus One rule"): app "1 available" may be 2 internally, app "0 / unavailable" may be 1. — [PennyCentral guide](https://www.pennycentral.com/guide)

### Inferences
- The web layer gives three of the four things a clearance monitor needs for Home Depot: store price, was-price, and on-hand quantity. The fourth (the final $0.01 state) is the problem covered in section 3.
- The "In-Store Clearance" facet plus `storefilter=IN_STORE` is the listing endpoint that makes whole-chain monitoring thinkable; without it the job would be a per-SKU crawl.
- The 720-result paging cap means a store's clearance list has to be split by category or price bracket once it exceeds 720 items, which multiplies requests.
- HDScanner's remark that the request allowance is shared across installs suggests the limit it hit is tied to something other than the client IP (for example the query or an embedded key). That is one developer's reading and I could not confirm the mechanism.
- The Endless and myStoreAlert statements conflict only on wording. Both agree in-store clearance prices are store-specific and visible per store online, and both agree pennies are not.

### Gaps
- No source documented the Home Depot mobile app's own endpoints (hosts, auth, attestation). Everything above is the website gateway. Whether the app's barcode-scan lookup hits a different service is unknown.
- I found no GraphQL schema dump listing an explicit clearance boolean. `IN_STORE_CLEARANCE` and `SPECIAL_BUY` are HDScanner's alert names; the README does not say which response fields they derive from.
- How aggressive Akamai is at scale (block rates per thousand requests, session lifetime) is not published by a neutral party. The only numbers are vendor benchmarks.
- No first-hand Reddit r/webscraping or Hacker News thread was retrievable (Reddit pages could not be scraped by the tools available).

## 2. Lowe's: store-specific pricing endpoints, clearance visibility, anti-bot

### Takeaway
lowes.com returns store-scoped price, shelf quantity and aisle/bay once a session is bound to a store, but it is harder to reach than Home Depot: an independent October 2026 test got HTTP 403 on every product request, including from headless browsers. I found no reliable evidence that Lowe's exposes a per-store clearance listing or penny prices online.

### Cited Findings
- Lowe's has no public retail product API. The Lowe's Developer Hub (`developer.lowes.com/portal`) is gated to approved B2B and installation partners; the marketplace runs on Mirakl for invited sellers; suppliers use Vendor Gateway/EDI; Pro PunchOut needs an enterprise contract. — [Zinc, "Lowe's API" (15 Nov 2026)](https://www.zinc.com/blog/lowes-api)
- "lowes.com enforces aggressive Akamai bot management across session cookies, cart mutations, and payment submission, rapidly blocking headless Playwright or Puppeteer workers." — [Zinc (vendor claim)](https://www.zinc.com/blog/lowes-api)
- A proxy vendor's own test on 18 Oct 2026: three product URLs across two network routes, "all six product requests ... returned HTTP 403"; headless browser attempts "also failed"; about 65 requests total; "product extraction remains unvalidated". Stack was curl_cffi 0.15.0 and Playwright 1.58.0. — [DataImpulse](https://dataimpulse.com/blog/lowes-scraper/)
- The same write-up states its measurements "establish nothing about internal in-store pricing systems" and that a requested ZIP or US IP does not establish which store a price belongs to. — [DataImpulse](https://dataimpulse.com/blog/lowes-scraper/)
- A commercial wrapper describes the mechanism: "The Lowes API fetches lowes.com pages through a store-scoped session. Every request carries a store ID and zip code, so prices, stock, and fulfillment options come back as that specific store serves them." Sample JSON keys include `productDetails.<omniItemId>.product`, `itemCount`, `adjustedNextOffset`. — [Scrape.do docs (vendor claim)](https://scrape.do/documentation/lowes-api/)
- An open-source project (omkarcloud/lowes-scraper, last commit Oct 2026, 0 forks) claims per-store "price, shelf quantity, aisle & bay, pickup and delivery dates" plus a `/deals` endpoint with was-price and savings. It works by opening real Google Chrome for about 30 seconds "to pass Lowe's bot check", then running every product, search, category and store request inside that Chrome page. — [omkarcloud/lowes-scraper](https://github.com/omkarcloud/lowes-scraper)
- Unwrangle's Lowe's Product Data API takes `store_no` and returns `price` (cents), `in_stock`, `inventory_quantity` and a `store` object. — [Unwrangle docs](https://docs.unwrangle.com/lowes-product-data-api/)
- An older public gist scrapes pricing for a Lowe's item SKU and store number with `requests` and `lxml`. — [cstrouse gist (older, likely broken by current bot protection)](https://gist.github.com/cstrouse/ef84ea7e47b95e610ea5db1e1d2c452c)
- Lowe's clearance is per store: "Clearance cannot be matched as it is individual to each store." — [r/Lowes thread (2020)](https://www.reddit.com/r/Lowes/comments/juo41e/lowes_in_my_area_wont_honor_price_at_other/)
- The Lowe's app scans prices in store by location. — [r/Lowes thread title, "In-Store Price Scanning Using the Lowes App Set by Location"](https://www.reddit.com/r/Lowes/comments/1hx3k62/instore_price_scanning_using_the_lowes_app_set_by/)
- A Home Depot-only penny app describes Lowe's shoppers as finding penny items "by scanning yellow clearance tags in-store with the Lowe's app's barcode scanner or pressing the price-check button at self-checkout", and says of itself "Scavenger scans Home Depot only". — [Scavenger (vendor claim)](https://scavenger.ai/blog/lowes-penny-items-explained)
- One free tool advertises Lowe's "In-store clearance · ZIP required" alongside Home Depot. — [RebelSavings](https://www.rebelsavings.com/)

### Inferences
- Lowe's is the weaker half of any two-retailer plan. The working approaches I found all run requests inside a real browser session, which is slow and expensive per request compared with Home Depot's replayable GraphQL calls.
- The fact that a dedicated Home Depot penny app does not cover Lowe's at all, while several others list Lowe's only as "clearance", fits Lowe's being harder to scan at scale. It does not prove it.

### Gaps
- No source named a Lowe's clearance-listing endpoint or facet comparable to Home Depot's "In-Store Clearance". Unknown whether one exists.
- No first-hand evidence either way on whether a Lowe's $0.01 price appears in the app or web JSON for a store. The Scavenger line implies the app scanner can show it in the aisle, but that is a competitor's general description, not a test.
- Anti-bot vendor: sources say Akamai. I found nothing confirming or ruling out an additional HUMAN/PerimeterX layer on Lowe's.
- The omkarcloud claims are unverified marketing copy from the repository owner; no independent issue thread confirmed it works.

## 3. Do penny ($0.01) or final-markdown prices ever appear in web/app responses?

### Takeaway
The weight of evidence says Home Depot's $0.01 state is a register/internal-system price that the consumer web and app layer does not reliably show; the listing tends to revert to regular price with zero on hand, lose its price, or show "Not available in store". Sources disagree on whether the app ever shows $0.01, and every tool that markets "penny" data is inferring a flag rather than reading a confirmed register price.

### Cited Findings
- "Home Depot does not expose the $0.01 price online. We checked — confirmed penny items still show their full price in Home Depot's own systems. The one-cent price exists only at the register." — [Penny app (vendor claim, page dated 4 Dec 2026)](https://pennydeals.app/home-depot-penny-items)
- "Pennies never show as $0.01 online. When an item pennies, its listing for that store usually goes back to the regular price with zero on hand. The $0.01 only exists at the register." — [Endless (vendor claim)](https://endless.page/blog/home-depot-clearance-near-me-2026/)
- Contradicting source: the app "may show $0.01, show no price, or show the old clearance price"; "$0.01 shown with your store selected. Rare, but it happens"; "No price at all for an item that shows stock at your store ... is a common sign of a likely penny". This vendor's product flags "penny, likely-penny (price removed online) and near-penny items". — [PennyLoot (vendor claim, 25 Oct 2026)](https://www.pennyloot.com/blog/how-to-tell-if-home-depot-item-is-a-penny)
- A fourth guide describes the app signal as an item "with an active price and a quantity, but with a status banner reading 'Not available in store' or 'Out of stock'", and calls it "one of the strongest secondary signals" but not proof. — [PennyCentral guide](https://www.pennycentral.com/guide)
- The $0.01 price is visible in internal systems: the associate handheld ("First Phone", a Zebra device) shows the $0.01 price, "No Home Location Found", an "Exiting SKU" note and on-hand counts; in-aisle price scanners and self-checkout return $0.01 for the product UPC. — [PennyCentral guide](https://www.pennycentral.com/guide)
- A fifth guide says items marked for removal "may show as unavailable or with no price rather than $0.01" in the app's in-store mode. — [DealHawk Pro (vendor claim)](https://dealhawkpro.io/guides/home-depot-penny-items)
- Scavenger, which markets "$0.01 items", discloses that "A penny flag controls the displayed one-cent candidate amount. It is not an independent register-price check", and that its receipt gallery is separate from scanner leads. Its public endpoint caps results at 50 per request. — [Scavenger method note (13 Oct 2026)](https://scavenger.ai/blog/scavenger-public-scan-review)
- Penny tracks "214 penny leads tracked nationwide" as of 4 Dec 2026 and ranks them with a 0–100 heuristic on markdown depth and price proximity to zero, e.g. "A $0.03 item that was $31". — [Penny app](https://pennydeals.app/home-depot-penny-items)
- Price-ending rules (.06, .03, .02) are described as unreliable in 2026: one thermostat SKU was photographed at $32.98, $29.00, $25.06, $16.00 and $8.33. — [PennyCentral guide](https://www.pennycentral.com/guide)
- Penny status is per store: "The same item can be a penny at one store, full price three miles away, and 50% off at another store nearby." — [PennyCentral guide](https://www.pennycentral.com/guide)
- A Facebook group post reports an item the Home Depot app said had "none available in store" but that scanned differently on an in-store price checker. — [Facebook group post (title only; body not retrievable)](https://www.facebook.com/groups/881114026974681/posts/1764728698613205/)

### Inferences
- Deep clearance down to a few cents (the Penny app's "$0.03 item") appears to be visible per store online. The specific $0.01 state is the part that is hidden or inconsistent.
- A practical detector would therefore watch for a transition, not a price: an item at deep in-store clearance at store X that then (a) drops off the in-store clearance list, (b) reverts to regular price with zero on hand, (c) loses its price, or (d) shows "Not available in store" with a price. That yields a "likely penny" lead with unknown precision.
- The three vendor descriptions of what the listing does after an item pennies (reverts to full price; price removed; unavailable banner) may all be true for different items or at different times. No source measured how often each happens or the false-positive rate.
- Because the consumer app under-reports on-hand by one, a zero-on-hand reading does not mean the shelf is empty, which is consistent with penny items being findable at "0 in stock".

### Gaps
- No developer-level first-hand evidence (a captured JSON response showing `0.01` or a null price for a known penny SKU at a known store) was found on GitHub, r/webscraping, Hacker News or Slickdeals. All evidence is from vendor blogs and hunter guides.
- No measured precision/recall for any "likely penny" heuristic.
- Nothing equivalent for Lowe's. Whether Lowe's listings behave the same way after the final markdown is unknown.
- Whether the Home Depot app's in-store barcode-scan mode returns a different price than the website for the same store was asserted (Endless says the app scanner is fresher) but never demonstrated with data.

## 4. Official routes: public, partner and affiliate APIs

### Takeaway
Neither retailer offers a public product API. Home Depot's affiliate programme (run on Impact) provides a daily product data feed, and nothing I found suggests it carries store-level price or stock.

### Cited Findings
- Home Depot's own affiliate page says: "We provide a customizable affiliate dashboard, up-to-date data feeds along with a wide variety of banner ads and text links." — [homedepot.com affiliate program page](https://www.homedepot.com/c/SF_MS_The_Home_Depot_Affiliate_Program)
- Third-party descriptions say the programme runs on Impact with a "daily product data feed". — [Geniuslink](https://geniuslink.com/blog/home-depot-affiliate-program/); [Prosociate](https://prosociate.com/home-depot-affiliate-program/)
- "No public product API is open for anyone to sign up for and query" at Home Depot; the site runs on the internal federation-gateway, "undocumented and changes without notice". — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- "Home Depot has no public shopper API" (Supplier Hub and Service Provider portals exist for other purposes). — [Zinc blog index entry (1 Nov 2026)](https://www.zinc.com/blog/lowes-api)
- Lowe's: Developer Hub gated to approved partners; Mirakl marketplace API for sellers; Vendor Gateway EDI for suppliers; PunchOut for enterprise buyers. None allows external developers to browse products. — [Zinc](https://www.zinc.com/blog/lowes-api)
- An independent profile says Lowe's "operates a developer portal ... provides partners and developers access to product, inventory, pricing, and store APIs". — [API Evangelist profile](https://github.com/api-evangelist/lowes)

### Inferences
- An affiliate feed that refreshes daily and is built for linking to online product pages would at best carry a national or default online price. It would not show a store's clearance markdown, and could not show a penny.
- The API Evangelist line and the Zinc description are compatible: Lowe's has product/inventory/pricing APIs, but only for contracted partners.

### Gaps
- I did not find the Impact feed's field specification, so the absence of store-level fields is unconfirmed.
- I did not find Lowe's affiliate programme details (network, whether a product feed exists). The task brief suggested CJ; I could not confirm it.
- No information on whether either retailer licenses store-level data to partners commercially, or on what terms.

## 5. Third-party commercial APIs and datasets

### Takeaway
Several commercial APIs return Home Depot price and stock for a named store, at roughly $1 to $9 per thousand requests on published plans; fewer cover Lowe's, and at higher unit cost. BigBox API, the best-known Home Depot API, was shut down on 2 November 2026. None documents a penny or final-markdown field.

### Cited Findings
- SerpApi Home Depot Search API: parameters `store_id` ("filter the products by the specific store only") and `delivery_zip`; 24 results per page by default on the US site, 48 maximum per SerpApi's blog. — [SerpApi Home Depot Search API](https://serpapi.com/home-depot-search-api); [SerpApi blog](https://serpapi.com/blog/using-the-home-depot-search-api-from-serpapi/)
- SerpApi Home Depot Product API: takes `product_id`, `store_id`, `delivery_zip`; returns `price`, `promotion.save/percentage/original`, `upc`, `store_sku_number`, `fulfillment.options`. The documented sample is dated April 2024. — [SerpApi Home Depot Product API](https://serpapi.com/home-depot-product)
- SerpApi pricing: Free 250 searches/month (50/hour); Starter $25 for 1,000 (200/hour); Developer $75 for 5,000 (1,000/hour); Production $150 for 15,000 (3,000/hour); Big Data $275 for 30,000 (6,000/hour); Enterprise custom. — [SerpApi pricing](https://serpapi.com/pricing)
- A benchmark says that with SerpApi, "passing store_id with delivery_zip resolves price, pickup quantity and distance to that branch". — [AIMultiple](https://aimultiple.com/home-depot-scraping)
- BigBox API (Traject Data): "BigBox API was shut down on 2 November 2026. Home Depot data is now available through ScraperAPI, with Search, Product and Reviews endpoints." — [app.bigboxapi.com](https://app.bigboxapi.com/)
- BigBox's pricing page is still online and shows the former plans: $18/month for 500 requests and 1 custom ZIP; $66 for 10,000 requests and 5 ZIPs; $300 for 250,000 and 15 ZIPs; $800 for 1,000,000 and 25 ZIPs; $1,760 for 2,500,000 and 40 ZIPs; $3,200 for 5,000,000 and 50 ZIPs; $7,200 for 20,000,000 and 100 ZIPs. — [Traject Data BigBox pricing (stale; service shut down)](https://trajectdata.com/ecommerce/big-box-api/pricing/)
- ScraperAPI documents a Home Depot structured-data Search endpoint returning JSON. — [ScraperAPI docs](https://docs.scraperapi.com/structured-data-endpoints/e-commerce/homedepot/homedepot-search-api)
- Unwrangle Home Depot Product Data API: parameters `store_no` and `zipcode`; returns `price`, `price_reduced`, `discount.amount`; `store_no` in results is "deprecated - use fulfillment_options"; 2.5 credits per successful request (2 on Enterprise). Search and Category APIs also 2.5 credits. — [Unwrangle HD product docs](https://docs.unwrangle.com/homedepot-product-data-api/); [Unwrangle HD search docs](https://docs.unwrangle.com/homedepot-search-results-api/); [Unwrangle HD category docs](https://docs.unwrangle.com/homedepot-category-api/)
- Unwrangle Lowe's Product Data API: `store_no`; returns `price` in cents, `in_stock`, `inventory_quantity`, `store`; 10 credits per successful request (2 on Enterprise). — [Unwrangle Lowe's docs](https://docs.unwrangle.com/lowes-product-data-api/)
- Unwrangle plans: Starter from $99/month with 100,000 credits; Standard $249 with 300,000; Professional $499 with 750,000; Enterprise $999 with 2,000,000. — [Unwrangle Home Depot page](https://www.unwrangle.com/platforms/scrape-home-depot-api/)
- Scrape.do Home Depot API: `/plugin/homedepot/pdp` returns JSON "for one item at a store and zip code: store price, badges, stock, pickup and delivery"; `/plugin/homedepot/stores` resolves store IDs from ZIP or coordinates; 10 credits per successful request. A matching Lowe's API uses a store-scoped session. — [Scrape.do HD docs](https://scrape.do/documentation/homedepot-api/); [Scrape.do Lowe's docs](https://scrape.do/documentation/lowes-api/)
- Apify actor "Home Depot Prices Scraper" (1mp): input accepts `storeId` or `zipCode`, `clearanceOnly`, `dealsOnly`, `inStockOnly`, category URLs; output is one row per product with "store price, was-price, clearance price, store stock and quantity"; "$5 per 1,000 products"; 20 total users. — [Apify 1mp/home-depot-prices](https://apify.com/1mp/home-depot-prices)
- Other Apify actors advertise Home Depot "price, ratings, images, specs & store inventory" and lookup by product ID and ZIP. — [Apify mcdowell/home-depot](https://apify.com/mcdowell/home-depot); [Apify Home Depot API listing](https://apify.com/api/home-depot-api/python)
- Oxylabs Web Scraper API lists Home Depot as a target (search, product with parser, category via URL). Lowe's API pricing is listed as "Custom". — [Oxylabs HD docs](https://developers.oxylabs.io/products/web-scraper-api/targets/e-commerce/the-home-depot); [Oxylabs Lowe's page](https://oxylabs.io/products/web-api/scrape/ecommerce/lowes)
- Bright Data's Home Depot data fields per a benchmark: `final_price`, `initial_price`, `sale_price`, `price_range`, `store_name`, `ship_to_store`. — [AIMultiple](https://aimultiple.com/home-depot-scraping)
- OpenWeb Ninja advertises a "Real-Time Home Depot Data API" with "store-level and zip code localized pricing, inventory, and fulfillment". — [OpenWeb Ninja (vendor claim)](https://www.openwebninja.com/api/real-time-home-depot-data)
- ScrapingBee sells Lowe's and Home Depot scraper APIs that return rendered HTML or extracted JSON. — [ScrapingBee Lowe's](https://www.scrapingbee.com/scrapers/lowes-api/)
- Zinc offers search across Lowe's and Home Depot returning title, URL, price in cents and rating; it is an ordering API, not a store-inventory API. — [Zinc](https://www.zinc.com/blog/lowes-api)

### Inferences
- Effective unit cost on published plans: SerpApi about $9.17 per 1,000 searches at the Big Data tier ($275 / 30,000); Unwrangle Enterprise about $1.00 per 1,000 Home Depot or Lowe's requests ($999 / 2,000,000 credits at 2 credits each); Unwrangle Professional about $1.66 per 1,000 Home Depot requests and $6.65 per 1,000 Lowe's requests; Apify 1mp $5 per 1,000 product rows.
- All of these are real-time proxies over the same public web layer, so freshness equals the retailer site's freshness at request time, and they inherit the same blind spot on penny prices described in section 3.
- BigBox's ZIP-slot model (5 to 100 custom ZIP codes per plan) would never have fitted a 2,000-store sweep; its closure removes it regardless.
- SerpApi's throughput caps (6,000/hour at the top listed tier, about 144,000/day) would bound a daily sweep before price does.

### Gaps
- Bright Data: I could not retrieve current pricing or confirm store-ID targeting for its Home Depot or Lowe's scrapers and datasets. Searches returned only unrelated Bright Data product pages.
- ScraperAPI: per-request credit cost and whether its Home Depot endpoint accepts a store ID were not retrieved.
- Zyte: no Home Depot or Lowe's specific documentation found; only the 36% benchmark figure above.
- Scrape.do credit price in dollars not retrieved.
- Rate limits other than SerpApi's are unpublished or were not found.
- No vendor documents how often its Home Depot or Lowe's requests fail.

## 6. Scale math: requests per day and cost

### Takeaway
Brute-force monitoring of every in-store SKU at every store is out of reach (tens of millions of store-SKU pairs). Sweeping only each store's in-store clearance list is on the order of 60,000 to 120,000 listing requests per daily pass for Home Depot, which is roughly $2,000 to $4,000 a month at the cheapest published API rate, before the follow-up checks needed to infer pennies. Every figure below is my estimate.

### Cited Findings
- Store counts: 2,031 Home Depot stores in the US as of 20 Oct 2026. — [ScrapeHero](https://www.scrapehero.com/location-reports/Homedepot-USA/)
- A foot-traffic dataset recorded visits at 2,015 Home Depot and 1,762 Lowe's locations in Q3 2026. — [PassBy](https://passby.com/blog/the-home-depot-vs-lowes-foot-traffic/)
- Conflicting figure: another location dataset reports 2,497 Home Depot locations in the US as of 16 July 2026 (likely counts non-store or duplicate points of interest). — [xmap.ai](https://www.xmap.ai/brand-location-intelligence-reports/number-of-the-home-depot-locations-in-the-united-states-of-america)
- Lowe's "operates more than 1,700 home improvement stores across North America". — [Zinc](https://www.zinc.com/blog/lowes-api)
- Clearance density: across the 10 stores nearest one Sacramento-area ZIP, a vendor "logged 7,066 store-level clearance prices on 2,855 items in the 7 days to October 20, 2026". — [Endless (vendor claim)](https://endless.page/blog/home-depot-clearance-near-me-2026/)
- Clearance concentration: "for a typical clearance item in stock at 20 or more stores, the cheapest store was 29% below the typical store, and the lowest price sat at about 7% of stores." — [Endless (vendor claim)](https://endless.page/blog/home-depot-clearance-near-me-2026/)
- New clearance prices clustered Wednesday to Friday in September 2026 (Wed 749, Thu 578, Fri 588 drops vs 145 on Monday in that vendor's data). — [Endless (vendor claim)](https://endless.page/blog/home-depot-clearance-near-me-2026/)
- Listing pages return 24 products per call on Home Depot. — [Roundproxies](https://roundproxies.com/blog/scrape-home-depot/)
- The gateway refuses to page past 720 results. — [HDScanner README](https://raw.githubusercontent.com/KenStager/HDScanner/main/README.md)
- One brand at one store (Ryobi, 2,412 catalog products, 329 at the test store) takes a full scan of 10 to 30 minutes at 0.5 requests/second; the tool scans three times a day because "clearance persists for days rather than hours". — [HDScanner README](https://raw.githubusercontent.com/KenStager/HDScanner/main/README.md)
- Existing operators' coverage: one says it scans "the full Home Depot catalog across 2,000+ stores"; another reports "daily scans across 167 stores" with a public feed 48 hours behind; another shows a counter of 2,440,763 on its scanner page. — [Endless](https://endless.page/blog/home-depot-clearance-near-me-2026/); [myStoreAlert](https://www.mystorealert.com/blog/home-depot-clearance-guide); [RebelSavings](https://www.rebelsavings.com/)
- Unit prices used below: SerpApi $275 per 30,000 searches; Unwrangle Enterprise $999 per 2,000,000 credits at 2 credits per request; Apify 1mp $5 per 1,000 products. — [SerpApi pricing](https://serpapi.com/pricing); [Unwrangle](https://www.unwrangle.com/platforms/scrape-home-depot-api/); [Apify 1mp](https://apify.com/1mp/home-depot-prices)

### Inferences
- Brute force. Assuming about 35,000 in-store SKUs per store (the brief's "tens of thousands"; I found no citable figure): Home Depot 2,031 × 35,000 ≈ 71 million store-SKU pairs; Lowe's 1,762 × 35,000 ≈ 62 million. At 24 items per listing page that is about 3.0 million Home Depot and 2.6 million Lowe's requests per full pass. A daily pass at $1 per 1,000 requests would be about $5,600 a day, roughly $170,000 a month, and at SerpApi's listed rate about $1.5 million a month. Not viable.
- Clearance-only sweep, Home Depot. The Endless sample implies about 700 clearance prices per store per week (7,066 / 10). Treating that as the size of a store's clearance list: 700 / 24 ≈ 30 pages per store, so 2,031 × 30 ≈ 61,000 requests per pass. If lists exceed the 720 cap and must be split by category, assume up to double: about 120,000.
- Monthly cost of one Home Depot clearance pass per day (61,000 to 120,000 requests/day, 1.8 to 3.6 million/month): about $1,800 to $3,600 at Unwrangle's Enterprise rate (this exceeds the listed 2,000,000-credit plan, so a custom deal would be needed); about $16,800 to $33,000 at SerpApi's Big Data rate, and above its listed hourly throughput; about $213,000 at Apify 1mp's per-product price (2,031 × 700 × 30 × $0.005), which is priced for small watchlists, not sweeps.
- Lowe's adds a similar request count if a clearance listing can be had per store (unconfirmed, see section 2). At Unwrangle's Lowe's rate the same volume costs the same on Enterprise (2 credits) but four times as much on lower plans (10 credits vs 2.5).
- Penny inference adds product-level re-checks for items that vanish from a store's clearance list. If 10 to 50 items per store leave the list per day, that is 20,000 to 100,000 extra product requests a day for Home Depot.
- Running it in-house instead of through an API trades per-request fees for residential proxy and browser-session costs, and Home Depot's observed throttling (HTTP 206) and Akamai scoring. At HDScanner's courtesy rate of 0.5 requests/second, one session does 43,200 requests a day, so a 61,000-request pass needs at least two sessions running all day; the README's warning about a shared allowance suggests this would not simply scale by adding sessions.
- Cheaper designs exist: sweep only stores that have active users nearby (Endless says it "checks the stores members save first"), sweep three times a week around the Wednesday to Friday cluster, or sample high-yield categories. A user-demand-driven sweep of 200 stores is about one-tenth of the above.

### Gaps
- No citable figure for in-store SKU count per store at either retailer.
- The 700-per-store clearance estimate rests on one vendor's sample of 10 stores in one metro over one week. Real lists could be several times larger or smaller, and the figure counts price observations over seven days, not a point-in-time list length.
- No published cost or success rate for residential-proxy approaches at this volume.
- I could not confirm that any commercial API passes through the "In-Store Clearance" facet for an arbitrary store, except the Apify actor's `clearanceOnly` flag and category URL input.

## 7. How BrickSeek and similar checkers got store-level data, and why coverage broke

### Takeaway
BrickSeek has never published its method; public descriptions say it pulls publicly available retailer data (in effect the retailers' own website/app inventory endpoints), which is why coverage broke when a retailer changed what it exposed. I found no authoritative technical account.

### Cited Findings
- BrickSeek "is not officially affiliated with any retailer. It pulls publicly available data". — [Alejandro Rioja](https://alejandrorioja.com/what-is-brickseek-and-how-to-use-it/)
- BrickSeek's Home Depot checker took a ZIP and the Internet #; its Lowe's checker took a ZIP and Product # or UPC; each returned price, in-stock status and approximate quantity per nearby store. — [Hip2Save](https://hip2save.com/tips/brickseek-walmart-target/)
- A reader comment dated 21 Sept 2022: "Walmart changed the way they report items to outside vendors/third parties and Brickseek no longer works." — [Hip2Save comments (user comment, unverified)](https://hip2save.com/tips/brickseek-walmart-target/)
- A competitor's review: BrickSeek "works" for checking price and stock on a known SKU at a specific store; "inventory numbers come from retailer systems, and the shelf can move faster than the feed"; complaints are "about lag and misses". — [Scavenger compare page (vendor claim)](https://scavenger.ai/compare/brickseek-review)
- BrickSeek's own help says a local store may be missing from results when the item is not carried there. — [BrickSeek help](https://brickseek.com/help/local-store-missing)
- A 2019 r/Flipping thread asks "How does Brickseek do it?" — [r/Flipping (2019; body not retrievable)](https://www.reddit.com/r/Flipping/comments/b984df/how_does_brickseek_do_it/)
- A 2022 Slickdeals thread on in-store-only Home Depot clearance links BrickSeek as the lookup reference. — [Slickdeals thread (22 Feb 2022)](https://slickdeals.net/f/15635632-home-depot-clearance-deals-in-store-only-ymmv)
- Newer tools describe the same approach: one "pulls live pricing directly from Home Depot, Lowe's, Walmart, Walgreens, and Tractor Supply at the individual store level". — [RebelSavings](https://www.rebelsavings.com/)

### Inferences
- BrickSeek's inputs (Internet #, UPC, ZIP) map directly onto the retailer web lookups described in sections 1 and 2, which supports the "unofficial use of retailer endpoints" explanation.
- The failure mode is structural for anyone using this route: coverage depends on endpoints the retailer can change, rate-limit or put behind stronger bot protection without notice.

### Gaps
- No primary source (BrickSeek statement, engineer write-up, court filing) on its data acquisition.
- I did not confirm the current status of BrickSeek's Home Depot and Lowe's checkers in late 2026.
- The Walmart explanation is a single blog comment.

## 8. Alternative signals and open-source projects

### Takeaway
Crowd-sourced register confirmations are the only source that actually captures a $0.01 price, and at least two operators already collect them (reports and receipts). Open-source code exists for store-level Home Depot clearance monitoring and for Lowe's store pricing, both recently maintained, both small.

### Cited Findings
- PennyCentral asks users who verify a penny to "Report your find so the next shopper's list gets sharper", and offers a "Home Depot Clearance Finder" of clearance items "recorded at your store". — [PennyCentral guide](https://www.pennycentral.com/guide)
- Scavenger publishes member receipt photos with item, price paid, reference price, state and store number (e.g. a vanity at $0.01 vs $299.00 at FL store #6322), while noting receipt media "could not be retrieved for independent authentication". — [Scavenger](https://scavenger.ai/blog/home-depot-penny-items-explained)
- Verification methods available to a shopper in store: scan the package UPC at self-checkout; in-aisle price scanners where state law requires them (Massachusetts is named), which show "the same live price the register would give"; the Home Depot app scanner. — [PennyCentral guide](https://www.pennycentral.com/guide)
- Pitfalls for barcode capture: the shelf-tag barcode is not the product UPC; one SKU can carry different UPCs; scanning a QR code on the box can trigger an associate-assist popup. — [PennyCentral guide](https://www.pennycentral.com/guide)
- Tag features usable for image recognition: real clearance tags carry a date and a "WAS" price; newer tags print "CLEARANCE"; some print on white stock; yellow alone is not clearance. — [PennyCentral guide](https://www.pennycentral.com/guide)
- Behavioural risk: a penny sale "may alert staff — the system can flag a penny sale to an associate's handheld", and stores may then pull remaining stock. Home Depot policy "as of May 2026" reportedly says penny items reaching a point of sale should be sold, but practice varies by store. — [PennyCentral guide](https://www.pennycentral.com/guide)
- Open source, Home Depot: KenStager/HDScanner — Python CLI plus dashboard and Slack alerts, MIT licence, 5 stars, 2 forks, version 0.2.0 on 21 Aug 2026, commits through 25 Aug 2026, 807 tests; explicitly no proxy rotation, CAPTCHA solving or bot evasion; intended for one install watching the owner's own stores. — [KenStager/HDScanner](https://github.com/KenStager/HDScanner)
- Open source, Lowe's: omkarcloud/lowes-scraper — local API with 14 endpoints, requires Google Chrome to pass the bot check, also sold via RapidAPI with a 200-calls/month free plan; last commit 29 Oct 2026. — [omkarcloud/lowes-scraper](https://github.com/omkarcloud/lowes-scraper)
- Other GitHub listings are thin wrappers that funnel to paid scraping services. — [scraper-bank/Homedepot.com-Scrapers](https://github.com/scraper-bank/Homedepot.com-Scrapers); [danielshashko/home-depot-us-scraper](https://github.com/danielshashko/home-depot-us-scraper)
- A crowded field of consumer tools already exists: Penny (iOS), Scavenger (iOS, 25-mile ZIP scan), PennyLoot, PennyCentral, RebelSavings (formerly HD Deal Finder), myStoreAlert, Endless, HiddenClearances, DealHawk Pro, Deal Soldier. — [Penny](https://pennydeals.app/); [Scavenger](https://scavenger.ai/blog/scavenger-public-scan-review); [PennyLoot](https://www.pennyloot.com/blog/how-to-tell-if-home-depot-item-is-a-penny); [RebelSavings](https://www.rebelsavings.com/home-depot); [myStoreAlert](https://www.mystorealert.com/blog/home-depot-clearance-guide); [Endless](https://endless.page/blog/home-depot-clearance-near-me-2026/); [HiddenClearances](https://www.hiddenclearances.com/home-depot)

### Inferences
- The realistic architecture is hybrid: scraped per-store clearance data to generate ranked leads, and user scans or receipts to confirm pennies. The confirmed-penny data is the scarce asset, since every competitor can read the same public clearance prices.
- A confirmed penny at one store is weak evidence for other stores, given per-store markdown schedules, so crowd data has to be dense per store to be useful.
- Crowd confirmation has a built-in conflict: publicising a penny SKU prompts stores to pull it, and a penny sale itself can alert staff.
- HDScanner is the most useful public reference for Home Depot (facet walking, the 720 cap, HTTP 206 throttling), but it is a single-user tool and its author warns against scaling it.

### Gaps
- No open-source project was found that does image recognition of clearance tags, or that aggregates crowd-sourced scans.
- I could not verify that either open-source project works today; both are recent but small and untested by me.
- No data on how many user reports any crowd-sourced penny site receives, or their accuracy.
- GitHub issue threads documenting blocks or breakage were not retrieved.
