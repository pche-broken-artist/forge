---
date: 2026-12-30
project: forge
topic: prices of subscriptions, tokens, hosted agent services and own hardware
status: immutable
engine: claude
model: claude-fable-5-2
usage: —
run: tmp/research/2026-12-30-agentic-run-and-control-centre/card-12
derived_from: the plan: research/2026-12-30-agentic-run-and-control-centre/00-plan.md, card 12; web sources below
---

# What the subscriptions, the tokens, the hosted agent services and the hardware for a run on one's own machines cost on 2026-12-30

<!-- Shape: templates/research.md -->

## In short

The price list is complete for the model providers and partial for
the rest. Read from the vendors' own pages on 2026-12-30: the Claude
plans (Pro $17/$20, Max $100, Ultra $200, Team $20-$125 per seat,
Enterprise US$20 per seat plus usage at API rates), the Claude API
token table and the Claude Managed Agents rates ($0.08 per
session-hour on top of tokens), the Gemini API token table, the
Google AI consumer plans (read in CZK only), Google Workspace (read
in EUR only), one hosted agent service (Devin), one small tower
server (Dell, $3,499) and one cloud server range (Hetzner, from
EUR 5.49 a month). Not obtained from a primary page: the price of
Google's hosted agent runtime, the price of a NAS, and the live
store price of the desktop GPU machine (only a dated vendor forum
announcement of its MSRP, $4,699, February 2026).

How sure: only the Claude API page [2] was read as full text. Every
other figure rests on a summarising fetch of the vendor's page, which
is a tertiary reading of a primary source, and should be checked by
eye before a comparison is computed from it.

One thing the reader must decide: none of the vendors' price pages
carries a page date. The card says an undated price is not taken. I
have dated each price by the day it was read live (2026-12-30) and
said so per source; if that does not count as dated, only F8 (the
forum announcement) and the dated footnotes inside F2, F4 and F6
survive.

The disconfirming query found real hidden costs, listed in F10:
runtime per session-hour, per-search fees, a US-inference multiplier,
a tokenizer that produces about 30% more tokens, cache storage per
hour on Gemini, a scheduled doubling of two Gemini Flash prices from
2027, seat minimums, usage billed on top of the Enterprise seat, and
taxes excluded everywhere.

The unexpected thing: the plan names on the Claude page differ from
the card's. The $200 tier is labelled Ultra, with "10x Pro usage"
weekly; there is no "Max 20x" label on the page.

## Question

#### Card 12: the prices
- **Question:** what do the subscriptions, the tokens, the hosted agent services and the hardware for a run on one's own machines cost today?
- **Why it matters:** it is the price list the comparison of cost per solution is computed from.
- **What would answer it:** the vendors' own price pages, dated.
- **Where to look:** the price pages of the model providers' plans and APIs (Anthropic: the Claude plans Pro, Max, Team, Enterprise and the API; Google: the Gemini personal plans, the Workspace plans and the API); the price pages of hosted agent services, the model providers' own cloud or managed agents among them; the list prices of a NAS that runs containers, of a desktop GPU machine sold for local AI work and of a small server.
- **Disconfirming query:** expected is the list prices; the query looks for hidden costs: charges for runtime, storage and seats.
- **Stop rule:** nothing new from a differently worded query, a primary source for every perspective of the card, about fifteen pages opened; an undated price is not taken.

The baseline the note must beat is a price list assembled from
memory or from aggregator pages: plan names and token prices in this
field changed several times in 2026, so every figure below is taken
from the vendor's own page as read on 2026-12-30, with its unit, its
currency and what it includes, and with gaps named and not filled.

## Key findings

**F1. The Claude subscription plans, per the vendor's price page.**
[vendor claim; vendor price page, read through a summarising fetch,
page undated, read live 2026-12-30] [1]

| Plan | Price | Unit | Includes, as the page words it |
|---|---|---|---|
| Free | $0 | - | limited usage per 5 hours and per week; no Claude Code |
| Pro | $17 a month billed annually ("$200 billed up front"); $20 billed monthly | one person | Claude Code; "More usage than Free"; "Fable, paid with usage credits" |
| Max | $100 a month | one person | "5x Pro usage" per 5 hours and per week; "$100 a month in API credits"; "Fable included, up to half your weekly limit"; Claude Code |
| Ultra | $200 a month | one person | "No 5-hour limit" (footnote: for verified accounts); "10x Pro usage" every week; "$200 a month in API credits" |
| Team, standard seat | $20 per seat a month billed annually; $25 billed monthly | per seat, "For teams of 2 to 150" | Claude Code; "more usage than Pro" |
| Team, premium seat | $100 per seat a month billed annually; $125 billed monthly | per seat | "5x more usage than standard seats"; Team includes "Up to $500 per month in pooled API credits" |
| Enterprise | "US$20/seat/month + tax, billed annually, 20 seat minimum" | per seat | usage billed on top at API rates; SSO, SCIM, audit logs |

Currency: the page shows "$" without a code except for Enterprise
("US$"). Footnotes on the page: "Prices shown don't include
applicable tax." and "Price and plans are subject to change at
Anthropic's discretion." Usage limits are not given in numbers.
The API page [2], read in full, independently confirms that "Claude
Max, Ultra, or Team" plans include monthly API credits.

**F2. The Claude API token prices, USD per million tokens.** [vendor
claim; vendor documentation, read in full, page undated, read live
2026-12-30] [2]

| Model | Input | 5m cache write | 1h cache write | Cache hit | Output | Batch in / out |
|---|---|---|---|---|---|---|
| Claude Fable 5.2 | $8 | $10 | $16 | $0.20 | $40 | $4 / $20 |
| Claude Fable 5.1 | $10 | $12.50 | $20 | $0.25 | $50 | $5 / $25 |
| Claude Opus 5.6, 5.5 | $4 | $5 | $8 | $0.20 | $20 | $2 / $10 |
| Claude Opus 5, 4.8-4.5 | $5 | $6.25 | $10 | $0.50 | $25 | $2.50 / $12.50 |
| Claude Sonnet 5.6, 5.5 | $2 | $2.50 | $4 | $0.10 | $10 | $1 / $5 |
| Claude Sonnet 5 | $2 | $2.50 | $4 | $0.20 | $10 | $1 / $5 |
| Claude Sonnet 4.6 | $3 | $3.75 | $6 | $0.30 | $15 | $1.50 / $7.50 |
| Claude Haiku 5.5, prompt up to 100,000 tokens | $0.10 | $0.125 | $0.20 | $0.01 | $0.50 | $0.05 / $0.25 |
| Claude Haiku 5.5, prompt over 100,000 tokens | $0.50 | $0.625 | $1 | $0.05 | $2.50 | $0.25 / $1.25 |
| Claude Haiku 4.5 | $1 | $1.25 | $2 | $0.10 | $5 | $0.50 / $2.50 |

The page states "All prices are in USD." Further rates on the same
page: fast mode, input / output per million tokens, Fable 5.2
$16 / $80, Opus 5.6 and 5.5 $8 / $40, Opus 5 $10 / $50; the 1M
context window at standard price for Claude 4.6 and later except
Haiku 5.5; web search "$10 USD per 1,000 searches" plus tokens; web
fetch no extra charge; code execution free with web search or web
fetch, otherwise 1,550 free hours a month per organisation, then
"$0.05 USD per hour, per container", minimum 5 minutes; US-only
inference 1.1x on all token categories; "The Claude API has no free
tier"; minimum credit purchase $5. The one dated statement: the
Sonnet 5 introductory price "is now the standard price" and the
increase scheduled for September 1, 2026 "will not occur".

**F3. Claude Managed Agents, the provider's own hosted agent
service, is billed on tokens plus runtime.** [vendor claim; vendor
documentation, read in full, read live 2026-12-30] [2] Tokens at the
model rates of F2; "Session runtime | $0.08 USD per session-hour",
metered to the millisecond and only while the session's status is
`running`; idle time waiting for a message or a tool confirmation is
not counted, but a session with async tools stays `running`. Session
runtime replaces the container-hour charge of code execution. The
batch discount does not apply. Web search inside a session costs the
standard $10 per 1,000. The page's worked example: one hour on Opus
5.6 with 50,000 input and 15,000 output tokens costs $0.58, or
$0.428 with 40,000 of the input read from cache. Self-hosted Managed
Agents: no list price, "contact your Anthropic account team".

**F4. The Gemini API token prices, USD per million tokens, paid
standard tier.** [vendor claim; vendor documentation, summarising
fetch of the first 100,000 of 128,392 characters, so the list may be
incomplete; page showed no last-updated date; read live 2026-12-30]
[3]

| Model as named on the page | Input | Output | Cached input | Batch in / out |
|---|---|---|---|---|
| gemini-4-carbon | $4.00 | $20.00 | $0.20 | $2.00 / $10.00 |
| gemini-4-neon | $3.00 | $15.00 | $0.15 | $1.50 / $7.50 |
| gemini-helium, gemini-4-hydrogen | $1.50 | $7.50 | $0.075 | $0.75 / $3.75 |
| gemini-3.8-flash, gemini-3.6-flash, through 2026 | $0.75 | $3.75 | $0.075 | $0.375 / $1.875 |
| the same two, from 2027 | $1.50 | $7.50 | $0.15 | $0.75 / $3.75 |
| gemini-3.5-flash-lite | $0.30 | $2.50 | $0.03 | $0.15 / $1.25 |
| gemini-3.1-flash-lite (text) | $0.25 | $1.50 | $0.025 | $0.125 / $0.75 |
| gemini-3.1-pro-preview, prompt up to 200k / over | $2.00 / $4.00 | $12.00 / $18.00 | $0.20 / $0.40 | $1.00 / $2.00 in, $6.00 / $9.00 out |
| gemini-3-flash-preview (text) | $0.50 | $3.00 | $0.05 | $0.25 / $1.50 |
| gemini-2.5-flash-lite (text) | $0.10 | $0.40 | $0.01 | $0.05 / $0.20 |

Cache storage is charged per million tokens per hour where listed:
$0.50 for the two Flash models through 2026 and $1.00 from 2027,
$1.00 for the Flash-Lite models and 3 Flash preview, $4.50 for 3.1
Pro preview; not listed for Carbon, Neon, Helium and Hydrogen in the
part read. Grounding with Google Search: for Gemini 3 and newer,
5,000 free queries a month, then $14 per 1,000; for 2.5 Flash-Lite,
1,500 a day free, then $35 per 1,000 grounded prompts. A free tier
exists for all listed models except Carbon, Neon and 3.1 Pro.

**F5. The Google AI consumer plans, read in koruna (CZK) only.**
[vendor claim; vendor plan page, summarising fetch, page undated,
read live 2026-12-30; the fetch was served a local-currency version of the page, so
no USD list price was read] [4], features cross-read on [5]

| Plan | Price a month | Includes, as summarised |
|---|---|---|
| Google AI Plus | 149,99 Kč | 2x the free tier's limits; 400 GB storage |
| Google AI Pro | 549,99 Kč | 4x the free tier's limits; 5 TB; 200 Colab units; expanded Antigravity rate limits; Gemini Neon |
| Google AI Ultra 5x | from 2 999,99 Kč | 5x Pro limits; from 20 TB; Antigravity 5x limits; Gemini Carbon |
| Google AI Ultra 20x | 5 500 Kč | 20x Pro limits; 30 TB per [5] |

[5] adds monthly Google Cloud credits per plan (US$10, US$40,
US$100), but the summary itself calls the column alignment
ambiguous; [5] showed no prices at all. Neither page, as summarised,
mentions Gemini CLI or Jules, and Antigravity limits are given only
in words. The same page [4] lists business plans in USD per user a
month: "Team Standard" $20 billed annually / $25 monthly, "Team
Premium" $100 / $125 with 5x the usage of Standard, "Enterprise"
$30 / $35. This rests on one summarised fetch and I could not
cross-check it; treat it as to be verified by eye.

**F6. Google Workspace, read in euro only.** [vendor claim; vendor
price page, summarising fetch of a truncated page, page undated,
read live 2026-12-30] [6] Per user a month, excluding tax, maximum
300 users for the first three: Starter EUR 6.80, Standard EUR 13.60,
Plus EUR 21.10, Enterprise on request. The page shows an
introductory price (Starter EUR 4.76, Standard EUR 9.52, Plus
EUR 10.55) with the period "Jan 13 - Apr 13, 2027" and standard
pricing from Apr 13, 2027. The page disagrees with itself: the plan
tables say the discount lasts three months, a footnote says the
introductory price holds for the first 20 users for 12 months. An
annual commitment is shown as "Save 16%" without separate prices.
Gemini in Docs, Sheets, Slides, Drive, Meet and Chat is included
from Standard up; Starter has Gemini in Gmail and the chat only.
Antigravity is named on Starter "with flexible usage-based payment"
and on Plus. An add-on "AI Expanded Access" is named without a
price.

**F7. One third-party hosted agent service, Devin.** [vendor claim;
vendor price page, summarising fetch, page undated, read live
2026-12-30] [7] Free $0; Pro $20 a month, one seat, "extra usage at
API pricing", 2 concurrent sessions; Max $200 a month, one seat, 4
concurrent sessions; Teams $80 a month, "Shared on-demand credits
for up to 100 members"; Enterprise "Let's talk". Quotas are not
given in numbers and the page does not mention compute units. A
search summary claimed Teams adds $40 per developer seat; the page
as read does not say this and I did not take it.

**F8. The desktop GPU machine for local AI: MSRP $4,699, dated
February 2026, not confirmed against the live store.** [single
source; vendor forum announcement, dated by the post's timestamp,
summarising fetch] [8] A post of February 25, 2026 in the
Announcements section of the vendor's developer forum states the
MSRP of the NVIDIA DGX Spark Founders Edition rose from $3,999 to
$4,699, in all regions, citing "worldwide constraints in memory
supply", with no hardware change. The page shows a username and no
staff title, so the fetch could not confirm the author is vendor
staff. The vendor's store pages [9] did not answer in two attempts,
so today's price and stock are not confirmed; search results
(not opened, not taken) spoke of higher street prices later in 2026.

**F9. A small server: one tower list price and one cloud range.**
[vendor claim; vendor shop pages, summarising fetches, read live
2026-12-30] Dell PowerEdge T160 tower: "Starting at $3,499.00" USD
for Xeon E-2436 (6 cores), 16 GB ECC RAM, one 2 TB SATA disk, no
RAID controller, no operating system, 12 months basic support; the
page carries offer dates from mid-2026 but no date for the price
[10]. Hetzner cloud servers, excluding VAT: shared "Regular
Performance" from EUR 5.49 a month, dedicated "General Purpose" from
EUR 36.99 a month, shared "Cost-Optimized" from EUR 5.99 a month and
shown as currently not available; sizes, hourly prices and extras
were not on the part read [11].

**F10. The disconfirming query: the hidden costs found.** [vendor
claim; the same vendor pages] The list prices are not the whole
bill. Runtime: $0.08 per session-hour on Claude Managed Agents, and
$0.05 per container-hour for code execution past the free hours [2].
Per-use fees: $10 per 1,000 web searches on Claude [2], $14 per
1,000 grounded queries on Gemini past the free allowance [3].
Storage: Gemini cache storage per million tokens per hour [3].
Multipliers: 1.1x for US-only inference [2]; Haiku 5.5 costs five
times more per token once a prompt passes 100,000 tokens [2];
Gemini 3.1 Pro preview doubles input past 200k [3]. Token counts:
"This tokenizer produces approximately 30% more tokens for the same
text" for Claude 4.7 and later [2], so the same work costs more
than the per-token price suggests against older models. Scheduled
change: two Gemini Flash models double in price from 2027 [3].
Seats: Team needs 2 seats, Enterprise 20, and Enterprise usage is
billed at API rates on top of the seat [1]. Taxes are excluded on
[1], [6] and [11]. Hardware: the Dell price is without an operating
system and with one year of support [10].

## Unexpected

The card names the Claude plans "Pro, Max, Team, Enterprise". The
price page [1] has a further individual tier labelled Ultra at $200
with "10x Pro usage" weekly and no 5-hour limit; the label "Max 20x"
does not appear (the summary notes the button's link still contains
"max_20x"). A comparison written with the older names would
misstate what $200 buys.

Max, Ultra and Team now carry monthly API credits ($100, $200, up to
$500 pooled) [1][2]. This blurs the card's line between "on
subscriptions" and "on tokens": part of a subscription is spendable
at token rates. What the credits may be spent on, and whether a
headless or agent run may draw on the subscription's usage itself,
is on a page [12] I did not open; it is a question of terms, not of
price, but the cost per solution depends on it.

The Workspace page [6] shows a promotion whose dates lie in the
future of the reading date and whose duration the page states two
ways. I cannot say whether the dates are fixed or rolling.

## Not found

- The price of Google's hosted agent runtime (vCPU-hour, GiB-hour,
  storage). The product price page [13] exceeded the fetch size
  limit twice (under two URLs), and Google's price-sheet PDF [14]
  could not be read by my tools. A search summary gave figures; not
  taken.
- A list price for a NAS that runs containers. No vendor-store page
  was found in the search; one retailer page returned 403 [15] and
  another resolved to an unrelated category page. Retailer prices in
  search results were not taken.
- The live store price and stock of the DGX Spark [9].
- USD list prices of the Google AI consumer plans and of Workspace;
  only CZK and EUR were served.
- Numeric usage limits for any subscription (Claude, Google AI,
  Devin): the pages give multiples and words only.
- A page date on any vendor price page.
- Other hosted agent services (the coding agents of other model
  providers and code hosts): not searched, the openings were spent.
- Running costs of own hardware (power, disks for the NAS): not
  searched.

## Relevance to this project

My recommendation, as my own inference: use F2 and F3 as they stand,
since they were read in full from the vendor's documentation, and
have the figures of F1, F4, F5, F6, F7 and F9 checked by eye against
the pages before a cost per solution is computed from them, because
each was read through a summary. This is chosen against treating the
whole note as equally firm. The three gaps that matter most for the
comparison are the Google agent runtime price, a NAS price and
today's price of the desktop GPU machine; each needs a tool that can
read the page or the PDF, or a look by a person.

Also my own inference: for a hosted fleet the token bill, not the
runtime fee, is the dominant term at these rates (the vendor's own
example is $0.08 of runtime against $0.50 of tokens for an hour),
and the 30% tokenizer effect and the cache-hit prices move the
result more than the choice of host. The comparison should therefore
state its assumed token volumes and cache share openly.

The decision on dating is the principal's: whether a live price page
read on a known day counts as dated.

Consult when: computing the cost of a solution on subscriptions
against tokens; sizing a hosted run on managed agents; pricing a run
on one's own hardware; checking whether a plan name or a price in
another note is still current.

## Sources

1. "Pricing", Anthropic, claude.com. Undated; read live 2026-12-30.
   https://claude.com/pricing - primary; summarised fetch; original.
2. "Pricing", Anthropic, Claude platform documentation. Undated;
   read live 2026-12-30.
   https://platform.claude.com/docs/en/about-claude/pricing -
   primary; in full; original.
3. Gemini API pricing, Google. Undated (no last-updated date in the
   part read); read live 2026-12-30.
   https://aistudio.google.com/docs/pricing (redirect target of
   https://ai.google.dev/gemini-api/docs/pricing) - primary;
   summarised fetch, partially: the first 100,000 of 128,392
   characters; original.
4. Gemini subscriptions, Google. Undated; read live 2026-12-30.
   https://gemini.google/subscriptions/ - primary; summarised fetch,
   local-currency version; original.
5. Google AI plans, Google One. Undated; read live 2026-12-30.
   https://one.google.com/about/google-ai-plans/ - primary;
   summarised fetch, local-currency version, no prices shown;
   original.
6. Google Workspace pricing, Google. Undated; carries promotion
   dates Jan 13 - Apr 13, 2027; read live 2026-12-30.
   https://workspace.google.com/pricing - primary; summarised fetch
   of a truncated page, euro version; original.
7. Devin pricing, Cognition. Undated; read live 2026-12-30.
   https://devin.ai/pricing - primary; summarised fetch; original.
8. "2/23/2026 Price Change Announcement", user "aniculescu", NVIDIA
   Developer Forums, Announcements. February 25, 2026, dated by the
   post's timestamp.
   https://forums.developer.nvidia.com/t/2-23-2026-price-change-announcement/361713
   - primary if the author is vendor staff, which the fetch could
   not confirm; summarised fetch; original.
9. NVIDIA Marketplace, DGX Spark.
   https://marketplace.nvidia.com/en-us/enterprise/personal-ai-supercomputers/dgx-spark
   and https://marketplace.nvidia.com/en-us/reservations - primary;
   not opened: no answer within 30 seconds, both.
10. PowerEdge T160 Tower Server, Dell. Undated for the price; offer
    dates of 2026 on the page; read live 2026-12-30.
    https://www.dell.com/en-us/shop/dell-poweredge-servers/poweredge-t160-tower-server/spd/poweredge-t160/pe_t160_tm_vi_vp_sb
    - primary; summarised fetch; original.
11. Cloud servers, Hetzner. Undated (copyright 2026); read live
    2026-12-30. https://www.hetzner.com/cloud/ - primary; summarised
    fetch, only the three starting prices were on the part read;
    original.
12. "API credits for Max, Ultra, and Team plans", Anthropic.
    https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers
    - primary; not opened: linked from [2], openings spent.
13. Agent Platform pricing, Google Cloud.
    https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing
    - primary; not opened: the page exceeded the fetch size limit
    (also under https://cloud.google.com/vertex-ai/pricing).
14. "[Price Sheet] Gemini Enterprise Agent Platform", Google.
    https://services.google.com/fh/files/emails/b_502770571_gemini_enterprise_agent_platform_pricing.pdf
    - primary; not opened for content: a PDF my tools could not
    read; only its title was visible.
15. Synology DiskStation DS925+, CDW.
    https://www.cdw.com/product/synology-disk-station-ds925-nas-server/8412484
    - secondary (retailer); not opened: HTTP 403.

## Opened and not used

- https://www.staples.com/synology-ds925-diskstation-ds925-nas-storage-system/product_TS114823392
  - resolved to a category page of storage drives, off the question.

## Search record

Queries, in order: Google agent platform runtime pricing per
vCPU-hour; DGX Spark price on the vendor's marketplace; Synology
DS925+ price official store; Devin pricing plans 2026.

Pages opened (an opening being a fetch, failed ones counted):
claude.com/pricing; the Claude platform pricing page; the Gemini API
pricing page (redirect, then its target); the Google AI plans page;
the Gemini subscriptions page; the Workspace pricing page; the
Vertex AI pricing page (too large); the Agent Platform pricing page
(too large); the NVIDIA marketplace product page (no answer); the
NVIDIA forum announcement; devin.ai/pricing; the Google price-sheet
PDF (unreadable); the CDW product page (403); the Dell T160 page;
the Hetzner cloud page; the Staples page (wrong page); the NVIDIA
marketplace reservations page (no answer). Nineteen openings, of
which eleven returned usable content.

The disconfirming query was answered from the vendors' pages
themselves and found hidden costs in every perspective that was
read: runtime, per-search and storage charges, multipliers, the
tokenizer effect, a scheduled price rise, seat minimums, usage on
top of a seat, and excluded taxes (F10).

The run ended on the opening budget, which was exceeded by a few
openings because six failed. The stop rule's "a primary source for
every perspective" was not met for the NAS, for Google's hosted
agent runtime and for the live price of the desktop GPU machine.
