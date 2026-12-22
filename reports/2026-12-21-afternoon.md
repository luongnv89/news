# The AI Gazette — Afternoon edition, Monday 21 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-21-afternoon
- Issued: 21 Dec 2026, 16:07 CET (Paris)
- Reporting window: 21 Dec 2026, 05:38 CET to 21 Dec 2026, 16:07 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-21-morning
- Price: Complimentary

## Editor's note

Since this morning's edition, the day's biggest development came at 15:00 Paris time: OpenAI launched **Voyager, an invitation-only program** whose first model, **GPT-Ada**, will not be released to the public or to subscribers. Its system card, published the same day, rates the model at OpenAI's **Critical level for cybersecurity**. Three earlier stories moved: the Mistral chief executive joined the criticism of Anthropic's pretraining-research block, China's foreign ministry threatened 'resolute measures' before a House vote on the Senate's chip-export package, and a Financial Times report says part of Nscale's West Virginia data centre for Anthropic collapsed in high winds before work paused. No new model was released for general use in this window. OpenAI's partner results and benchmark figures are its own claims and are labelled as such.

## The News

### OpenAI keeps its new GPT-Ada model for invited partners in a program called Voyager, and Axios reports it has pitched access deals worth up to nine figures

*Models · New*

**Published:** 21 Dec 2026, 15:00 CET

OpenAI on Monday launched **OpenAI Voyager**, a program that gives selected companies and research organisations access to capabilities it has not released broadly. The first model offered through it is **GPT-Ada**. OpenAI says it will 'grant access to partners on specific use cases based on the problems they want to solve', and that in some cases its researchers will run experiments for partners on models still in development. Its system card says the model is offered 'through OpenAI and our cloud partners'; the announcement gives **no price and no date for a wider release**.

OpenAI's announcement is mostly a list of its own results, which it says came from internal use and early partners. Asked to design a 64-bit out-of-order RISC-V processor core from a written specification, GPT-Ada's passing designs reached an estimated average throughput of **5.0 times a reference core**, against 2.1 times for GPT-6.3 Astra, OpenAI says. It also reports a score of 37.1 on the chip-design part of SemiAnalysis's GDPx benchmark against 15.6 for Claude Fable 5.2, GPU kernel work that it says could cut a $100 million hardware bill to as little as $28 million for the same traffic, and a JavaScript engine built by one Codex engineer in two days.

Two companion posts make further claims. One says physicists used GPT-Ada in two new preprints, including a simpler model of accelerating expansion in M-theory by G. Bruno De Luca, Eva Silverstein and Gonzalo Torroba, posted to arXiv on 18 December. The other says a small OpenAI team used the model to build two game prototypes in about two weeks, one from the animated film CRITTERZ. AMD, Shopify, Higgsfield, Epic Games and Diode Computers tested GPT-Ada before the launch, CNBC reports.

Axios reports that OpenAI and Anthropic have floated selling access to unreleased frontier models to potential partners, with some discussions of **nine-figure deals**, and that some businesses see the proposals as coercive. One person pitched by OpenAI said the approach implied that declining would be risky because competitors could pay for access, according to Axios. OpenAI told Axios that its 'commitment to broadly accessible AI hasn't changed' and that Voyager gives partners earlier access to models that would historically have stayed internal.

**Analysis — why it matters:** *Analysis: OpenAI is offering its newest model only to partners it chooses rather than releasing it. Taken with Anthropic's research block on its next Opus, it marks **a shift towards gated access** at the two leading labs, which decides who gets the strongest systems first.*

**Caveat:** Every capability figure here is **OpenAI's own claim** from its blog posts; GPT-Ada is not on the public GDPx leaderboard and no outside group has published tests of it. The Axios deal sizes come from unnamed sources. Axios answered plain requests with HTTP 403 and was read through a web-extraction tool.

**Community reaction (opinion, not verified fact):**

> “A bit depressing. The public will no longer be privileged to use the best models.” — [simianwords on Hacker News](<https://news.ycombinator.com/item?id=50990959>)

> “So they're doing the same thing as Anthropic (holding back capabilities), but with an allowlist instead of a blocklist?” — [rzk on Hacker News](<https://news.ycombinator.com/item?id=50991080>)

**Sources:**

1. [OpenAI: Introducing OpenAI Voyager](<https://openai.com/index/voyager/>) — primary source. Checked: 21 Dec 2026, 16:05 CET
2. [OpenAI: GPT-Ada helps physicists make progress on decades-old problems](<https://openai.com/index/gpt-ada-physics/>) — primary source. Checked: 21 Dec 2026, 16:05 CET
3. [OpenAI: The next generation of game development](<https://openai.com/index/next-generation-game-development/>) — primary source. Checked: 21 Dec 2026, 16:05 CET
4. [arXiv: A Frontier de Sitter model in M theory (De Luca, Silverstein, Torroba)](<https://arxiv.org/abs/2612.30255>) — primary source. Checked: 21 Dec 2026, 16:05 CET
5. [CNBC: OpenAI launches Voyager, bringing advanced models and capabilities to select companies](<https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html>) — reporting. Checked: 21 Dec 2026, 16:05 CET
6. [Axios: OpenAI, Anthropic float multi-million dollar deals for unreleased frontier AI](<https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models>) — reporting. Checked: 21 Dec 2026, 16:05 CET
7. [Hacker News: comment by simianwords](<https://news.ycombinator.com/item?id=50990959>) — community. Checked: 21 Dec 2026, 16:04 CET
8. [Hacker News: comment by rzk](<https://news.ycombinator.com/item?id=50991080>) — community. Checked: 21 Dec 2026, 16:04 CET

### OpenAI's system card says GPT-Ada meets its 'Critical' cybersecurity threshold, the level for models that can find and exploit flaws in hardened systems without human help

*Research · New*

**Published:** 21 Dec 2026

OpenAI published a system card for GPT-Ada on Monday, as an addendum to the GPT-6.3 Astra card. Under its Preparedness Framework the company determined that GPT-Ada meets the **Critical threshold for cybersecurity** and the **High threshold** for both biological and chemical capabilities and AI self-improvement. OpenAI says it has applied 'our strongest safeguards yet' to the model, inside the company as well as outside.

The framework defines Critical cybersecurity as a model that can find and build working zero-day exploits in many hardened real-world critical systems without human intervention, or devise and carry out novel end-to-end attacks on hardened targets from a high-level goal. On one internal test, reaching arbitrary code execution in the Chrome renderer through flaws disclosed between June and August 2026, GPT-Ada succeeded on the first try **95% of the time**, against 90% for GPT-6.3 Astra, the card shows.

On biology, GPT-Ada scored 0.6007 on a virus-capsid prediction task at maximum reasoning, **just above the 0.60 indicative threshold** for a Critical rating, and 0.5996 in its long-running mode. OpenAI says a Critical biology rating requires a majority of its thresholds, and on a second task, predicting how mutations change the SHP2 protein, the model scored 0.4316 against a 0.60 threshold. The card describes the release as a 'limited, invitation-only preview for a select group of trusted enterprises' that must pass eligibility checks, meet geographic requirements and accept terms stricter than OpenAI's usage policies.

**Analysis — why it matters:** *Analysis: the rating is OpenAI's own judgement under its own framework, but it is the company saying in writing that its newest model reaches the top cyber-risk tier it defines. That is **the stated reason** the model is limited to vetted partners rather than released.*

**Caveat:** These are **OpenAI's internal evaluations**, which it says are a lower bound on what the model can do; the card was read on OpenAI's Deployment Safety Hub and no outside replication was found.

**Sources:**

1. [OpenAI Deployment Safety Hub: Addendum to GPT-6.3 Astra System Card: GPT-Ada](<https://deploymentsafety.openai.com/gpt-ada>) — primary source. Checked: 21 Dec 2026, 16:05 CET
2. [OpenAI: Introducing OpenAI Voyager](<https://openai.com/index/voyager/>) — primary source. Checked: 21 Dec 2026, 16:05 CET

### UPDATE: Mistral chief Arthur Mensch, a co-author of the Chinchilla scaling paper, tells Anthropic its research block is 'not a great way' to pay back what it learned

*Industry & policy · Updated*

**Published:** 21 Dec 2026, 07:44 CET

Update to this morning's edition, which reported the weekend backlash to Anthropic's plan to block LLM pretraining research on its next Opus model. At 07:44 Paris time on Monday, **Mistral AI chief executive Arthur Mensch** posted on X: 'Not a great way for paying back what you learned from others', linking the 2022 DeepMind paper 'Training Compute-Optimal Large Language Models', the **Chinchilla scaling study**, on which arXiv lists him among the authors.

The same post added 'We'll breed cats against your god' with the tags \#lechat and \#DeClaude, a reference to Mistral's Le Chat assistant. A Hacker News submission of the post drew over 800 points during the day. Anthropic's announcement says the block covers pretraining data, tokenizers, model architectures, optimizers and scaling, that blocked work falls back to an earlier Claude model in its apps, and that its own research models are not limited.

**Analysis — why it matters:** *Analysis: the head of Europe's best-known AI lab has now joined Nvidia, Hugging Face and Elon Musk in criticising the move, and he did it by pointing at scaling research, **one of the areas Anthropic will block**.*

**Caveat:** Mensch's post is his opinion; no public reply from Anthropic was found.

**Community reaction (opinion, not verified fact):**

> “Not a great way for paying back what you learned from others” — [Arthur Mensch (@arthurmensch)](<https://x.com/arthurmensch/status/2134902728568774739>)

> “It’s frustrating but tbh I’m surprised people are surprised.” — [rich\_sasha on Hacker News](<https://news.ycombinator.com/item?id=50988475>)

**Sources:**

1. [X: Arthur Mensch (@arthurmensch), 21 December 2026](<https://x.com/arthurmensch/status/2134902728568774739>) — community. Checked: 21 Dec 2026, 16:02 CET
2. [arXiv: Training Compute-Optimal Large Language Models (Hoffmann et al., 2022)](<https://arxiv.org/abs/2203.15556>) — primary source. Checked: 21 Dec 2026, 16:05 CET
3. [Anthropic: Expanding our safeguards on AI research](<https://www.anthropic.com/news/expanding-safeguards-ai-research>) — primary source. Checked: 21 Dec 2026, 16:05 CET
4. [Hacker News: discussion of Mensch's post](<https://news.ycombinator.com/item?id=50988103>) — community. Checked: 21 Dec 2026, 16:04 CET
5. [Hacker News: comment by rich\_sasha](<https://news.ycombinator.com/item?id=50988475>) — community. Checked: 21 Dec 2026, 16:04 CET

### UPDATE: China threatens 'resolute measures' over the Senate's AI chip-export package as the House prepares a Monday vote that needs a two-thirds majority

*Industry & policy · Updated*

**Published:** 21 Dec 2026

Update to this morning's edition, which reported the Senate passing S.6088, the Export Controls Modernization Act of 2026, by unanimous consent. At its regular briefing on Monday, Chinese foreign ministry spokesman **Guo Jiakun** said China 'firmly opposes the US overstretching the concept of national security, abusing export controls and wantonly imposing illegal sanctions', China Daily reports, and that **China will take resolute measures** to safeguard its interests and protect Chinese companies.

The House of Representatives is due to vote on the package on Monday, US time, the BBC reports, under a fast-track procedure that **requires a two-thirds majority**, according to Lianhe Zaobao. The package combines the Chip Security Act with the AI Overwatch Act and the MATCH Act; Anadolu reports that it would require Commerce Department licences for certain chips and location checks or other security mechanisms to detect diversion. China's commerce ministry had threatened countermeasures over the same bills on 10 December, when they were attached to the defence bill.

**Analysis — why it matters:** *Analysis: Beijing's warning comes weeks before the US-China truce on rare-earth export curbs is due to lapse, so a House passage today would come shortly before that suspension ends.*

**Caveat:** The House vote had not happened at the time of this edition; the BBC dates the rare-earth suspension's expiry to 10 January 2027.

**Sources:**

1. [China Daily: China urges US to stop weaponizing trade issues after Senate passes chip export curbs](<https://www.chinadaily.com.cn/a/202612/21/WS6b28ec9ee4b03ebf851a3947.html>) — reporting. Checked: 21 Dec 2026, 16:05 CET
2. [BBC: China threatens 'measures' against US laws to restrict AI chip exports](<https://www.bbc.com/news/articles/cqp88nw0nxyyo>) — reporting. Checked: 21 Dec 2026, 16:05 CET
3. [Lianhe Zaobao: Beijing urges US to stop politicising trade as Senate passes new AI chip export controls](<https://www.zaobao.com.sg/en/news/china/beijing-urges-us-stop-politicising-trade-senate-passes-new-ai-chip-export-controls>) — reporting. Checked: 21 Dec 2026, 16:05 CET
4. [Anadolu Agency: China threatens 'measures' as US Senate passes chip export bill](<https://www.aa.com.tr/en/asia-pacific/china-threatens-measures-as-us-senate-passes-chip-export-bill/4166050>) — reporting. Checked: 21 Dec 2026, 16:05 CET

### UPDATE: Part of the steel frame at Nscale's West Virginia data centre for Anthropic collapsed in high winds days before work paused, the FT reports

*Industry & policy · Updated*

**Published:** 21 Dec 2026, 06:00 CET

Update to the 10 December morning edition, which reported Nscale winding down work on its Monarch Compute Campus in Mason County, West Virginia, until financing closes. The Financial Times reported on Monday that **part of the steel framework** erected for a building at the site **collapsed in high winds in early December**, damaging construction equipment including a mobile crane and at least two forklifts, Reuters reports.

The site was unoccupied at the time and the area was secured at once, and Nscale has opened an investigation into whether site protocols were followed, according to the FT report as carried by Reuters and Bloomberg. Reuters said it could not immediately verify the report; Nscale declined to comment to the FT, Bloomberg says. Monarch backs Nscale's **$45 billion computing agreement with Anthropic**, which can end the contract if financing or delivery deadlines are missed.

**Analysis — why it matters:** *Analysis: Nscale has said the pause is about money, not the site. A structural failure on top of the financing gap adds a second question for the lenders it needs before its February deadline.*

**Caveat:** The collapse rests on the **FT's unnamed sources** and drone footage; the FT article is paywalled and was not read, so its details come from Reuters' and Bloomberg's accounts of it.

**Sources:**

1. [Reuters via CNA: Nscale's data centre for Anthropic suffered partial collapse days before work halt, FT reports](<https://www.channelnewsasia.com/business/nscales-data-centre-anthropic-suffered-partial-collapse-days-work-halt-ft-reports-6729076>) — reporting. Checked: 21 Dec 2026, 16:05 CET
2. [Bloomberg via Yahoo Finance: Nscale's Data Center for Anthropic Damaged Before Pause, Report Says](<https://finance.yahoo.com/technology/ai/articles/nscale-data-center-anthropic-damaged-070758726.html>) — reporting. Checked: 21 Dec 2026, 16:05 CET

## Key patterns (editorial analysis)

- Both leading labs are now **limiting who gets their strongest capabilities**: OpenAI by inviting partners into Voyager, Anthropic by blocking pretraining research on its next Opus.
- OpenAI's own system card puts GPT-Ada at the **Critical cybersecurity level**, and that rating is the stated reason for the gated release.
- Outside the labs, the chip-export package and Nscale's stalled Anthropic campus show policy and financing shaping the AI build-out.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: not reached (blocked): Reddit refused direct requests with HTTP 403 and no Arctic Shift posts came back, 0 threads
- hackernews: ok (29 stories)
- github: ok (5 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 2 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Hacker News, dev.to and GitHub. It ran before OpenAI's 15:00 Voyager launch, so that story came from OpenAI's news feed, a Hacker News scan of the window and web reads, checked against OpenAI's own pages and its system card.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit not reached: Reddit blocked direct requests (HTTP 403) and the run returned no Reddit threads, so this is not evidence of no Reddit discussion.
- X: 2 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches (Voyager, Arthur Mensch, Nscale, the chip bills); Mensch's post came from the Hacker News front page and is quoted; a Paul Triolo post on the House vote predates the window and was used only as a lead.
- Routes and limits: Axios answered HTTP 403 to plain requests and was read through a web-extraction tool. Hacker News comments were read through the Algolia API because the site answered HTTP 419. The Financial Times reports on Nscale and on OpenAI's lenders are paywalled and were not read; the Nscale story relies on Reuters' and Bloomberg's accounts. A West Virginia News article on the collapse answered HTTP 429 and was not cited.
- Considered and not carried: Epic Games' new terms barring use of its content to train AI (dated 13 December, effective 21 January 2027); the Grok wrongful-death lawsuit (filed 17 December); OpenAI's per-query energy and water report (9 December); a Rest of World report on a Lebanese family's suit against OpenAI (filed 14 October); a Truth Social post by President Trump urging data-centre builders towards Alabama, Louisiana and West Virginia (no policy change); a report that Nvidia's Hugging Face purchase is under EU review (no primary source found).
- Newsletter leads from the Iris mail bot (21 December file, eight leads): the Anthropic backlash runs here as an update and OpenAI's EIM1 pause ran this morning; Nemotron-Labs Cascade-3 (18 December) is outside the window; the Mistral 5 models ran on 18 and 19 December; ChatGPT dots email addresses and Grok's share of SpaceX's coding tool had no source link and were not pursued; the FAA air-traffic lead rests on a paywalled New York Times report.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟡 HN: 29 stories │ 2,685 points │ 1,709 comments
├─ 👩‍💻 dev.to: 12 articles │ 278 reactions │ 314 comments
├─ 🐙 GitHub: 5 items │ 69 reactions │ 25 comments
---
```
