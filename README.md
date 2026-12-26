# cherry servers reddit: What Users Really Say About Pricing, Support, Port 25 and Bare Metal Value

**The short answer:** Reddit’s impression of Cherry Servers is broadly positive on bare-metal hardware, pricing, control and support, but it is not a good default choice for running your own mail server. Buyers also need to check location-specific IPv6 availability, stock and any one-time setup fee before treating the monthly price as the complete cost.

I have not used the servers myself, so this is not a disguised “I tested it” review. It is a close reading of the Reddit experiences available, cross-checked against Cherry Servers’ current official plan data, deployment pages and policies. **Disclosure:** links marked with 👉 are affiliate links. I may earn a commission if you order through them, at no extra cost to you.

## Buy now, or check the details first?

- **Choose Cherry Servers if** you want dedicated hardware, a large traffic allowance, public network access and responsive human support without building on a conventional VPS.
- **Pause if email is the main workload.** Two separate Reddit discussions describe restrictions on outbound SMTP. One user reports heavily throttled—not completely blocked—outbound port 25; another warns that SMTP services are limited and outgoing email is monitored. Those accounts are consistent with a provider taking spam prevention seriously, but they are not consistent with “cheap mail-server hosting.”
- **Still comparing?** Start with the [official live Cherry Servers plans](https://www.cherryservers.com/?affiliate=0CQVNCGA), then return to the pricing and email sections below. Live availability matters here: several attractive configurations can show as out of stock or pre-built only.

## Current Cherry Servers plans and verified pricing

The table combines plans visible in Cherry Servers’ official plan API and its official deployment page. I have not filled gaps with guessed prices. Unless a longer billing cycle is listed, the figure below is monthly and excludes tax where the official data explicitly marks pricing as untaxed.

| Plan | Verified price and billing | Hardware and key differences | Stock/status note | Order |
| --- | ---: | --- | --- | --- |
| AMD Ryzen 7700X | **€159/mo**; €0.272/hour; quarterly €453.15; annual €1,621.80 | 8 cores/16 threads, 4.5–5.4 GHz; 64 GB ECC DDR5; 2 × 1 TB NVMe; 10 Gbps NIC; 100 TB bandwidth | The earlier Reddit test quoted EUR 160/month for a similar configuration. Current official monthly pricing is €159. | [Open Cherry Servers to order the 7700X](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD Ryzen 7950X | **€199/mo**; €0.341/hour; quarterly €567.15; annual €2,029.80 | 16 cores/32 threads, 4.5–5.7 GHz; 128 GB ECC DDR5; 2 × 1 TB NVMe; 10 Gbps NIC; 100 TB bandwidth | Double the Ryzen 7700X core count for €40/month more at monthly rates. | [Check the Ryzen 7950X in the official portal](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD Ryzen 9900X | **€196/mo** | 12 cores/24 threads; 4.4–5.6 GHz; 100 TB traffic included | Listed on the official deployment page; confirm availability for your location. | [Configure the Ryzen 9900X](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD Ryzen 9950X | **€349/mo** | Flagship Ryzen configuration shown with 100 TB traffic; deployment page describes support for DDR5-5600 and AVX-512 | The deployment example also displayed a **€99 one-time custom server setup fee**, making its initial amount **€448**, followed by **€349/mo** renewal. That fee is tied to non-standard hardware or configuration requirements, not a universal charge on every plan. | [Check Ryzen 9950X configuration costs](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD EPYC 9124P | **€359/mo** | 16 cores/32 threads; up to 10 Gbps; 100 TB traffic; optional GPU noted on the deployment listing | The captured listing showed only one left and also marked related configuration text as out of stock, so verify the live selector rather than assuming availability. | [Check EPYC 9124P availability](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD EPYC 9254P | Live price not visible in the retrieved official data | 24 cores/48 threads, 2.9–4.15 GHz; 192 GB ECC REG DDR5; 2 × 1 TB NVMe; 10 Gbps NIC; 100 TB bandwidth | Do not budget from a third-party estimate; open the live configurator for the final price. | [Get the current EPYC 9254P quote](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD Ryzen 7900 | **€179/mo** when listed | 3 Gbps; 100 TB traffic included | Official deployment listing said **out of stock**. | [Check whether Ryzen 7900 is back](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| AMD Ryzen 9700X | Live price was not visible in the retrieved listing | Up to 10 Gbps; 100 TB traffic included | Official listing said **out of stock**, with **pre-built available**. A pre-built configuration may differ from what you intended to customize. | [View available pre-built Cherry Servers](https://www.cherryservers.com/?affiliate=0CQVNCGA) |

The discounted longer terms on the two API-verified Ryzen plans are worth understanding before choosing:

- **7700X quarterly:** €453.15 every three months, equivalent to €151.05/month. Annual billing at €1,621.80 works out to €135.15/month.
- **7950X quarterly:** €567.15 every three months, equivalent to €189.05/month. Annual billing at €2,029.80 works out to €169.15/month.

Annual prepayment reduces the effective rate substantially, but it also increases your exposure if the location, network or mail policy turns out not to fit. The hourly option or a shorter commitment is the more conservative way to validate an unfamiliar workload. Also compare the checkout total with the renewal total: in the custom Ryzen 9950X example, the extra €99 appears once and does not become part of the €349 monthly renewal.

All of the API-verified bare-metal plans above include **100 TB of bandwidth** and a **10 Gbps NIC**. That is a meaningful differentiator for storage, replication, media and high-throughput application workloads. It should not be confused with unlimited network use, and the Reddit claim that traffic overage costs $0.50/TB was one user’s comment rather than an official rate I could verify here. If overage will affect your budget, confirm the current rate in the order interface before deploying.

## What Reddit users actually like

The useful signal is not a generic “great host” comment. It is where the experience matches the official specifications.

One user testing a Ryzen 7700X configuration with 8 cores at 4.5 GHz, 64 GB of 4800 MHz memory, two 1 TB NVMe drives and a 10 Gbps NIC paid around EUR 160/month. That aligns closely with the current official €159 monthly listing, although memory details and final configuration can vary.

The same user’s assessment of the client panel was nuanced: good enough to use, better than Netcup in their opinion, but less feature-complete than Hetzner. That is a fair expectation to set. “Full bare-metal control” and “an interface as mature as a long-established cloud platform” are different claims. The official service terms also allow Cherry Servers to modify network, routing, system or service configurations, and hardware or software, provided this does not materially harm the service. This is standard infrastructure-provider language, not a promise that every panel feature remains fixed.

Support is the strongest recurring positive theme outside Reddit. Cherry Servers’ deployment page advertises technical support with an average response target of **45 seconds through live chat** and **15 minutes through tickets**, available **24/7**. Those are provider-stated response figures, not a guarantee that every problem will be solved in that time.

Trustpilot provides a broader, though imperfect, check: at the time of the retrieved snapshot it showed **4.5/5 from 172 reviews**, with 82% five-star and 6% one-star ratings. Recent review titles and excerpts frequently mention fast, professional or friendly support, reliability and ease of use. Criticism exists too, including billing/refund dissatisfaction and at least one identity-verification complaint. Review scores are easy to over-read: satisfied customers often write vaguely, while unhappy customers describe specific problems in detail. The practical conclusion is narrower and more credible—support appears to be a genuine strength for many customers, not proof that every ticket or refund case goes smoothly.

## The SMTP problem: plan on using a relay, not direct sending

For anyone arriving from a search about Reddit and mail servers, this is the section that can save you a wasted deployment.

One Reddit buyer specifically wanted Cherry Servers because OVH’s IP costs and mail-related IP reputation were frustrating them. A reply warned that Cherry Servers’ SMTP services were limited and outgoing email traffic monitored. A later user then described a hands-on problem from the other direction: they had moved a new project from DigitalOcean, found outbound port 25 heavily throttled, and used **Amazon SES** to get mail working. They emphasized that port 25 was **not completely blocked**, but restricted enough to be painful. Their volume was only about **20 emails per day across several domains**, yet they still considered the SMTP relay setup cumbersome.

That does not prove every customer receives the same throttle, nor does it prove port 25 is universally blocked. It does establish that “low-cost dedicated server” should not be read as “unrestricted outbound SMTP.”

Cherry Servers’ abuse process supports that interpretation. The company says abuse reports can involve copyright, spam and phishing, among other categories, and that it may immediately block the associated **IP address, domain, link or port** when necessary. Its terms also let it adjust network and routing configurations. Monitoring outbound mail and restricting high-risk ports are therefore consistent with its broader abuse posture, even though those documents do not publish a simple, universal port-25 quota I can quote.

For a new project, the sensible architecture is:

1. Keep the Cherry Servers machine for the application, database, storage or web workload.
2. Use an established transactional email provider for delivery.
3. Authenticate the sending domain properly and keep application sending separate from any attempt to run a full inbound/outbound mailbox host.
4. Before ordering specifically for mail, ask support in writing what applies to your exact region, plan, ports and expected volume. Keep the answer with your deployment notes.

If your real requirement is running traditional mailboxes on your own IP space, a provider that explicitly permits that workload is the better buy. Saving money on the server while rebuilding mail infrastructure and debugging reputation is not a saving.

## IPv6, extra IPs and OVH migration questions

A Reddit commenter testing Amsterdam reported discovering **after purchase** that IPv6 was not yet available there; it was described as “coming soon.” Because that report is not a current official network statement, it would be wrong to say Amsterdam still lacks IPv6 today—or to assume it has arrived.

The lesson is the useful part: **check IPv6 for the exact region and configuration before paying.** Do not rely on a general company-wide feature list or an old “coming soon” remark. This matters for dual-stack applications, IPv6-only integrations and avoiding later address-migration work.

Extra IPv4 needs also deserve a separate budget. Cherry Servers’ FAQ says larger IP ranges of **128 and 256 addresses** can be leased for dedicated servers by submitting a request. That is a request process, not an automatically included allocation or a self-service checkout price. If you are leaving another host because additional IPs became expensive, compare the requested IP arrangement’s total cost rather than just the base server price.

## Refunds, payment and support: the terms behind the Reddit opinions

The refund rule is unusually relevant to anyone planning a short test. Cherry Servers’ FAQ says that, provided the customer has **not breached the agreement**, they can request a refund for an order within the first **15 days after the order was placed**.

Two details matter:

- The clock runs from the **order date**, not from the day you finally get around to testing.
- “Refund available” is not “every fee is always refundable under every circumstance.” Breach of terms is an explicit condition, and setup charges or specially configured orders deserve specific confirmation before purchase.

Trustpilot includes a complaint titled “Predatory refund policy,” without enough substantive detail in the retrieved material to adjudicate it. The right response is not to dismiss all refund criticism or treat one title as proof. It is to test early, avoid breaching acceptable-use rules while testing, and ask support to confirm in writing how a particular setup fee would be treated if you cancel within the window.

On cryptocurrency payments, old Reddit remarks need updating. A user mentioned Bitcoin among the payment options, while Cherry Servers’ current FAQ says **USDT via CoinGate was discontinued**: purchases, conversions and settlements ended February 26, 2025, and remaining USDT functionality was disabled March 23, 2025, with balances automatically converted to **USDC** at a 1:1 rate. Do not build a payment plan around old USDT instructions. If a specific coin or payment rail matters to you, verify it at checkout rather than relying on a community comment.

## Is Cherry Servers good value compared with OVH or Hetzner?

Reddit naturally brings up OVH, Netcup and Hetzner because that is where these buyers have experience. A fair comparison depends on what you are actually optimizing.

**Cherry Servers looks strongest when** you want a 16-core Ryzen 7950X with 128 GB ECC DDR5 and two NVMe drives for €199/month, or the 8-core 7700X with 64 GB for €159/month, and the included 100 TB traffic fits your workload. The 7950X is particularly straightforward value on paper: for €40 more than the 7700X at monthly pricing, you get twice the cores and threads and twice the memory, while storage and stated NIC/bandwidth specifications remain the same in the official plan data.

**Another provider may suit you better when** its control panel ecosystem is already central to your automation, when its regional IPv6 availability is confirmed and yours is not, or when you need conventional SMTP behavior. The Reddit comparison saying Cherry’s panel may be less feature-complete than Hetzner’s is plausible as a usability trade-off, but panel preference is personal. Likewise, choosing based solely on a reported traffic-overage price is risky when that rate is not confirmed on an official pricing page.

For OVH users specifically, moving solely to escape IP charges only makes sense after pricing the replacement IPs. If you are moving primarily for hardware, bandwidth and support, the case is much clearer. If you are moving for better mail-sending reputation, the port-25 and SMTP evidence says: do that part elsewhere.

## A sensible way to order without surprises

1. **Pick by workload, not by the cheapest badge.** The 7700X is already a substantial 8-core dedicated server. Step up to the 7950X for CPU density and memory; consider EPYC when platform requirements, memory capacity or specific configuration options justify it—not merely because the name sounds higher-end.
2. **Verify region-level details in writing.** Confirm stock, IPv6, the included IP allocation, SMTP behavior and expected network speed for that location. The Ryzen 7900 listing’s 3 Gbps figure and the 10 Gbps figures elsewhere are reminders not to assume every plan has an identical network setup.
3. **Read the final payment screen.** Check tax, billing term, one-time setup charges and renewal amount. A €349 monthly server can legitimately show €448 due initially if a €99 custom setup fee applies.
4. **Choose prepayment last.** Hourly or monthly testing limits how much you lose if IPv6, routing or mail policy fails your requirements. Annual pricing saves money only after the configuration is proven.
5. **Test immediately.** Deploy, check network performance and run your real application while the 15-day refund window is fresh. Do not spend the first week writing deployment scripts and discover a fundamental network limitation on day 14.
6. **Keep mail off the critical path.** If transactional email is essential, connect a relay before launch rather than treating it as an emergency workaround after messages start queueing.

## Bottom line

The Reddit reputation is neither “hidden gem with no downsides” nor “cheap host to avoid.” It points to a competitive bare-metal provider whose clearest strengths are hardware specifications, included bandwidth and frequently praised support. The recurring cautions are equally concrete: verify IPv6 per location, check stock and setup charges, understand that the panel may not match a larger cloud platform feature for feature, and do not assume outbound email will work like an unrestricted SMTP server.

For compute-heavy dedicated workloads, the verified €159 Ryzen 7700X and €199 Ryzen 7950X prices make Cherry Servers worth shortlisting. For self-hosted mail or a region-specific IPv6 requirement you cannot confirm, solve that uncertainty before paying.

👉 [Open Cherry Servers with the live plans and deployment options](https://www.cherryservers.com/?affiliate=0CQVNCGA)
