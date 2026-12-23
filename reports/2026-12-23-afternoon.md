# The AI Gazette — Afternoon edition, Wednesday 23 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-23-afternoon
- Issued: 23 Dec 2026, 16:08 CET (Paris)
- Reporting window: 21 Dec 2026, 20:35 CET to 23 Dec 2026, 16:07 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-23-morning
- Price: Complimentary

## Editor's note

No new frontier model this afternoon. The chip-export fight sharpened: President Trump told the Wall Street Journal the bill Congress passed would **likely cause a large-scale trade war**, and Reuters reported that China is weighing a possible outright ban on rare-earth exports in response. A CBS News review of stock-exchange filings found **$512.1 million** of deals for restricted Nvidia chips by Chinese companies, and the New York Times reported that SpaceX is on track to buy about $250 billion of Nvidia chips next year. Two items from Monday evening that no edition carried also run here: Anthropic's developer notes for Claude 5.6, which end the guarantee that structured outputs match a schema, and CoreWeave's $6.1 billion data centre plan in Mississippi. To carry them, the window opens at **20:35 Paris time on Monday 21 December**, the minute Mississippi's governor posted the CoreWeave release, rather than at this morning's 05:37; nothing else from that stretch that an earlier edition carried is repeated.

## The News

### UPDATE: Anthropic's notes for Claude 5.6 end the guarantee that structured outputs match a schema, and keep self-serve business data for 30 days

*Models · Updated*

**Published:** 21 Dec 2026

Update to this paper's 22 December editions, which reported the release of Claude Opus 5.6 and Sonnet 5.6 and the developer backlash against their cyber safeguards. Two changelog entries Anthropic posted on launch day, Monday 21 December, were not covered then. The first says both models use **Structured Outputs v2**, which Anthropic calls 'a breaking change: the API no longer guarantees that a response matches your schema', for JSON outputs and strict tool use.

When a response cannot match, Anthropic's troubleshooting page says it ends with a new stop reason, **schema\_enforcement\_failed**, with a 200 status code; the content can be empty or cut short, and **the customer is billed for the response**. Amazon Bedrock returns a 400 error instead, batch results are marked as succeeded, and the SDKs do not retry. Notebookcheck's write-up of the change drew a Hacker News thread on Wednesday afternoon.

The second entry covers data retention. For self-serve Claude Platform customers, Anthropic says, Opus 5.6 is available with data retention: data is **stored for 30 days** by Anthropic or the cloud provider and then deleted, except in limited cases. Enterprise customers can use Zero Data Retention, and companies without an account team can apply for it. Anthropic says consumer plans, including Claude Code on them, do not change, and that it **updated the page on 22 December** to clarify who is affected.

Criticism of the new models kept growing on Wednesday: a 'Tell HN' post titled 'Claude Is Stopping My Everything', submitted at 09:07 Paris time, passed **950 points** by the afternoon, with its author saying Claude will no longer let them fuzz their own protocol.

**Analysis — why it matters:** *Analysis: developers who switch to 5.6 now have to check every structured reply and pay for the ones that fail, and businesses with strict data rules may have to stay on older models or apply for zero retention.*

**Caveat:** The changelog entries carry dates only; their exact posting time is not shown, and this edition dates them to the launch evening of 21 December. Anthropic says a schema mismatch happens 'in rare cases'; it gives no rate. Hacker News points are a measure of attention, not of how many users are affected.

**Community reaction (opinion, not verified fact):**

> “I cancelled my Claude today. At work I will also recommend to not use Claude any longer.” — [jamesholden on Hacker News](<https://news.ycombinator.com/item?id=51020848>)

> “Is this perhaps Anthropic just acknowledging a reality that was always the case? LLMs never do anything with 100% certainty.” — [TazeTSchnitzel on Hacker News](<https://news.ycombinator.com/item?id=51023216>)

**Sources:**

1. [Anthropic changelog: Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6](<https://claude.com/changelog/structured-outputs-v2>) — primary source. Checked: 23 Dec 2026, 16:05 CET
2. [Claude Platform docs: Troubleshooting structured outputs](<https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting>) — primary source. Checked: 23 Dec 2026, 16:05 CET
3. [Anthropic changelog: Claude Opus 5.6 and data retention](<https://claude.com/changelog/claude-opus-5-6-data-retention>) — primary source. Checked: 23 Dec 2026, 16:05 CET
4. [Notebookcheck: Anthropic announces Claude 5.6 kills guaranteed JSON outputs and bills you when it fails](<https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html>) — reporting. Checked: 23 Dec 2026, 16:05 CET
5. [Hacker News: Tell HN: Claude Is Stopping My Everything](<https://news.ycombinator.com/item?id=51019938>) — community. Checked: 23 Dec 2026, 16:05 CET
6. [Hacker News comment by jamesholden](<https://news.ycombinator.com/item?id=51020848>) — community. Checked: 23 Dec 2026, 16:05 CET
7. [Hacker News comment by TazeTSchnitzel](<https://news.ycombinator.com/item?id=51023216>) — community. Checked: 23 Dec 2026, 16:05 CET

### Mistral adds a $74.99-a-month Max plan for its Vibe coding agent, with five times the Pro plan's usage

*Coding & agents · New*

**Published:** 23 Dec 2026, 09:01 CET

Mistral launched a **Max plan for Mistral Vibe**, its assistant and coding agent, announced by its @MistralAI account at 09:01 Paris time on Wednesday. Its pricing page lists Max at **$74.99 a month** before taxes, against $14.99 for Pro.

Max offers **five times Pro's usage** in Vibe, in the command line, the IDE or on the web, plus faster responses and priority access at peak times, according to the page. Both plans include Mistral 5 Flash and Nano, the company's newest models.

**Analysis — why it matters:** *Analysis: a heavy-use tier puts Mistral's coding agent on the same pricing ladder as rival agent plans, a sign that all-day agent use is now priced as its own product.*

**Caveat:** The page gives usage only relative to Pro, not in messages or tokens, so what five times Pro means in practice is not stated.

**Sources:**

1. [Mistral AI on X: the Max plan is here](<https://x.com/MistralAI/status/2135646884492714155>) — primary source. Checked: 23 Dec 2026, 16:02 CET
2. [Mistral: Pricing](<https://mistral.ai/pricing/>) — primary source. Checked: 23 Dec 2026, 16:05 CET

### UPDATE: Trump says the chip-export bill would 'likely cause a large-scale trade war', as Reuters reports China is weighing a rare-earth export ban in response

*Industry & policy · Updated*

**Published:** 23 Dec 2026, 11:49 CET

Update to this morning's edition, which reported President Trump saying 'We'll see' when asked whether he would sign the chip-export package Congress passed 331 to 0. In a follow-up text to his Wall Street Journal interview, Trump wrote that the legislation would **likely cause a large-scale trade war, and worse**, and that 'The chip market is crashing!', CNBC reported, citing the Journal.

On Wednesday Reuters reported, citing two people familiar with the matter, that China is considering broad new rare-earth export restrictions, **including a possible outright ban**, in retaliation for the bill. One of the people said Beijing is also weighing whether to extend its controls to **foreign-made chipmaking equipment containing Chinese rare earths**.

Reuters notes that China suspended earlier rare-earth measures under a trade truce with Washington, and that the suspension **expires on 10 January**, with talks under way to extend it. The Netherlands and Japan have also objected to the bill, which would press them to tighten their own controls on chipmaking equipment.

**Analysis — why it matters:** *Analysis: the president now voices the same fear as China's reported threat, which makes a veto or a delayed signature a live possibility for a bill that passed without a single vote against.*

**Caveat:** The rare-earth plan rests on unnamed sources and is under consideration, not decided. The Journal's and Reuters' own pages were not read; their reports are cited through CNBC and BNN Bloomberg's copy of the Reuters story. Trump has not said whether he will sign or veto.

**Community reaction (opinion, not verified fact):**

> “Trump Says Bill Restricting Chip Exports to China Will Likely Cause Trade War—The president expressed skepticism about the legislation and supported selling all but elite chips to Beijing” — [Jonathan Cheng (@JChengWSJ)](<https://x.com/JChengWSJ/status/2135684591029551352>)

**Sources:**

1. [CNBC: Trump reportedly warns AI chip export curbs risk 'large scale trade war'](<https://www.cnbc.com/2026/12/23/trump-ai-chip-exports-china-trade-war.html>) — reporting. Checked: 23 Dec 2026, 16:05 CET
2. [Reuters, via BNN Bloomberg: China weighs broader rare earth export curbs in showdown over U.S. chip bill, sources say](<https://www.bnnbloomberg.ca/business/international/2026/12/23/china-weighs-broader-rare-earth-export-curbs-in-showdown-over-us-chip-bill-sources-say-reuters-exclusive>) — reporting. Checked: 23 Dec 2026, 16:05 CET
3. [Jonathan Cheng (Wall Street Journal) on X](<https://x.com/JChengWSJ/status/2135684591029551352>) — community. Checked: 23 Dec 2026, 16:02 CET

### CBS News finds Chinese companies disclosed $512 million of deals for restricted Nvidia chips in their own stock-exchange filings

*Industry & policy · New*

**Published:** 23 Dec 2026, 12:00 CET

A CBS News investigation published on Wednesday found **23 deals worth $512.1 million**, signed between 2023 and August 2026, in which companies listed on the Shanghai, Shenzhen, Hong Kong and Taiwan exchanges agreed to buy Nvidia chips that need a US licence for sale to China. Their filings show at least **$177.5 million** of the hardware reached Chinese customers. CBS says it reviewed **9 million pages of filings** with the help of AI.

The chips range from the older A100 to the Blackwell Ultra B300, which the US has never authorised for export to China. In one case a Hong Kong-listed former washing-machine retailer's subsidiary sold eight servers with 64 Blackwell Ultra chips for $5.3 million. CBS says some purchases may have been licensed: the largest, a $193.1 million order of servers matching the H200, went to a buyer Commerce had approved for 4,250 H200 chips.

A Commerce spokesperson told CBS that smuggling had been a persistent problem since the Biden administration and that the department had charged 18 people in six investigations. An Nvidia spokesman said the company opposes use of its products by any adverse military and supports efforts to combat diversion.

**Analysis — why it matters:** *Analysis: the findings land as Trump weighs the bill that would make Nvidia track where its chips end up, and they show that much of the trade was visible in public records.*

**Caveat:** CBS says some purchases may have been authorised by the US government, and in at least one case the filings do not say who supplied the servers. The figures are CBS's own analysis of company filings.

**Sources:**

1. [CBS News: China's pursuit of $500 million in Nvidia chips hid in plain sight, corporate filings reveal](<https://www.cbsnews.com/news/china-pursuit-nvidia-chips-corporate-filings-reveal>) — reporting. Checked: 23 Dec 2026, 16:05 CET

### SpaceX is on track to buy about $250 billion of Nvidia chips in 2027, a third of Nvidia's projected sales, the New York Times reports

*Industry & policy · New*

**Published:** 23 Dec 2026

The New York Times reported on Wednesday that SpaceX is on track to buy **about $250 billion of Nvidia chips** in 2027, according to MarketWatch and other accounts of the report. That would be roughly a third of Nvidia's projected sales for the year; MarketWatch put FactSet's analyst estimate at **$727 billion**.

The Times cites one unnamed source for the figure and four for the discounts Nvidia has given SpaceX, according to OnInvest's account. The Times also reports that SpaceX's AI unit uses about 2 million advanced Nvidia chips. MarketWatch said Nvidia and SpaceX had not immediately replied to requests for comment.

**Analysis — why it matters:** *Analysis: one customer on that scale would cushion Nvidia against lost China sales, but it would also tie a third of its revenue to a single buyer.*

**Caveat:** The New York Times article is paywalled and was not read; the figures come from MarketWatch's and OnInvest's accounts of it. The $250 billion is an unnamed source's projection, not a disclosed order; neither company has confirmed it.

**Sources:**

1. [MarketWatch, via Morningstar: Elon Musk's SpaceX is reportedly buying $250 billion of Nvidia chips](<https://www.morningstar.com/news/marketwatch/20261223100/elon-musks-spacex-is-reportedly-buying-250-billion-of-nvidia-chips-wall-street-isnt-celebrating-yet>) — reporting. Checked: 23 Dec 2026, 16:05 CET
2. [OnInvest: SpaceX plans to purchase $250 billion worth of Nvidia chips in 2027, NYT](<https://en.oninvest.com/article/spacex-plans-to-purchase-250-billion-worth-of-nvidia-chips-in-2027-nyt>) — reporting. Checked: 23 Dec 2026, 16:05 CET

### CoreWeave plans more than $6.1 billion for a 140 MW AI data centre in Ellisville, Mississippi

*Industry & policy · New*

**Published:** 21 Dec 2026, 20:35 CET

CoreWeave plans to build a **140-megawatt AI data centre** in Ellisville, Mississippi, and invest **more than $6.1 billion** in phases tied to project milestones, Governor Tate Reeves's office announced on Monday evening, Paris time. No earlier edition carried it.

The release says the project should create 40 full-time jobs and about 1,100 construction jobs at its peak, and **more than $300 million** in local tax revenue over its first ten years. CoreWeave will pay $20 million over ten years under a community benefits agreement, and the state is providing a data-centre sales and use tax exemption.

CoreWeave's project page says the site will use closed-loop cooling filled once, and that the company pays for the power infrastructure the project needs; Mississippi Power would serve it.

**Analysis — why it matters:** *Analysis: it adds another large AI site in a state already courting data centres, with the company promising up front to pay for its own power connection, a growing condition for local approval.*

**Caveat:** These are plans and projections from the governor's office and CoreWeave; no construction start date was given, and the community payments begin only once required approvals are in place.

**Sources:**

1. [Office of Governor Tate Reeves: CoreWeave Plans More Than $6.1 Billion Multiyear Investment in Ellisville](<https://governorreeves.ms.gov/coreweave-plans-more-than-6-1-billion-multiyear-investment-in-ellisville/>) — primary source. Checked: 23 Dec 2026, 16:05 CET
2. [CoreWeave: Ellisville, Mississippi AI Data Center](<https://www.coreweave.com/ai-data-center-development/ellisville-mississippi>) — primary source. Checked: 23 Dec 2026, 16:05 CET
3. [Governor Tate Reeves on X](<https://x.com/tatereeves/status/2135116671832453170>) — primary source. Checked: 23 Dec 2026, 16:02 CET

## Key patterns (editorial analysis)

- Washington's chip bill now faces doubt from the president who must sign it, with **China's rare-earth threat** reported the same day.
- Nvidia's demand picture splits in two: CBS found restricted deals in Chinese filings, while SpaceX is reported to be buying about a third of its projected 2027 sales.
- Anthropic's 5.6 trade-offs reach developers' bills: **failed structured replies are charged**, and self-serve business data is kept for 30 days.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: not reached (blocked): Reddit refused direct requests with HTTP 403 and Arctic Shift answered HTTP 500, 0 threads
- hackernews: ok (40 stories)
- github: ok (5 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 5 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Hacker News, dev.to and GitHub; its top cluster was a Hacker News thread on Cloudflare's Responsible AI page. The stories came from a Hacker News scan of the window, news and company feeds and web reads, each checked against primary pages where they exist.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit not reached: Reddit blocked direct requests (HTTP 403) and the Arctic Shift archive answered HTTP 500, so this is not evidence of no Reddit discussion.
- X: 5 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches (the chip bill, Claude 5.6's structured outputs, CoreWeave in Mississippi, Mistral's Max plan); the posts read give the announcement times of Mistral's and Governor Reeves's posts and a Wall Street Journal reporter's summary. The Claude search returned only posts from before the window.
- Window widened to Monday 21 December 20:35 Paris time, before this morning's 05:37, to carry Anthropic's Claude 5.6 developer notes (dated 21 December, launch evening) and CoreWeave's Mississippi plan (released 20:35 Paris time), which no earlier edition carried. The widening stays within 48 hours of window end.
- Routes and limits: the Wall Street Journal and New York Times reports were not read (paywalled) and are cited through CNBC, MarketWatch's Morningstar copy and OnInvest; Reuters' own page was not read, and its report is cited through BNN Bloomberg's copy. Data Center Dynamics answered HTTP 403 and is not cited. Hacker News answered HTTP 419, so its threads were read through the Algolia API.
- Considered and not carried: the Cloudflare Responsible AI page change (the edit dates from 8 to 15 December by archive snapshots, outside the window, and Cloudflare had not commented), Jensen Huang's remarks on renting rather than selling chips to less-trusted customers and a ServiceNow AI Platform flaw added to CISA's exploited list (not verified in time).
- Newsletter leads from the Iris mail bot (23 December file, seven leads, none with a source link): Anthropic's cryptography notes ran this morning and GPT-6.2 Cyber on 22 December; Meta's Muse Network, Amazon's Instinct agent deal, OpenAI retiring GPT-5.6 models, OWASP's AIVSS and Grok Build were not verified in time and are not carried.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟡 HN: 40 stories │ 6,982 points │ 2,394 comments
├─ 👩‍💻 dev.to: 12 articles │ 169 reactions │ 156 comments
├─ 🐙 GitHub: 5 items │ 137 reactions │ 85 comments
---
```
