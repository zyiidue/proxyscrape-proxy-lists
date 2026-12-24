# proxyscrape free proxy list — how to get the freshest proxies, use the API correctly, and know when paying makes more sense

If you only need a free proxy list, you can get one from ProxyScrape without creating an account. The simplest options are the [official free proxy list page](https://proxyscrape.com/?ref=mtjmztk) for filtered exports, the v4 API for automation, and ProxyScrape’s GitHub mirror for ready-made files by protocol and country.

If you came here to buy proxies instead, start with the plan that matches your workload. Residential proxies are the usual choice for targets that block datacenter addresses; Premium Datacenter is better for inexpensive, high-speed jobs on targets that tolerate datacenter IPs. These are paid services, separate from the free public list.

**Disclosure:** I earn a commission if you buy ProxyScrape through links in this article. I’ve included the free-list instructions in full, and I only recommend a paid plan where it solves a problem the free list generally cannot.

| Paid plan | Current official prices and billing periods | Main differences | Purchase |
| --- | --- | --- | --- |
| **Premium Datacenter** | Smallest documented package: **1,000 mixed proxies with 250 GB bandwidth** for **$25 / 1 month**, **$15.75 / 2 weeks**, **$10.03 / 1 week**, or **$4.16 / 1 day**. ProxyScrape’s homepage also advertises **from $0.02/proxy**, which is a starting rate rather than the entry package total. | HTTP and SOCKS5; unlimited bandwidth on the standard product comparison; non-rotating; sessions have no stated time limit; 1,000 proxies is the minimum package. | [ Check Premium Datacenter on ProxyScrape](https://proxyscrape.com/?ref=mtjmztk) |
| **Residential** | Smallest documented package is **5 GB** for **$18.25 / 30 days**, **$19.50 / 60 days**, **$20.50 / 90 days**, or **$24.25 / non-expiry**. The popular listed option is **10 GB for $35.50 per month**. Homepage pricing starts **from $1.15/GB**, a volume-dependent starting rate. | Rotating residential IPs, rotating and sticky sessions, country/state/city targeting, HTTP and SOCKS5, sticky sessions up to 120 minutes. The comparison table lists a **55M+** IP pool. | [ Compare Residential bandwidth packages](https://proxyscrape.com/?ref=mtjmztk) |
| **Unlimited Residential** | Homepage starting point: **from $87.60/day**. A currently displayed example is **200 MBps for 7 days at $933**. Price varies with server location, bandwidth speed, and duration, so it does not behave like a fixed per-GB package. | Unlimited connections and sessions rather than a small GB allowance; HTTP and SOCKS5 with UDP; country/state/city targeting; sticky sessions up to 120 minutes. The table lists a **4M+** pool. | [ Check Unlimited Residential configurations](https://proxyscrape.com/?ref=mtjmztk) |
| **Dedicated** | Minimum documented package: **5 dedicated proxies for $9.50/month**. The popular listed example is **10 proxies for $19/month**. Homepage pricing starts **from $1.40/proxy**. | Private static datacenter IPs reserved for you, unlimited bandwidth, HTTP and SOCKS5, no rotation, no stated session-length limit. The comparison table lists **US availability**. | [ Check Dedicated proxy packages](https://proxyscrape.com/?ref=mtjmztk) |

Prices shown on the pricing table exclude VAT, which is added at checkout. Short terms can cost less in total than a monthly plan even though their daily cost is higher; for example, one day of the smallest Premium package is $4.16, while a full month is $25.

## Get the free list without paying

You have three sensible ways to pull the list. Choose based on whether a person or a program is doing the filtering.

### 1. Use the website when you want a quick TXT, JSON, or CSV export

The official list covers HTTP, HTTPS, SOCKS4, and SOCKS5. You can filter by protocol, anonymity, country, and latency, then export the result. ProxyScrape says its public dataset typically contains **20,000+ live proxies across 180+ countries**, with checks every minute and non-responding proxies removed after the timeout.

“Typically” matters. A free public list is assembled from open sources, so its size and country distribution change constantly. An empty table can also mean your filter combination has no matches, not that ProxyScrape has stopped working. Clear the country or anonymity filter before concluding that the list itself is broken.

For a manual download, the [ProxyScrape free proxy list page](https://proxyscrape.com/?ref=mtjmztk) is the straightforward starting point.

### 2. Use the v4 API for scripts and applications

ProxyScrape’s current site supplies this endpoint for a plain-text list in `protocol://ip:port` form:

text
https://api.proxyscrape.com/v4/free-proxy-list/get?request=display_proxies&proxy_format=protocolipport&format=text


A `curl` request is enough:

bash
curl "https://api.proxyscrape.com/v4/free-proxy-list/get?request=display_proxies&proxy_format=protocolipport&format=text"


For example, to request US elite proxies in text form:

bash
curl "https://api.proxyscrape.com/v4/free-proxy-list/get?request=display_proxies&proxy_format=protocolipport&format=text&country=us&anonymity=elite"


The documented v4 query parameters are useful to know before you write filters into your code:

| Parameter | What it does | Important detail |
| --- | --- | --- |
| `request` | Selects the response type | `displayproxies` displays the list, `getproxies` downloads it, and `proxyinfo` returns metadata such as count, countries, and last-update information. The plain-text URL supplied on the current list page uses `display_proxies`; use the complete working URL above rather than rewriting it blindly. |
| `protocol` | Filters by protocol | `http`, `socks4`, `socks5`, or `all`. Multiple values can be comma-separated, such as `socks4,socks5`. |
| `timeout` | Maximum proxy timeout in milliseconds | Default is `10000`. A smaller value produces a more selective candidate list, but does not guarantee success against your target. |
| `country` | Country filter | Use an Alpha-2 ISO code such as `us` or `de`, or `all`. Multiple countries can be comma-separated. |
| `ssl` | HTTPS-support filter | `yes`, `no`, or `all`. It applies to HTTP proxies. |
| `anonymity` | Anonymity filter | `elite`, `anonymous`, or `transparent`, also combinable. It applies to HTTP proxies. |
| `limit` | Maximum records returned | Default `2000`, maximum `2000`. |
| `skip` | Pagination offset | Default `0`; combine it with `limit` when retrieving more than one page. |
| `simplified` | Reduces `proxyinfo` output | Set `simplified=true` with `request=proxyinfo` to receive only the available-proxy count. |

The default `limit` is easy to overlook. If you expect 20,000 records and only receive 2,000, that is pagination behavior, not proof that the rest disappeared.

To retrieve a single-protocol text list, you can make the filter explicit:

bash
curl "https://api.proxyscrape.com/v4/free-proxy-list/get?request=display_proxies&proxy_format=protocolipport&format=text&protocol=http&timeout=5000"


Older tutorials often show `https://proxyscrape.com/api/` and `proxytype=...`. That is the legacy API format. For new code, use the v4 endpoint and parameters documented here instead of copying an old snippet and then debugging inconsistent parameter names.

### 3. Use the GitHub mirror when you want protocol or country files

ProxyScrape maintains a public mirror containing TXT, JSON, and CSV files, served through jsDelivr. Its main advantage is pre-split shards. You can download US SOCKS5 proxies or German proxies directly instead of downloading everything and filtering it yourself.

Pull all proxies as plain text:

bash
curl "https://cdn.jsdelivr.net/gh/proxyscrape/free-proxy-list@main/proxies/all/data.txt"


Pull HTTP only:

bash
curl "https://cdn.jsdelivr.net/gh/proxyscrape/free-proxy-list@main/proxies/protocols/http/data.txt"


Pull US SOCKS5 only:

bash
curl "https://cdn.jsdelivr.net/gh/proxyscrape/free-proxy-list@main/proxies/countries/us/socks5/data.txt"


The file layout follows predictable paths:

text
proxies/all/data.{txt,json,csv}
proxies/protocols/<protocol>/data.{txt,json,csv}
proxies/countries/<iso-alpha-2>/data.{txt,json,csv}
proxies/countries/<iso-alpha-2>/<protocol>/data.{txt,json,csv}
proxies/stats.json


Replace `<protocol>` with `http`, `https`, `socks4`, or `socks5`, and `<iso-alpha-2>` with a lowercase country code such as `us` or `de`.

The JSON files include much more than an address. Fields documented for each proxy include `protocol`, `ip`, `port`, `country`, `country_code`, `city`, `anonymity`, `ssl`, `uptime_percent`, `asn`, `isp`, `latency_ms`, and `last_checked`. That makes the JSON preferable when you want to reject transparent proxies, cap latency, or avoid reusing a proxy with poor recent uptime.

For example, this JavaScript keeps proxies reporting latency below 500 ms:

javascript
const res = await fetch(
  "https://cdn.jsdelivr.net/gh/proxyscrape/free-proxy-list@main/proxies/all/data.json"
);
const proxies = await res.json();

const candidates = proxies.filter(
  p => p.latency_ms && p.latency_ms < 500
);


You can also pin a GitHub commit SHA in place of `@main` when reproducibility matters. Using `@main` gives you moving content; pinning a commit gives you the same file again, which is useful for debugging but bad for a long-lived proxy pool.

## Why the numbers you see online do not agree

ProxyScrape’s pages currently contain several different figures, and they are not all measuring the same thing.

The main website describes a dataset that **typically holds 20,000+ live proxies** and says it is rechecked every minute. The GitHub repository is a mirror that its documentation says refreshes **every five minutes**. Its repository description mentions approximately 22,000 proxies across 90+ countries, while the automatically displayed tables in different snapshots have shown totals such as **1,471 proxies across 83 countries** and **1,215 across 84 countries**.

Those smaller figures are snapshots of the mirror’s published shards, not evidence that the main dataset only contains 1,200 proxies. The repository itself also distinguishes between its refresh process and the website’s checking process: its updates are driven by a dedicated server cron rather than a scheduled GitHub Actions job. Empty shards return 404 rather than serving old data, and entries are deduplicated on `(protocol, ip, port)`.

The practical conclusion is simple: **do not hard-code an expected count into your monitoring.** Check the response, count the records you actually received, and alert on unexpected depletion or repeated fetch failures. For the freshest filterable result, use the v4 API. Use the GitHub mirror when its convenient country/protocol shards matter more than getting the largest possible raw pool.

You may also encounter an older API page claiming “30,000+” free proxies updated every 15 minutes. That page describes an older setup. The current list page and v4 documentation are the better references for a new integration.

## What “checked every minute” does not guarantee

A free proxy can pass ProxyScrape’s checker and still fail on your request. Those are two different tests.

The checker’s result tells you about a recent connection under its conditions. It does not tell you whether the proxy will work from your location, reach your particular domain, preserve a session, or still be online five minutes later. A low timeout filter can reduce slow candidates, but setting `timeout=5000` is not a promise of sub-five-second end-to-end requests.

The anonymity labels need the same caution:

- **Elite** generally means the proxy does not reveal that it is a proxy or expose your original IP in the way the checker tests. It does **not** mean the operator is trustworthy.
- **Anonymous** can conceal the client IP while still identifying proxy use.
- **Transparent** is a poor default for privacy-sensitive work because it does not provide the anonymity its name might suggest.

Treat every public proxy as operated by an unknown party. Do not send passwords, session cookies, payment details, private documents, or other sensitive information through one. HTTPS protects content from a proxy that merely forwards an encrypted connection, but it does not make an unknown operator safe in every scenario, and you should never accept unexpected certificate warnings.

For scraping or automation, build your own small validation layer. Fetch a fresh batch, test each candidate against the actual target and an endpoint you are authorized to use, apply your own timeout, and retire failures quickly. Keep a candidate pool larger than the number of workers you intend to run. A static file pasted into a script once and reused all day will decay.

## Free proxies versus paid ProxyScrape plans

Free proxies are a good fit for disposable experiments, learning how proxy rotation works, or low-value requests where failure costs you nothing. They are a weak foundation for a deadline, customer-facing workload, paid ad verification, or anything that needs stable identity and predictable sessions.

The main costs are engineering time and failure. You may spend more time downloading, testing, rotating, and replacing public addresses than the paid bandwidth would cost. The right paid plan depends on what is failing.

### Choose Premium Datacenter for speed and low per-IP cost

Premium Datacenter makes sense when the destination allows datacenter IPs and you need many addresses with unlimited bandwidth. It supports HTTP and SOCKS5, has a short-day purchase option, and lets you test a 1,000-proxy package without committing to a month.

The smallest package is still 1,000 proxies, so it is not a tiny personal proxy pack. If you only need five private addresses for a stable workflow, Dedicated is the closer match. If your target blocks datacenter IP ranges, buying more of them will not solve the underlying problem.

You can [👉 review Premium Datacenter through ProxyScrape](https://proxyscrape.com/?ref=mtjmztk) after deciding whether 1,000 mixed proxies and the 250 GB allowance fit your job.

### Choose Residential when IP type is the blocker

Residential proxies use rotating residential addresses and support country, state, and city targeting. They are the more sensible option when a target treats datacenter traffic differently, or when a job needs different geographic locations.

Bandwidth billing deserves attention. Five GB is enough for many lightweight tests, but image-heavy pages, large media downloads, or repeated full-page loads can consume it quickly. Sticky sessions are available for up to 120 minutes, which helps when a login or multi-step flow must keep the same address. A sticky session is not the same as a permanently dedicated IP.

There is also independent evidence against assuming that paid automatically means effortless. ProxyPerf’s December 2026 benchmark reported ProxyScrape residential reliability of **52.0%**, download speed of **11.2 Mb/s**, and latency of **1,893 ms** in that test period. The same benchmark reported **99.6% datacenter reliability**, **50.2 Mb/s** download speed, and **475 ms** latency for datacenter proxies. These results concern the paid products, not the free list, and one monthly benchmark cannot predict every target or package. They do support a cautious buying approach: test your own URLs before scaling.

Start with the smallest residential package through [👉 ProxyScrape’s Residential options](https://proxyscrape.com/?ref=mtjmztk), measure success rate and data consumption on your real workload, and only then consider a larger plan.

### Consider Unlimited Residential only when bandwidth uncertainty is expensive

Per-GB pricing becomes difficult to forecast when you run large, continuous jobs. Unlimited Residential trades that metering model for package-based pricing determined by speed, location, and duration.

Do not choose it just because “unlimited” sounds safer. The displayed 200 MBps seven-day example costs $933, and the homepage’s $87.60/day figure is a starting point. It only makes financial sense when your measured bandwidth use, required speed, and session needs justify that configuration.

### Choose Dedicated for identity consistency, not geo flexibility

Dedicated proxies give you reserved static datacenter addresses. They suit automation, QA, and monitoring where keeping the same IP matters and datacenter IPs are accepted. They are less suitable when you need residential trust signals, frequent rotation, or broad country choice; the official comparison lists Dedicated availability in the US.

The smallest documented package is five proxies for $9.50 per month, making it a cheaper commitment than the 1,000-proxy Premium minimum, but you receive far fewer addresses.

## A sensible way to spend money without regretting it

Start with the free list only if you can tolerate manual cleanup and failed requests. Use the API rather than scraping an HTML table, paginate when necessary, and validate against your own destination.

If you move to paid service, buy for the constraint you have measured. Buy datacenter capacity for throughput, residential bandwidth for IP type or location, unlimited residential for genuinely heavy metered traffic, and dedicated addresses for persistence. Short billing periods exist for a reason: use one day or one week to test a datacenter workload when that option is available, rather than treating a monthly package as the only way in.

Whatever route you choose, keep your proxy checker results separate from your target-specific results. That single distinction prevents most bad purchases and most broken free-proxy scripts.

[👉 Open ProxyScrape to use the free list or choose a plan](https://proxyscrape.com/?ref=mtjmztk)
