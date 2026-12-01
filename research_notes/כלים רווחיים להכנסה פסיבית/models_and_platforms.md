# Software business models and distribution platforms for semi-passive solo-developer income (2025-2026)

> Method note for the report writer: all findings below come from web-search result summaries gathered on 2026-12-01. Full-page fetches were not possible for the two pages attempted (barn2.com and feinternational.com are outside this session's allowed network domains), so no primary page was read end to end. Where a figure is tied to an official doc (Shopify, Atlassian, Wix, Rapid, Figma, monday.com, Apple) the search summary attributed it to that doc; everything else is a secondary blog or a founder self-report and is labelled as such. Where a summary gave a figure without naming which page it came from, I list the candidate source and mark it "attribution not verified".

## 1. For each model: revenue range, platform fees, distribution, support burden, churn, platform risk

### Takeaway
Fees are now low on most B2B marketplaces (0% on the first $1M at Shopify and Atlassian Forge, 0% in year one at Wix, 0% up to $200K at monday.com), so commission is rarely the deciding factor; the deciding factor is that earnings are extremely skewed everywhere, with the median listed product earning little or nothing. The highest-fee venues are Rapid (25%), mobile stores (15%), Figma (15%) and MCP marketplaces (15-20%).

### Cited Findings

**Fee / commission table (official-doc-attributed unless marked)**

| Platform | Developer keeps | Notes | Source |
|---|---|---|---|
| Shopify App Store | 100% of first $1M gross app revenue (from 1 Jan 2025), 85% above | Secondary source adds a 2.9% processing fee | [Shopify docs](https://shopify.dev/docs/apps/store/revenue-share); [digica.it](https://www.digica.it/blog/best-software-marketplaces.html) |
| Atlassian Marketplace (Forge) | 100% of first $1M lifetime Forge revenue from 1 Jan 2026 | Atlassian FAQ calls the 0% incentive temporary; pre-2026 Forge revenue counts against the $1M; standard rate rising 15% -> 16% (moved to 1 Apr 2026) -> 17% (1 Oct 2026) | [Atlassian blog](https://www.atlassian.com/blog/developer/updates-to-marketplace-revenue-share-2026); [timeline extension](https://www.atlassian.com/blog/developer/extended-timelines-for-marketplace-revenue-share-changes); [developer community thread](https://community.developer.atlassian.com/t/marketplace-revenue-share-updates-2026/91727) |
| monday.com apps marketplace | 85% after app reaches $200K lifetime revenue (program launched 1 Sep 2024) | Results imply 100% below the threshold but no source states it explicitly | [monday developer community](https://developer-community.monday.com/product-updates/marketplace-revenue-sharing-program-1228) |
| Wix App Market | 100% in first year, 80% after | Calculated after a 2.5% transaction fee and sales tax; older third-party sources still cite 70/30 | [Wix docs](https://dev.wix.com/docs/build-apps/launch-your-app/pricing-and-billing/about-monetizing-your-app); older figure in [TechCrunch launch coverage](https://techcrunch.com/?p=675002) |
| HubSpot App Marketplace | 100% (0% revenue share, no listing or certification fee) | Secondary sources only | [platformappstores.com](https://www.platformappstores.com/categories/crm-sales-clouds/hubspot-app-marketplace); [editorialge.com](https://editorialge.com/best-app-marketplaces-to-distribute-your-saas/) |
| Apple App Store | 85% under the Small Business Program (15% commission); enrollment required | EU terms changed effective 1 Oct 2026, 15% for most developers | [Apple](https://developer.apple.com/app-store/small-business-program/?page=2); [Apple newsroom, Aug 2026](https://apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union) |
| Google Play | 85% on auto-renewing subscriptions from day one; historically 15% on first $1M/yr and 30% above | One Oct 2026 guide says UK moved to 10% + 5% billing fee on first $1M; not confirmed from Google docs | [RevenueCat fee guide](https://www.revenuecat.com/blog/engineering/app-store-fees); [magora-systems.com](https://magora-systems.com/app-store-small-business-program/) |
| Rapid (ex-RapidAPI) | 75% (25% fee from 15 Nov 2025, plus PayPal payout fee) | Was 20% before; Nokia acquired RapidAPI technology and R&D team Nov 2024 | [Rapid payouts docs](https://docs.rapidapi.com/docs/payouts-and-finance) |
| Figma Community | 85% (flat 15% fee) | Figma is not approving new paid creators at this time; third-party payment is allowed | [Figma help](https://help.figma.com/hc/en-us/articles/12067637274519-About-selling-Community-resources) |
| Chrome Web Store | 100% but no built-in billing (Google removed Web Store payments in 2020); developer builds checkout and licensing | Secondary | [bigideasdb.com](https://bigideasdb.com/how-to-monetize-a-chrome-extension) (attribution not verified) |
| MCP marketplaces (Apify, MCPize, MCP Marketplace) | 80-85% | Directories such as Smithery and Glama pay nothing | [mcpize.com](https://mcpize.com/blog/mcp-business-models); [seosiri.com](https://www.seosiri.com/2026/09/mcp-monetization-gap-glama-smithery-developer-losses.html) |
| Browser game portals | Poki: 100% on traffic the developer brings, 50% on Poki-sourced traffic (indicative terms); GameDistribution 33%; GameMonetize 45%; Y8 50%; CrazyGames split unpublished (60% ads cited in jam terms only), EUR 100 payout minimum | Secondary guides | [cinevva Poki guide](https://app.cinevva.com/guides/publish-game-poki); [portalready.world](https://portalready.world/portals/); [cinevva CrazyGames guide](https://app.cinevva.com/guides/publish-game-crazygames) |
| WordPress via Freemius | Base 4.7% + 2.3% for WordPress products (other blogs say 7% total) | Conflicting secondary figures | [dmsi.gr](https://dmsi.gr/true-cost-wordpress-plugin-licensing/); [fungies.io](https://fungies.io/freemius-alternatives-wordpress-plugins-themes-2026/) |

**Revenue ranges by model**

- Shopify apps: one analysis estimates the median listed app earns under $1,000/month; a different blog reports a mean of ~$93K/yr per developer with the top quartile ~$167K. Neither is a primary dataset — [adsx.com](https://adsx.com/blog/how-much-shopify-app-developers-make); [mobiloud.com](https://www.mobiloud.com/blog/shopify-statistics)
- Mobile subscription apps (RevenueCat, verified platform data): 2024 report — median monthly revenue after one year under $50, and only 17.2% of apps cross $1,000/month — [MacRumors on the 2024 report](https://www.macrumors.com/2024/03/13/most-subscription-apps-do-not-make-money/)
- Mobile (2025 report): top 5% of new apps earn over 400x the bottom quartile, which makes no more than $19 after year one (TechRepublic describes the $8,880 vs $19 comparison as two years, so the window is inconsistent across sources); median revenue per install after 60 days is $0.31 — [RevenueCat 2025](https://revenuecat.com/state-of-subscription-apps-2025); [RevenueCat launch post](https://revenuecat.com/blog/company/the-state-of-subscription-apps-2025-launch); [TechRepublic](https://www.techrepublic.com/fr/article/news-apps-revenue-developers/)
- Mobile (2026 report): revenue after a year is around $72/month (the summary called this an average), top 10% make $2,500+/month — [RevenueCat SOSA 2026](https://www.revenuecat.com/sosa-26-insights)
- Mobile retention: cheap annual plans retain up to 36.0% after a year; high-priced monthly plans 6.7% — [RevenueCat 2025](https://revenuecat.com/state-of-subscription-apps-2025)
- Micro-SaaS: median revenue-generating micro-SaaS ~$145 MRR, ~70% under $1,000 MRR, 6.1% above $10,000 MRR (BigIdeasDB tracking, via third-party blog); median profitable micro-SaaS ~$4.2K MRR at 64-76% margins (attributed to Freemius 2025 by a third-party blog, not verified against Freemius) — [mean.ceo](https://blog.mean.ceo/?p=11213)
- Micro-SaaS churn: 5-10% monthly cited for low-touch micro-SaaS; ~90% median gross revenue retention for B2B SaaS generally. Not comparable benchmarks — [winsavvy.com](https://winsavvy.com/?p=66887)
- WordPress plugins: among Freemius makers with at least $1,000 in sales (2024 data, secondhand), the average earned ~$43K/yr; top makers above $700K — [Freemius blog](https://freemius.com/blog/how-wordpress-plugin-developers-make-money/) (attribution not verified; could be [jakeinsight.com](https://jakeinsight.com/side-income/2026-03-30-recurring-revenue-from-wordpress-plugin-developmen/))
- Chrome extensions (all self-reported): Superpower ChatGPT, solo founder, five-figure MRR (~$20-30K per a Sept 2024 summary); Easy Folders $3,700 MRR and $42K total six months post-launch; AI Toolbox (two people) five-figure MRR with 35K users; low end $22/month and $100 MRR after two years — [Indie Hackers](https://www.indiehackers.com/post/building-a-free-chrome-extension-in-3-days-and-turning-it-into-a-5-figure-mrr-ecosystem-3rIbjigZxiFsrgqJjJYp); [Easy Folders](https://www.indiehackers.com/product/easy-folders/6-months-post-launch-my-chrome-extension-has-hit-3-700-in-mrr-and-42-000-in-total-revenue--O3qs28VAnAkcJw0j--M); [AI Toolbox](https://www.indiehackers.com/post/leveraging-a-marketplace-and-existing-user-bases-to-hit-a-5-figure-mrr-in-two-years-ltsw3AYvsvslFIYZtYZG); [$22/month](https://www.indiehackers.com/post/mrr-update-22-month-from-chrome-extensions-05b6ca4f40)
- Boilerplates/templates: ShipFast (one-time purchase, $199-$299) shows $1,273,440 all-time revenue on TrustMRR (reads Stripe data, but the tracker is owned by ShipFast's founder) and $548 in the latest 30-day snapshot; a newsletter reports its affiliate program closed because revenue "dropped significantly, mostly due to AI" — [TrustMRR](https://trustmrr.com/startup/shipfast); [highsignal.io](https://www.highsignal.io/boilerplate-revenue-crash/)
- Browser games: guide estimates of $200-$2,000/month for a well-performing casual portal game, or $500-$3,000/month for a first web game; another site withdrew its income ranges as unsupported — [bountyboard.gg](https://www.bountyboard.gg/blog/how-to-monetize-an-html5-game); [cinevva](https://app.cinevva.com/guides/web-game-monetization); [playfox.org](https://playfox.org/news/indie-dev-revenue/)
- MCP servers: see section 5.

### Inferences
- With commissions at or near 0% on Shopify, Atlassian Forge, Wix (year one), monday.com (under $200K) and HubSpot, the practical cost of a marketplace is no longer the fee but competition for placement and dependence on the platform's rules.
- Atlassian's 0% tier is the least durable: it is explicitly temporary and the underlying standard rate is rising to 17%.
- One-time-purchase products (boilerplates, templates) are the least recurring: the ShipFast curve shows revenue can collapse from six figures a month to hundreds when the category is commoditised by AI coding tools.
- Chrome and WordPress give free distribution but push billing, licensing and tax onto the developer, which adds a merchant-of-record fee (section 4) and support work.

### Gaps
- No data found on Slack Marketplace, Notion (templates/integrations), Zapier/Make integration monetisation, or one-time-purchase desktop tools; the single combined search returned only Figma results.
- No earnings data found for Atlassian, monday.com, Wix or HubSpot app developers at solo scale.
- No AdSense RPM figures for ad-supported web tools were returned.
- Shopify 2.9% processing fee and HubSpot 0% share come from secondary blogs, not official docs.
- Churn figures specific to marketplace apps (e.g. Shopify merchant churn) were not found.

## 2. Which marketplaces are under-served relative to demand; median/top earnings per marketplace

### Takeaway
I found no reliable apps-per-customer or median-earnings dataset for any marketplace; the only verified distribution data is RevenueCat's for mobile, and it shows a median near zero. Shopify is the best documented and looks crowded, while Atlassian's scale ($7B cumulative app sales) is the only hard signal of high B2B spend.

### Cited Findings
- Shopify app counts conflict across sources: 12,320 (Jan 2025), 17,591 active (Apr 2026), over 21,000 at end of 2025 (citing Shopify FY2025 filings) — [meetanshi.com](https://meetanshi.com/blog/shopify-app-store-statistics/); [craftberry](https://craftberry-silk.vercel.app/articles/shopify-app-store-statistics); [clickpost.ai](https://www.clickpost.ai/en-us/blog/shopify-statistics)
- 7,874 Shopify partners had listed apps in a 2025 count, most with a single app — [meetanshi.com](https://meetanshi.com/blog/shopify-app-store-statistics/)
- A Barn2 analysis is titled "The average Shopify app is doing worse than you think" (content could not be fetched) — [barn2.com](https://barn2.com/blog/shopify-app-store-saturation/)
- Atlassian reports $7 billion in cumulative paid Marketplace app purchases across Cloud, Data Center and Server since paid apps launched. This is gross lifetime sales, not developer payouts — [Atlassian](https://www.atlassian.com/blog/teamwork/atlassian-marketplace-7-billion)
- Cloud hyperscaler marketplaces (AWS, Microsoft, Google Cloud) are reported at 3% or less for SaaS vendors (secondary) — [digica.it](https://www.digica.it/blog/best-software-marketplaces.html)
- Figma is closed to new paid creators, which removes it as an entry point for built-in billing — [Figma help](https://help.figma.com/hc/en-us/articles/12067637274519-About-selling-Community-resources)
- FE International published a 2026 piece on marketplace-app M&A (valuations and deals); content could not be fetched — [FE International](https://www.feinternational.com/blog/marketplace-apps-ma-2026)

### Inferences
- If Shopify's app count roughly doubled between early 2025 and end of 2025 (12K to 21K), that would be consistent with AI-assisted building flooding the store after the 0% change; but the sources may count differently, so this is a hypothesis, not a finding.
- monday.com and Wix structuring their terms as "0% until you are established" suggests they are still trying to attract developers, which is weak evidence of under-supply compared with Shopify.
- B2B marketplaces priced per seat (Atlassian, monday.com, HubSpot) plausibly yield higher revenue per install than consumer stores, but I found no per-app data to confirm it.

### Gaps
- No apps-per-merchant or apps-per-user ratio for any marketplace.
- No median or top-decile earnings for Atlassian, monday.com, Wix, HubSpot, Slack, Chrome Web Store or Figma.
- Shopify does not appear to publish a median developer earnings figure; the under-$1,000/month median is a third-party estimate.
- The Barn2 and FE International pages need to be read directly (hosts must be allowed in the session's network settings).

## 3. How passive is it really: weekly hours and what breaks

### Takeaway
No rigorous survey of maintenance/support hours exists in what I found; public founder accounts suggest 3-5 hours/week under $5K MRR rising to 10-20 hours above $25K MRR, so "passive" in practice means part-time. The documented breakages are platform term changes, search-traffic loss and category commoditisation by AI.

### Cited Findings
- Pattern across public founder accounts (not a controlled survey): ~3-5 hours/week on support under $5K MRR, 5-10 hours from $5K to $25K, 10-20 hours above — [groundworkblog.com](https://groundworkblog.com/articles/micro-saas-customer-support-solo-founder)
- Other guide estimates: 10-25 hours/week total to run a live micro-SaaS; 5-10 hours/week on support, updates and growth — [completapp.com](https://completapp.com/micro-saas); [greyjournal.net](https://greyjournal.net/hustle/micro-saas-ideas-solo-founders-2026/) (attribution between these two not verified)
- MicroConf State of Independent SaaS 2021 (older; 673 respondents, 534 completed): only 25% of founders work a 40-49 hour week and almost half work 10-39 hours. This is total hours, not support hours — [HN discussion of the report](https://news.ycombinator.com/item?id=26092913); [report slides](https://www.slideshare.net/FiratDemirel/micro-conf-2021-the-state-of-independent-saas-report)
- Solo founders were 56% of respondents in the 2020 MicroConf report and 39% in the 2024 report (per a secondary source; different samples) — [2020 report](https://static1.squarespace.com/static/5d6fd1b92a7aeb00017966dd/t/5e291fc7d2e9fa1df81e2a8c/1579753464656/sois); [shno.co](https://www.shno.co/marketing-statistics/micro-saas-launch-statistics)
- What breaks — platform terms: Rapid raised its fee from 20% to 25% in Nov 2025; Atlassian is raising its standard rate to 17% and penalising the older Connect framework in favour of Forge; Figma stopped approving new paid creators; Lemon Squeezy (acquired by Stripe in 2024) pointed users toward migrating to Stripe Managed Payments in Jan 2026 — [Rapid docs](https://docs.rapidapi.com/docs/payouts-and-finance); [Atlassian community](https://community.developer.atlassian.com/t/forge-delivery-vs-the-upcoming-atlassian-connect-penalty/94195?page=2); [Figma help](https://help.figma.com/hc/en-us/articles/12067637274519-About-selling-Community-resources); [alexcloudstar.com](https://alexcloudstar.com/md/blog/merchant-of-record-indie-saas-2026/)
- What breaks — search traffic: of 11 directory sites audited via Ahrefs in April 2026, only one was still growing and about two-thirds had lost 21-98% of US organic traffic over 24 months (self-published by an operator in the sample) — [directorygems.com](https://www.directorygems.com/case-study/how-directory-sites-survive-ai-era)
- Google's March 2026 scaled-content-abuse enforcement reportedly removed 50-80% of traffic from low-value programmatic sites (single blog, unverified) — [alexcloudstar.com](https://alexcloudstar.com/blog/programmatic-seo-2026-indie-hackers/)
- Organic click-through on queries that trigger AI Overviews fell 58% in 2025 per an Ahrefs study of 300,000 keywords (widely repeated secondary citation) — [quickseo.ai](https://quickseo.ai/blog/programmatic-seo-stats-2026-is-pseo-still-viable-in-the-ai-search-era) (attribution not verified)
- Programmatic sites with proprietary, refreshed structured data (Wise, Zapier, Canva, TripAdvisor) are reported to keep growing; Zapier cited at 16.2M organic visitors from 70,000+ programmatic pages — [quickseo.ai](https://quickseo.ai/blog/programmatic-seo-stats-2026-is-pseo-still-viable-in-the-ai-search-era)
- What breaks — AI commoditisation: ShipFast's 30-day revenue fell to $548 against $1.27M lifetime — [TrustMRR](https://trustmrr.com/startup/shipfast)

### Inferences
- Programmatic-SEO sites and directories are the least "passive" model on a risk basis in 2026: effort is low but the income can disappear without any action by the owner.
- Marketplace apps trade marketing work for compliance work (framework migrations such as Atlassian Connect to Forge, review requirements), which is forced maintenance on the platform's timetable.
- Support hours appear to scale with revenue, so a product is most passive when it is small; there is no evidence here of a model that is both high-revenue and near-zero-hours.

### Gaps
- No survey data on weekly maintenance/support hours by model (marketplace app vs mobile vs API).
- No sourced examples of breakage from LLM model price or deprecation changes hitting indie products.
- No data on Chrome Manifest V3 or Shopify API-version migration burden.
- The MicroConf hours data is from 2021 and should be treated as dated.

## 4. Realistic running costs and margins for AI-powered products

### Takeaway
Payment handling costs roughly 3-6% of revenue depending on whether a merchant of record is used, and AI-first products run at about 50-60% gross margin versus 70-90% for conventional SaaS. Flat-rate pricing on top of metered LLM costs is the main margin risk.

### Cited Findings
- Paddle and Lemon Squeezy both charge 5% + 50 cents per transaction, no monthly fee, and act as merchant of record handling global tax — [dodopayments.com](https://dodopayments.com/blogs/paddle-vs-lemon-squeezy/)
- Polar: base listed as 4% + 40 cents; a Pro plan at $20/month + 3.8% + 40 cents; one source says Polar raised its headline rate by 25% in 2026, so the current figure is unclear — [dev.to comparison](https://dev.to/devtoolpicks/polar-vs-lemon-squeezy-vs-creem-in-2026-which-mor-is-right-for-indie-hackers-506m); [flaviocopes.com](https://flaviocopes.com/payment-provider-fees/) (attribution not verified)
- Stripe Managed Payments adds a 3.5% merchant-of-record fee on top of standard card fees, often quoted above 6% all-in; plain Stripe is 2.9% + 30 cents and is not a merchant of record (Stripe Tax ~0.5% extra) — [alexcloudstar.com](https://alexcloudstar.com/md/blog/merchant-of-record-indie-saas-2026/); [dev.to](https://dev.to/jettfu/stripe-vs-paddle-vs-lemon-squeezy-fee-comparison-2026-2c77)
- At $10,000/month in sales, one blog's table puts Polar Pro near 4.8% and Paddle/Lemon Squeezy at 6.0% — [flaviocopes.com](https://flaviocopes.com/payment-provider-fees/)
- AI company gross margins averaged 52% in ICONIQ's January 2026 data, up from 41% in 2024 (via secondary analysis) — [getmonetizely.com](https://www.getmonetizely.com/blogs/the-economics-of-ai-first-b2b-saas-in-2026) (attribution not verified; possibly [SaaStr](https://www.saastr.com/have-ai-gross-margins-really-turned-the-corner/))
- AI-first products commonly cited at ~50-60% gross margin versus 80-90% for traditional SaaS; fast-growing AI startups as low as ~25% early — [softwareseni.com](https://www.softwareseni.com/why-ai-gross-margins-are-so-much-lower-than-saas-and-what-that-means-for-your-business/); [cloudzero.com](https://www.cloudzero.com/blog/ai-gross-margin)
- Token prices fell from about $60 to about $0.06 per million tokens since 2021 while enterprise LLM API spend grew 320%, driven by heavier per-user usage — [softwareseni.com](https://www.softwareseni.com/why-ai-gross-margins-are-so-much-lower-than-saas-and-what-that-means-for-your-business/) (attribution not verified)
- A Cursor analysis estimates ~85% margin on ordinary requests (assuming ~1,500 tokens each) but only ~17% on complex tasks billed at a 20% markup — [Medium](https://medium.com/gptalk/your-best-ai-customers-are-probably-your-least-profitable-ones-8ad56de9f7b9) (attribution not verified)
- Median profitable micro-SaaS reported at 64-76% margins (third-party attribution to Freemius 2025) — [mean.ceo](https://blog.mean.ceo/?p=11213)
- Freemius data: hybrid pricing (base subscription plus usage-based expansion) shows a 21% median revenue uplift versus 18% for flat pricing — [Freemius](https://freemius.com/blog/state-of-micro-saas-2025/)

### Inferences
- Stacking costs for an AI product sold through a marketplace with 0% commission and a merchant of record: ~5-6% payment/MoR plus 40-50% inference leaves roughly 45-55% before hosting; the same product on Rapid (25%) or an MCP marketplace (15-20%) would be materially thinner.
- Usage-based or hybrid pricing protects margin against heavy users and is also what Freemius's data associates with higher revenue uplift, so it is the safer default for AI products.
- Marketplaces with built-in billing (Shopify, Atlassian, Wix, monday.com) remove the merchant-of-record fee entirely, which is worth ~5% of revenue relative to Chrome/WordPress/self-hosted SaaS.

### Gaps
- No indie-specific data on hosting or LLM spend as a share of revenue; all margin benchmarks are for venture-scale AI companies.
- No official pricing pages were read for Paddle, Lemon Squeezy, Polar or Stripe; all fee figures are from third-party comparisons.
- Current Polar pricing is unresolved between sources.

## 5. New 2025-2026 AI-agent opportunities and whether anyone is earning

### Takeaway
Paid MCP servers and agent marketplaces exist and take 15-20%, but reported earnings are small and concentrated: fewer than 5% of MCP servers reportedly earn anything, and typical earners sit around $500-$3,000/month by creator self-report. OpenAI still has no broad usage-based payout for ChatGPT apps or GPTs, so that route currently pays only through a business behind the app.

### Cited Findings
- Less than 5% of MCP servers earn a single dollar, per a vendor-published report — [settlegrid.ai](https://settlegrid.ai/learn/state-of-mcp-2026) (attribution not verified; vendor source)
- Creator-reported range: most public MCP servers that earn real money are in the $500-$3,000/month band with a small long tail above; others report $50/month to $2,000+ — [godberrystudios.com](https://godberrystudios.com/posts/how-to-monetize-mcp-servers-2026/); [dev.to](https://dev.to/krisying/mcp-servers-are-the-new-saas-how-im-monetizing-ai-tool-integrations-in-2026-2e9e) (attribution not verified)
- Top Apify Store developers reported at about $2K/month in a vendor report — [settlegrid.ai](https://settlegrid.ai/learn/state-of-mcp-2026) (attribution not verified)
- Marketplace cuts: Apify 80% to developer, MCPize 80-85%, MCP Marketplace 85%; payouts on a schedule; directory listings (Smithery, Glama) generally pay nothing — [mcpize.com](https://mcpize.com/blog/make-money-with-mcp); [seosiri.com](https://www.seosiri.com/2026/09/mcp-monetization-gap-glama-smithery-developer-losses.html)
- Agent micropayments (x402): the market settled $197,149 across 523 services, with 86% going to a single service — [settlegrid.ai](https://settlegrid.ai/learn/state-of-mcp-2026) (attribution not verified)
- 21st.dev's widely cited "$10K MRR in six weeks" is an unverified founder claim — [dev.to guide](https://dev.to/shekharp1536/how-to-monetize-mcp-servers-in-2026-the-complete-developers-guide-6bk) (attribution not verified)
- ChatGPT apps: as of a September 2026 guide, there is no broad system paying app developers for usage; money comes from an existing business model around the app — [stealwhatworks.com](https://stealwhatworks.com/blogs/news/chatgpt-apps-make-money-now)
- GPT builder revenue sharing is still described as a future plan; OpenAI's Agentic Commerce Protocol with in-chat instant checkout was described as slated for 2026 with the transaction cut undetermined, and I found no confirmation of launch terms — [getchatads.com](https://www.getchatads.com/blog/what-is-chatgpt-apps-sdk/); [snaplama.com](https://www.snaplama.com/blog/how-to-create-chatgpt-apps-and-monetize-them-complete-2026-guide)
- Scale of the ChatGPT audience: over 900 million weekly users and over 50 million subscribers in February 2026; ads for Free and Go users began 9 February 2026 and reached a $1 billion annualised run rate in under 200 days — [dev.to](https://dev.to/marcusykim/chatgpt-ads-hit-1b-what-beginner-ai-app-builders-should-learn-about-monetization-in-2026-3225); [thrad.ai](https://www.thrad.ai/content/how-does-chatgpt-make-money)
- Rapid, the main paid-API marketplace, now takes 25% — [Rapid docs](https://docs.rapidapi.com/docs/payouts-and-finance)

### Inferences
- Agent-tool monetisation in late 2026 looks like the mobile app store in distribution shape (a few winners, median near zero) but with far smaller absolute sums: $197K total settled across 523 x402 services is negligible as a market.
- The realistic near-term use of MCP servers and ChatGPT apps for a solo developer is as a distribution channel into an existing paid product, not as a standalone income source.
- Nearly all MCP earnings data comes from vendors selling monetisation tooling, so even the modest figures should be read as an upper bound.

### Gaps
- No verified (payment-processor-backed) earnings for any individual MCP server developer.
- No official OpenAI documentation was retrieved on GPT Store payouts, ChatGPT app monetisation or Agentic Commerce Protocol fees.
- No data on Anthropic, Google or Microsoft agent/connector marketplaces paying developers.
- No data on usage-based API earnings outside Rapid's fee schedule.
