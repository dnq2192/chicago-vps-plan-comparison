# ChicagoVPS cheap VPS: what $3.95/mo buys, where the $1.50 plan fits, and how far code CNY5824 cuts the price (all 7 plans compared)

ChicagoVPS lists its cheapest Cloud VPS at $3.95/mo: 1 vCPU, 1GB RAM, 25GB SSD, one IPv4. Two lower numbers exist on the same site. A configuration called "2GB RAM Summer Special" sits in the same cart group at $1.50/mo, and the brand's offers page advertises code **CNY5824** for 58% off, which prices the $3.95 plan at **$1.66/mo**.

Which of those three you should buy depends on cores and disk, not on the headline number. Below are all seven Cloud VPS plans as currently listed, the discounted math, the bandwidth wording that two official pages disagree on, and the memory level where this stops being the value buy.

> **Quick picks, before the detail**
> - Cheapest thing on the page: the 2GB Summer Special at **$1.50/mo**. You get 2GB RAM but only 1 core and 20GB SSD, and the seasonal name makes stock a question mark.
> - Default for a proxy, bot or small site: the 1GB plan at **$3.95/mo**, or $1.66/mo if CNY5824 applies at checkout.
> - Need two cores: the regular 2GB plan at **$6.95/mo** ($2.92 with the code). The Summer Special has one core, so it doesn't cover this.
> - 8GB and up: **$24.95/mo** is where the per-core price climbs, so only go there when RAM is the actual constraint.
>
> 👉 [Check the current Cloud VPS list and prices](https://billing.chicagovps.net/aff.php?aff=2638)

## All seven Cloud VPS plans, as listed

The Cloud VPS cart group shows seven configurations between $1.50 and $45/mo. Every one includes a single IPv4 and a 1Gbps port. Prices appear with a dollar sign and a "From" prefix, so treat them as monthly starting prices; the plan pages don't spell out the currency or show a longer billing cycle.

| Plan | vCPU / RAM | SSD | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- |
| 1GB RAM | 1 / 1GB | 25GB | 1Gbps unmetered (offers page says 20TB) | $3.95/mo | [ Order 1GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 2GB RAM | 2 / 2GB | 50GB | 1Gbps unmetered (offers page says 20TB) | $6.95/mo | [ Order 2GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 2GB Summer Special | 1 / 2GB | 20GB | 20TB on 1Gbps | $1.50/mo | [ Order Summer Special](https://billing.chicagovps.net/aff.php?aff=2638) |
| 4GB RAM | 3 / 4GB | 100GB | 1Gbps unmetered (offers page says 20TB) | $13.95/mo | [ Order 4GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 8GB RAM | 4 / 8GB | 165GB | 1Gbps unmetered (offers page says 20TB) | $24.95/mo | [ Order 8GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 12GB RAM | 6 / 12GB | 200GB | 20TB on 1Gbps | $39.00/mo | [ Order 12GB](https://billing.chicagovps.net/aff.php?aff=2638) |
| 16GB RAM | 8 / 16GB | 330GB | 20TB on 1Gbps | $45.00/mo | [ Order 16GB](https://billing.chicagovps.net/aff.php?aff=2638) |

The bandwidth column is where the two official pages part ways. The cart page marks the 1GB, 2GB, 4GB and 8GB plans "1Gbps Unmetered Bandwidth" and the 12GB and 16GB plans "20TB Bandwidth". The offers page puts 20TB on all six plans it prices. Both pages belong to ChicagoVPS, and neither explains the difference. Read the line item in the cart during checkout and keep a copy of it.

The storage figures are also uneven in a way that matters for planning: 25GB, 50GB, 20GB, 100GB, 165GB, 200GB, 330GB. Nothing scales smoothly except RAM.

## What code CNY5824 takes off

The offers page advertises 58% off Cloud VPS with code CNY5824 and lists six plans with the list price struck through:

| Plan | List price | With CNY5824 |
| --- | --- | --- |
| 1GB RAM | $3.95/mo | $1.66/mo |
| 2GB RAM | $6.95/mo | $2.92/mo |
| 4GB RAM | $13.95/mo | $5.86/mo |
| 8GB RAM | $24.95/mo | $10.48/mo |
| 12GB RAM | $39.00/mo | $16.48/mo |
| 16GB RAM | $45.00/mo | $18.90/mo |

The Summer Special is not in the discounted list. Neither is it mentioned anywhere on the offers page, which is one more reason to treat its $1.50 price as a separate, less certain deal.

The same code is advertised against three "Cloud Metal" sizes: 8GB at $8.40/mo (from $20.00), 16GB at $15.96/mo (from $38.00) and 32GB at $32.76/mo (from $78.00). Those three aren't part of the Cloud VPS cart group, so compare them as their own product line rather than as bigger versions of the plans above. The same offers page also sells ColoCrossing dedicated servers in Buffalo, NY, described as coming from ChicagoVPS's parent company, starting at $65/mo.

Nothing on the offers page gives an expiry date, a minimum term, or says whether the discounted rate survives renewal. The code name points at a Lunar New Year campaign, which suggests it was written for a fixed window. Budget for $1.66/mo as a first-term price and check the renewal invoice when it arrives.

👉 [Open the Cloud VPS plans and test CNY5824 in the cart](https://billing.chicagovps.net/aff.php?aff=2638)

## Which of the seven is actually cheap?

Divide list price by RAM and the lineup stops looking like a volume discount: **$3.95 per GB** on the 1GB plan, $3.48 on the 2GB, $3.49 on the 4GB, $3.12 on the 8GB and $2.81 on the 16GB, which is the cheapest memory in the range.

Cores run the other way. $3.95 per vCPU on the 1GB plan, $3.48 on the 2GB, then $4.65, $6.24, $6.50 and $5.63 as you climb toward 16GB. Above 2GB you pay **34% to 87% more per core** than the small plans charge, while the RAM gets cheaper by the gigabyte.

That single pattern answers most of the "which plan" question:

- **A proxy, IRC bot, uptime checker or a static site** needs one core and under a gigabyte. That's the $3.95 plan, or $1.66 with the code. Anything larger buys RAM you won't fill.
- **A small WordPress install or two or three Docker containers** is where one core starts to hurt. The 2GB plan at $6.95 is the first configuration with two cores, and it doubles the disk to 50GB.
- **4GB and above** is memory buying, not compute buying. If your workload is CPU-bound (a game server, a CI runner, anything doing real compilation), the per-core price is exactly where ChicagoVPS loses its advantage.
- **8GB** is the sweet spot for RAM per dollar in the mid-range at $3.12/GB, and the awkward spot for cores at $6.24 each.

### Summer Special vs the 1GB plan

The $1.50 configuration gives you twice the RAM of the $3.95 plan for 38% of the price. It also gives you 5GB less disk (20GB against 25GB), the same single core, and an explicit 20TB bandwidth cap rather than the "unmetered" wording.

If it's in stock and 20GB of disk is enough, it beats the 1GB plan on every line. If it isn't, the floor returns to $3.95, or $1.66 with the code. Check that the Summer Special is actually orderable, not just displayed in the cart group.

## What the low price leaves out

**SSD, not NVMe.** No read/write figures are published on either page. At this price point that's normal, and it also means you shouldn't expect NVMe throughput.

**One IPv4 per plan.** No additional-IP option appears on the plan pages. If you run several isolated services or need separate addresses for mail, that's a constraint you'll hit early.

**No published renewal price.** Both pages quote current pricing only. ChicagoVPS doesn't state whether the list price, the coded price, or something else applies after the first term. That's the biggest unknown in the whole offer, and it's worth a support ticket before you commit to anything annual.

**Nothing about DDoS filtering, uptime guarantee, control panel or setup time** on the Cloud VPS group or the offers page. Treat all four as unknown rather than included.

**The bandwidth wording.** Repeating this because it's the most likely source of a surprise: 1Gbps unmetered on the cart page for 1GB through 8GB, 20TB everywhere on the offers page. If you plan to push multiple terabytes a month, get the answer in writing before paying.

👉 [See the plan list and confirm terms in the cart](https://billing.chicagovps.net/aff.php?aff=2638)

## When a ChicagoVPS plan stops being the cheap option

The obvious counterweight is a Chicago host on newer hardware. WinterNode runs AMD Ryzen with NVMe storage in the same city, publishes a 99.9% SLA, includes DDoS mitigation, and prices custom builds at $4 per vCPU + $1.25 per GB of RAM + $0.05 per GB of NVMe.

| WinterNode plan | vCPU / RAM | Storage | Bandwidth | Price |
| --- | --- | --- | --- | --- |
| Starter | 1 / 2GB | 30GB NVMe | 10TB | $8.00/mo |
| Small | 2 / 4GB | 50GB NVMe | 10TB | $15.50/mo |
| Medium | 2 / 8GB | 100GB NVMe | 10TB | $23.00/mo |
| Large | 4 / 16GB | 200GB NVMe | 10TB | $46.00/mo |

Set against ChicagoVPS list prices, the picture splits cleanly:

- **2GB:** $6.95 vs $8.00. ChicagoVPS is cheaper by $1.05, with 20GB more disk (50GB SSD vs 30GB NVMe) and a looser bandwidth line.
- **4GB:** $13.95 vs $15.50. Still cheaper, and $5.86 with the code.
- **8GB:** $24.95 vs $23.00. WinterNode is now the cheaper box, with NVMe, Ryzen cores, DDoS protection and a published SLA attached. Unless CNY5824 applies to your order and drops it to $10.48, there's no reason to pay more for SSD here.
- **16GB:** $45.00 vs $46.00. A dollar apart at list price, so the hardware spec decides it, and NVMe plus Ryzen wins that argument.

The rule that falls out: ChicagoVPS holds the price advantage from 1GB to 4GB, and loses it at 8GB and above unless the discount code sticks. Buy small here, buy elsewhere when RAM stops being the bottleneck.

## The $0.75/mo and $2.17/mo listings you may have seen

Third-party deal trackers list two ChicagoVPS offers labelled KVM that don't appear in the Cloud VPS cart group: a **768MB plan at $0.75/mo** (1 vCPU, 15GB storage, 20TB bandwidth, PayPal accepted) and a **4GB plan at $2.17/mo** (3 vCPU, 80GB SSD, 20TB, listed as in stock). Both are tagged as Black Friday stock.

Treat them as leads, not prices. Neither configuration shows up on the official cart page, so the specs and the price can't be verified from the source, and limited-quantity promo stock sells out or expires without notice. If a $0.75 box is the whole reason you're reading this, look for the offer inside the client area before assuming $3.95 is the floor. Don't fold those numbers into a comparison with the seven plans above; they belong to a different product line or a different campaign.

## FAQ

**Is $3.95/mo a monthly price, or an annual plan divided by twelve?**
Monthly. The plan is quoted as "From $3.95/mo" with no annual option or prepaid discount shown on the Cloud VPS page. If a longer cycle exists, it appears at checkout rather than in the listing.

**Is there anything cheaper than $3.95?**
Yes, two things. The 2GB Summer Special at $1.50/mo if it's in stock, and the 1GB plan at $1.66/mo with CNY5824. Below those, only the third-party Black Friday listings go lower.

**Is the bandwidth unmetered or 20TB?**
The cart page says unmetered for the 1GB, 2GB, 4GB and 8GB plans and 20TB for the 12GB and 16GB plans. The offers page says 20TB for all six plans it discounts. Confirm the figure in the cart before you pay, especially if you expect to move several terabytes.

**Can I get a refund or a trial?**
Neither page states a refund policy or a trial. The client area links a terms document and a contact form, so ask before paying if a refund window decides the purchase for you.

**Which payment methods are accepted?**
Not listed on the Cloud VPS group or the offers page reviewed here. Checkout shows what's available.

**Can I get more than one IPv4?**
Each plan is configured with one IPv4, and no add-on address appears on the plan pages.

## Picking one without overthinking it

- **One core, one gigabyte, a proxy or a bot:** the 1GB plan at $3.95, or the Summer Special at $1.50 when it's orderable and 20GB of disk is enough.
- **Two cores and 2GB:** the $6.95 plan. The $1.50 special saves $5.45 a month and takes a core away.
- **4GB:** $13.95, or $5.86 with the code. Still the cheapest of the four sizes against NVMe competition.
- **8GB or 16GB:** test the code first. At list price you're paying $24.95 or $45 for SSD and a single IPv4 while a Ryzen/NVMe host in the same city charges $23 or $46.

Four things to confirm before the card comes out: type CNY5824 into the cart and read the total, read the bandwidth line in the cart rather than on the marketing page, check that the Summer Special is genuinely orderable, and note what the invoice says about renewal since the plan page doesn't.

👉 [Start with the current ChicagoVPS Cloud VPS pricing](https://billing.chicagovps.net/aff.php?aff=2638)
