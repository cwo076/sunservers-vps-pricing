# SunServers pricing: all seven KVM VPS tiers from $2.99 to $49.99, which plan is worth buying, and the 96GB disk catch (Dallas vs Mumbai, billing terms, refunds)

SunServers prices its KVM VPS line at **$2.99 to $49.99 a month** across seven tiers, all on DDR4 memory, NVMe storage and a 1Gbps port, with machines in Dallas and Mumbai. The bottom tier is 2GB of RAM, one core, 50GB of NVMe and 1TB of traffic; the top one is 96GB, 12 cores, 400GB and 30TB. Three dollars separate the first tier from the second, and that $3 triples the RAM, doubles the disk and multiplies traffic by five, which is the clearest signal of what the $2.99 figure is there to do.

If you want the short version: **most buyers should start at the $5.99 6GB tier**, drop to $2.99 only for a sandbox, and look at $14.99 if the box will host several containers. The rest of this page covers the full table, the two points where the lineup stops being linear, the odd disk arrangement on the 96GB plan, and the terms the published prices leave out.

> **Quick picks**
>
> - **Most readers:** 6GB RAM, 2 cores, 100GB NVMe, 5TB traffic at **$5.99/mo**. The cheapest tier that doesn't feel cramped.
> - **Sandbox, DNS node, tunnel endpoint, test box:** 2GB RAM, 1 core, 50GB NVMe, 1TB traffic at **$2.99/mo**.
> - **Several containers or memory-resident services:** 24GB RAM, 6 cores, 300GB NVMe, 15TB traffic at **$14.99/mo**.
>
> 👉 [See the seven VPS tiers and current prices](https://bill.sunservers.net/aff.php?aff=14)

## SunServers VPS plans and prices

| RAM | CPU | NVMe | Traffic / month | Price / month | Order |
| --- | --- | --- | --- | --- | --- |
| 2GB | 1 core | 50GB | 1TB | **$2.99** | [Order the 2GB tier](https://bill.sunservers.net/aff.php?aff=14) |
| 6GB | 2 cores | 100GB | 5TB | **$5.99** | [Order the 6GB tier](https://bill.sunservers.net/aff.php?aff=14) |
| 8GB | 3 cores | 200GB | 10TB | **$10.99** | [Order the 8GB tier](https://bill.sunservers.net/aff.php?aff=14) |
| 24GB | 6 cores | 300GB | 15TB | **$14.99** | [Order the 24GB tier](https://bill.sunservers.net/aff.php?aff=14) |
| 48GB | 8 cores | 400GB | 20TB | **$29.99** | [Order the 48GB tier](https://bill.sunservers.net/aff.php?aff=14) |
| 64GB | 10 cores | 500GB | 25TB | **$34.99** | [Order the 64GB tier](https://bill.sunservers.net/aff.php?aff=14) |
| 96GB | 12 cores | 400GB | 30TB | **$49.99** | [Order the 96GB tier](https://bill.sunservers.net/aff.php?aff=14) |

Every order button in the published offer points at one shared cart group. There is no separate product page per plan, so you land on the VPS list and pick the RAM size inside it. In the cart the lower tiers are labelled VPS Launch (2GB), VPS Startup (6GB) and VPS Growth (8GB).

Each VPS includes one IPv4 address, KVM virtualisation and PayPal or credit card payment. The port is 1Gbps by default; 10Gbps shows up as a separate product line, so treat it as an upgrade to request at order time rather than a spec you tick on the base tier.

The brand also sells shared hosting, WordPress hosting, reseller accounts, dedicated servers, email and IPv4 leasing. Those lines exist, but their current prices aren't published consistently enough to put in a table here, so this page stays on the VPS range where the numbers are clear.

## $3 buys the 6GB tier, and $4 buys the 24GB tier

Line the first four plans up and the pricing stops tracking the specs.

From 2GB to 6GB costs $3 and gets you three times the memory, twice the disk and five times the traffic. Per gigabyte of RAM, the entry tier works out at about $1.50 and the 6GB tier at about $1.00. The 8GB tier at $10.99 is the odd one: it costs roughly $1.37 per gigabyte of RAM, more than the smaller plan below it, so the extra $5 buys one more core, 100GB more disk and 5TB more traffic, but a worse memory-to-price ratio.

Then the 8GB to 24GB step: $4 more, and you get 16GB of extra memory, three more cores, 100GB more disk and 5TB more traffic. The 24GB tier lands at about $0.62 per gigabyte of RAM, less than half the rate of the 8GB plan. If your workload is containers, JVM services, game servers or anything else that just needs a lot of memory, this is where the lineup gets generous. The 48GB tier holds the same $0.62 per gigabyte; above that, the rate improves slowly, to roughly $0.55 at 64GB and $0.52 at 96GB.

The practical rule: if your needs go past 2GB, don't stop at the entry tier. And if you're renting multiple small VPS instances, price out one 24GB box before you check out with four 6GB boxes, because the per-gigabyte gap between them is wide.

## The 96GB plan ships with less disk than the 64GB plan

Every tier in the table steps up in memory, cores and storage until the last row, where the pattern breaks: the 96GB plan has **400GB of NVMe**, a hundred gigabytes less than the 500GB on the 64GB plan, while traffic rises from 25TB to 30TB. Two independent copies of the offer table print the same numbers, so the drop is real rather than a typo in one listing.

The likely reason is hardware: the highest-memory tier is built on a different platform from the 64GB model. Whatever the cause, the consequence for a buyer is simple. If the box needs memory and local disk in similar proportions, the 64GB tier at $34.99 is the more balanced machine and $15 cheaper. If the workload is memory-bound and the disk only holds the OS and a working set, the 96GB plan is the one.

## Dallas or Mumbai, and the route back to China

There are two locations and they are sold separately. Dallas covers the central and eastern United States reasonably well and is a sensible pick for South American audiences. Mumbai is the option for South Asia and the Middle East, and Dallas can't substitute for it. The published offer doesn't state whether all seven tiers are stocked in both cities, so the tier you want may only be available in one of them.

Nothing on the product pages claims mainland China optimisation, and no CN2 or 9929 routing is mentioned. Treat these as ordinary international routes. Dallas sits in the middle of the US, so round-trip latency to China is not competitive with a China-optimised line, and this isn't the machine for China-facing workloads. For visitors in Europe or on the US coasts, geography matters more than the spec sheet: check where your users actually are before comparing cores.

## Five things the price table doesn't tell you

1. **The billing term.** The table prints monthly prices. The offer states no minimum term, so it's worth confirming whether $2.99 or $5.99 is payable month to month or tied to a quarterly or annual commitment before you treat it as a monthly cost.
2. **The renewal price.** The introductory figures are the only ones published consistently. Renewal pricing isn't spelled out alongside the plans, which matters if you plan to keep the box for a year or more.
3. **No coupon code.** The offer lists no code for any of the seven tiers and carries no end date. There's nothing to apply at checkout.
4. **Stock and location.** The offer doesn't map tiers to cities, and availability can differ between Dallas and Mumbai.
5. **The company's age.** The provider says it started in 2019, while the domain was registered in 2024. Established companies do migrate to new domains, but the two dates don't line up, and the track record for this particular product line is short. Paying month to month while you find out how the box behaves is the cheaper way to handle that.

There's one more inconsistency worth knowing about. A third-party price tracker's September snapshot listed the 64GB tier at $35.99 and a 100GB "Conglomerate" plan at $65.99, neither of which appears in the November table above. The $1 difference is trivial; the 100GB plan isn't in the current offer at all. Read the tier name and total on the cart page rather than trusting any table, including this one.

👉 [Open the VPS cart and confirm the billing term and total before you pay](https://bill.sunservers.net/aff.php?aff=14)

## Refunds, uptime and where management stops

The official refund policy asks for at least seven days' notice before the scheduled service date to cancel, and full refunds are granted when that notice is given. Cancellations inside seven days can carry a fee of up to 50% of the service value, refund requests need to be filed within seven days of the service date, and approved refunds are processed within 10 business days. Domain registrations, server provisioning and managed setup fees, third-party add-ons and IPv4 leasing are non-refundable. A separate review of the brand mentions a 30-day money-back guarantee on server management solutions with dedicated servers excluded, which doesn't match the seven-day window on the policy page. Ask billing which one applies to the plan you're buying, and get the answer in writing.

Uptime language varies too. Marketing pages cite 99.99% network uptime for several services, while the terms set a **99.9% target for standard hosting** and exclude scheduled maintenance and events outside the provider's control from downtime calculations, with service credits as the sole remedy. If a contractually fixed number matters to your project, this isn't a provider that hands you one clean figure.

Full root access is included on the VPS line, and that means control, not administration. Patching, hardening, monitoring, application configuration and incident response are yours unless you've bought management explicitly, and the terms put backup responsibility on the customer unless backups are part of the plan. The published operating-system references include Windows Server, Ubuntu, CentOS, Debian, FreeBSD, OpenSUSE, AlmaLinux and Rocky Linux, so check the template exists for the tier and location you pick.

👉 [Pick a tier in the VPS cart and settle the refund window with billing first](https://bill.sunservers.net/aff.php?aff=14)

## FAQ

**Is there a SunServers coupon code?**
No. The published offer lists no code for any of the seven VPS tiers and states no end date.

**Is $2.99 a month actually billed monthly?**
The table prints a monthly price and no minimum term. Confirm the cycle on the cart page before paying.

**Can I get every tier in both Dallas and Mumbai?**
Not stated. The two locations are sold separately, and price and stock can differ between them.

**Can I get a refund?**
Seven days' notice before the service date, a request within seven days of it, and several excluded items. The review and the policy page disagree on the window, so confirm with billing.

**Does it support Windows?**
Windows Server appears among the published OS references alongside the common Linux distributions. Verify the template is offered for your tier.

## Which tier to order

Match the plan to the job and ignore the headline price:

- **A sandbox, a DNS or tunnel endpoint, a throwaway test box:** the 2GB tier at $2.99. Don't expect headroom; 1 core and 1TB of traffic run out quickly.
- **A real workload: a site, an API, a small database:** the 6GB tier at $5.99. It's the first plan where the specs stop looking like a teaser.
- **Containers, memory-resident services, multiple JVMs:** the 24GB tier at $14.99, which is the best memory-per-dollar point in the range.
- **Memory plus a lot of local disk:** the 64GB tier at $34.99, not the 96GB one.
- **Users in mainland China:** none of the above. There's no China-optimised routing here.

Before you pay, check two things on the order page: whether the price is month-to-month or tied to a longer term, and whether the tier you want is in stock in Dallas or Mumbai. Those two answers change the real cost more than any spec in the table.

👉 [Compare the seven tiers in the SunServers cart](https://bill.sunservers.net/aff.php?aff=14)
