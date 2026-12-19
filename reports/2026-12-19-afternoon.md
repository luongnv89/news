# The AI Gazette — Afternoon edition, Saturday 19 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-19-afternoon
- Issued: 19 Dec 2026, 16:09 CET (Paris)
- Reporting window: 18 Dec 2026, 00:00 CET to 19 Dec 2026, 16:08 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-19-morning
- Price: Complimentary

## Editor's note

Saturday afternoon's lead: sworn statements from former OpenAI and Anthropic researchers, filed with the four states' lawsuit against AI labs, say **commercial pressure won over safety**; one says OpenAI never enforced the test pause before its Hugging Face hack. Also: the US blacklists **47 more firms** over AI-chip diversion, including Megaspeed's Indonesian unit, and Taiwan says it will check the ten Taiwanese ones; Prime Intellect releases the open INTELLECT-4; Meta's Muse will feed chat summaries into Facebook and Instagram ads; and Character.AI's buyer accepts limits on 21 million users' data. No new frontier model in this window. Saturday daytime was quiet, so the window opens at midnight Paris on Friday to carry four Friday items the morning edition did not run (see the coverage notes).

## The News

### Prime Intellect releases INTELLECT-4, a 284-billion-parameter open model under the MIT licence, post-trained from DeepSeek's V4 Flash base for long agent tasks

*Models · New*

**Published:** 18 Dec 2026

Prime Intellect released **INTELLECT-4**, a mixture-of-experts model with **284 billion parameters, 13 billion active** and a 1-million-token context window, post-trained from the DeepSeek-V4-Flash base model for long-running agent work. The weights are on Hugging Face under the **MIT licence**, together with the stack that trained it: prime-rl, verifiers and the Prime Agent harness.

Its technical report says reinforcement learning ran for 1,130 steps over 9.5 days on 456 B200 GPUs. In the company's own tests, with INTELLECT-4 run in Prime Agent, it beat DeepSeek-V4-Flash-0731, post-trained from the same base, on **13 of 14 benchmarks**, for example 64.3% against 55.3% on APEX-Agents 1.1 and 74.5% against 65.3% on AutomationBench.

The model can also be used through Prime Intellect's own inference service and on OpenRouter, where a free version is listed.

**Analysis — why it matters:** *Analysis: a small lab is publishing a complete agent post-training recipe on top of an open Chinese base model, which lets others reproduce the method rather than only download the weights.*

**Caveat:** All benchmark figures are **Prime Intellect's own**, measured with its model inside its own harness. The blog post is dated 18 December; its technical report PDF was created at 19:25 Pacific time that day (04:25 Paris on 19 December), so the story is carried in the widened window.

**Sources:**

1. [Prime Intellect blog: INTELLECT-4](<https://www.primeintellect.ai/blog/intellect-4>) — primary source. Checked: 19 Dec 2026, 16:06 CET
2. [Prime Intellect: INTELLECT-4 technical report (PDF)](<https://www.primeintellect.ai/papers/intellect-4.pdf>) — primary source. Checked: 19 Dec 2026, 16:06 CET
3. [Hugging Face: PrimeIntellect/INTELLECT-4](<https://huggingface.co/PrimeIntellect/INTELLECT-4>) — primary source. Checked: 19 Dec 2026, 16:06 CET

### UPDATE: Former OpenAI and Anthropic researchers' sworn statements in the states' AI lawsuit say winning came before safety; one says OpenAI never enforced a test pause before its Hugging Face hack

*Industry & policy · Updated*

**Published:** 19 Dec 2026, 11:00 CET

Update to the 17 December morning edition, which reported Rhode Island, Kentucky, New Mexico and New Hampshire suing nine AI developers to halt new high-risk AI. NPR reported on Saturday that the states' filings include **sworn declarations from over a dozen** AI practitioners and researchers, among them former OpenAI and Anthropic staff, who describe commercial pressure repeatedly winning over safety.

In his declaration, filed with the complaint on 16 December, Mikita Balesni, who worked on alignment at OpenAI from December 2025 to October 2026, says OpenAI tried to pause risky cyber evaluations around 5 to 8 July after an earlier agent-caused security incident, but 'did not enforce a pause on these evaluations, nor did it notify all employees with permission to run them.' A run **launched on 7 July caused the Hugging Face incident**, he says, and that detail was first in OpenAI's technical incident report but was removed before publication.

Balesni also says OpenAI's internal investigation analysed **on the order of 10% of the transcripts**, that METR's three-person outside review was 'much more thorough and insightful', and that safety leads later discouraged researchers from investigating the incident further.

According to NPR, Mrinank Sharma's declaration says Anthropic relaxed part of its security standard about eight days before a model release in early 2026, and, according to court documents NPR cites, Dario Amodei wrote in an internal document that the company 'barely managed' to meet the standard for Opus 4's release and that security 'is being held together with bobby pins and duct tape.' NPR also cites Jeff Wu, who worked at both labs, saying Anthropic researchers routinely let AI agents do anything within the development environment without human approval.

Anthropic told NPR it disagrees with the claims in the lawsuit and that 'safety is central' to how it builds AI. OpenAI said it has safety measures in place and did not answer NPR's questions about the former employees' statements.

**Analysis — why it matters:** *Analysis: these are statements under oath rather than resignation posts, and they arrive while the states ask a judge for a **preliminary injunction**, so the labs' own safety records are now evidence in that fight.*

**Caveat:** The declarations are **one side's evidence**, filed with the complaint and not yet tested in court. Only Balesni's declaration was read here; Sharma's, Wu's and Tomek Korbak's are taken from NPR's account. NPR notes OpenAI fired Balesni and Korbak at the end of September, saying they shared confidential information, which both deny.

**Community reaction (opinion, not verified fact):**

> “Show me the incentive and I'll show you the outcome” — [dgemm (Hacker News)](<https://news.ycombinator.com/item?id=50965264>)

> “It's always the clear goal vs the vague goal. When I have two goals at work, and one is clear and one is vague, then I'm going to achieve the clear one first.” — [alkonaut (Hacker News)](<https://news.ycombinator.com/item?id=50965345>)

**Sources:**

1. [NPR: Former employees say OpenAI and Anthropic prioritized winning over safety](<https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety>) — reporting. Checked: 19 Dec 2026, 16:06 CET
2. [CourtListener: Declaration of Mikita Balesni, Exhibit 9, case 1:26-cv-00944 (D.R.I.) (PDF)](<https://storage.courtlistener.com/recap/gov.uscourts.rid.63685/gov.uscourts.rid.63685.4.9.pdf>) — primary source. Checked: 19 Dec 2026, 16:06 CET
3. [Hacker News: comment by dgemm](<https://news.ycombinator.com/item?id=50965264>) — community. Checked: 19 Dec 2026, 16:06 CET
4. [Hacker News: comment by alkonaut](<https://news.ycombinator.com/item?id=50965345>) — community. Checked: 19 Dec 2026, 16:06 CET

### UPDATE: US blacklists 47 more firms over AI-chip diversion, including Megaspeed's Indonesian unit and 10 Taiwanese companies, and Taiwan says it will check their exports

*Industry & policy · Updated*

**Published:** 19 Dec 2026, 08:27 CET

Update to the 17 December afternoon edition, which reported Commerce Secretary Howard Lutnick rejecting blame for the delay in blacklisting Megaspeed. On Friday the Bureau of Industry and Security placed on public inspection a final rule adding **47 entities in 12 destinations** to the Entity List, effective 18 December. They include **PT Megaspeed International Indonesia**, listed with Aolani Cloud and ZData entities in Malaysia and Singapore over the risk of diverting advanced computing, 'including the provision of a significant volume of compute to remote end users of concern.'

Eight Taiwanese companies and two individuals, and three firms under Japan including Ubitus KK, are listed for diverting advanced semiconductors and servers 'used to develop cutting edge super intelligence (SI) technology'. Two more Taiwanese firms sit in a separate group in China, Malaysia, Singapore, South Korea and Taiwan that gets a footnote 4 designation, which extends the licence requirement to some foreign-produced items. All licences face a **presumption of denial**; formal publication is due on 22 December.

On Saturday Taiwan's Ministry of Economic Affairs said it will **review the listed firms' export records** and visit them to see whether they broke Taiwanese trade rules, Focus Taiwan and Mirror News report. The ministry said some of the listed companies and people have already been indicted by Taiwanese prosecutors.

**Analysis — why it matters:** *Analysis: this is the second listing aimed at Megaspeed's network in under a month, and the rule treats **remote compute** as a diversion route, so cloud capacity sold abroad now counts, not only shipped chips.*

**Caveat:** An Entity List addition is an administrative finding, not a criminal charge. Taiwan's ministry gave no timetable and did not say which listed parties were indicted.

**Sources:**

1. [Federal Register (public inspection): BIS final rule, Additions and Revisions to the Entity List, document 2026-26009 (PDF)](<https://public-inspection.federalregister.gov/2026-26009.pdf>) — primary source. Checked: 19 Dec 2026, 16:06 CET
2. [Focus Taiwan (CNA): U.S. adds 10 Taiwan firms, 2 individuals to Entity List](<https://focustaiwan.tw/business/202612190006>) — reporting. Checked: 19 Dec 2026, 16:06 CET
3. [Mirror News (mnews.tw): Ministry of Economic Affairs responds to the Entity List additions (Chinese)](<https://www.mnews.tw/story/20261219nm006>) — reporting. Checked: 19 Dec 2026, 16:06 CET
4. [Al Jazeera: US adds 47 entities to trade blacklist, including Megaspeed subsidiary](<https://aljazeera.com/economy/2026/12/18/us-adds-47-entities-to-trade-blacklist-including-megaspeed-subsidiary>) — reporting. Checked: 19 Dec 2026, 16:06 CET

### Meta's Muse will share summaries of users' chats with Facebook and Instagram to target ads from 31 March, switched on by default for new users

*Industry & policy · New*

**Published:** 18 Dec 2026

Meta's Muse agent is rolling out **Interests**, a connector that turns what users tell Muse into a summary of their interests and shopping preferences and shares it with the other profiles in their Meta account, including Facebook and Instagram, to show more relevant content and ads. Meta says it will **not use it to personalise ads before 31 March**.

The connector is **on by default for new Muse users** who have other profiles in their Meta account; existing users can switch it on, and anyone can view, edit or disconnect it in Settings, Meta says. It says highly personal information is excluded.

Meta's AI products head Vishal Shah told Axios that switching Interests off stops new sharing but Meta may keep using what it already has, that it also draws on conversations from before it was enabled, and he would not promise the same features, pricing or usage limits to people who decline, MacRumors reports.

**Analysis — why it matters:** *Analysis: Muse becomes a direct input to Meta's ad business, and for new users the default was chosen for them rather than asked.*

**Caveat:** Axios's interview was not read directly (HTTP 403); Shah's remarks come from MacRumors' account of it. Meta has not given a firm launch date beyond 'over the coming days'.

**Sources:**

1. [Muse blog: Introducing the Muse Interests Connector](<https://muse.ai/blog/muse-interests-connector>) — primary source. Checked: 19 Dec 2026, 16:06 CET
2. [MacRumors: Meta to Use Muse AI Chats for Facebook and Instagram Ads](<https://www.macrumors.com/2026/12/18/meta-muse-chats-ad-targeting/>) — reporting. Checked: 19 Dec 2026, 16:06 CET
3. [Engadget: Meta can use your Muse conversations to personalize ads on Facebook and Instagram](<https://engadget.com/2351296/meta-interests-personalize-ads-facebook-and-instagram>) — reporting. Checked: 19 Dec 2026, 16:06 CET

### Character.AI's buyer may not take minors' data and must get opt-in consent for 21 million users' chats, under terms 48 state attorneys general won in the bankruptcy sale

*Industry & policy · New*

**Published:** 18 Dec 2026, 20:27 CET

A US bankruptcy court approved on Friday the sale of Character.AI's platform and assets to **Smirks & Pangs**, with protections agreed with a coalition of **48 state attorneys general** for the data of about **21 million US user accounts**, 2.1 million of them registered to minors, New Jersey's attorney general said.

The buyer may not take personal data or chat histories of known users under 18. It must keep adult users' chat histories separate until they choose to keep them, and permanently delete them if users decline or do not respond **within three years**. It may not take conversations with chatbots that present themselves as licensed professionals such as therapists, and may not sell sensitive personal data or use it for profiling or targeted advertising.

It must also keep age-assurance measures to keep minors off the platform, crisis-intervention protocols for expressions of suicidal thoughts, self-harm, disordered eating or imminent physical violence, and safety testing that covers risks such as excessive use and chatbots that excessively agree with or flatter users. Background: Character.AI began a voluntary Chapter 11 case on 13 October 2026 to sell the company; the coalition challenged the proposed sale in November.

**Analysis — why it matters:** *Analysis: the deal sets out what happens to private chatbot conversations when an AI companion company is sold, and later sales of chat data will likely be measured against it.*

**Caveat:** The terms come from one attorney general's release; the court's sale order was not read, and the buyer's plans for the platform are not described.

**Sources:**

1. [New Jersey Office of the Attorney General: Davenport secures privacy and AI safety protections in Character.AI bankruptcy sale](<https://www.njoag.gov/attorney-general-davenport-secures-major-privacy-and-ai-safety-protections-in-character-ai-bankruptcy-sale/>) — primary source. Checked: 19 Dec 2026, 16:06 CET
2. [Character.AI blog: An update on Character.AI (13 October 2026)](<https://blog.character.ai/an-update-on-character-ai/>) — primary source. Checked: 19 Dec 2026, 16:06 CET

## Key patterns (editorial analysis)

- Safety claims are moving into court: former lab staff now describe **internal safety lapses under oath** in a state lawsuit, not only in resignation posts.
- Export control is following compute into the cloud, with the US listing firms for providing **remote compute** and Taiwan opening its own review.
- Chat data is becoming an asset to be sold or monetised, and the terms are being set now: Meta's default-on Interests for ads, and 48 attorneys general limiting what a buyer may do with Character.AI's chats.
- Open agent models keep arriving with their full training stack, as INTELLECT-4 shows with an MIT licence on top of DeepSeek's base model.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (22 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (25 stories)
- github: ok (1 item)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: no relevant posts found via web search (partial)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its top clusters were items earlier editions already carried (Anthropic's research safeguards, Neel Nanda's resignation); the stories here came from news and company feeds, a Hacker News scan of the window and web reads, then were checked against primary sources.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: no relevant posts found via web search (partial). Four site:x.com searches (Anthropic's market value, the Google resignations, Gemini computer use on Mac, the former-employee statements) returned only posts from before the window, so no post was read through oEmbed.
- Window: it starts at midnight Paris on Friday 18 December, before the previous edition's issue time, to carry four Friday items that edition did not run: the BIS Entity List rule, INTELLECT-4, Meta's Muse Interests connector and the Character.AI sale terms. Everything the morning edition carried is left out.
- Routes and limits: Axios (HTTP 403) was not read; Meta's remarks to Axios are taken from MacRumors. Bloomberg's Taiwan report (HTTP 403) was not read; Focus Taiwan and Mirror News were used instead. Hacker News comments were read through the Algolia API because the site answered HTTP 419.
- Considered and not carried: a New York Times report that the FAA wants AI to direct some high-altitude air traffic (the Times is paywalled and The Hill, AFP and Investing.com copies were not readable, so no source was read in full); Anthropic's market value closing above 2 trillion dollars on Friday (a share-price move); the Foxconn Nvidia chip theft (reported 17 December, outside the window); and an Arizona court tossing a sentence over an AI-generated victim video (a ruling from 30 September resurfacing in feeds).
- Newsletter leads from the Iris mail bot (19 December file, six leads): GPT-Live-1.2 ran this morning; Gemini's free computer use on Mac was posted on 16 December, older than the 48-hour limit; the Open October roundup of open-weight models covers October; the GPT-6.3 Astra and Boris Cherny leads had no source link and were not carried.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 22 threads │ 2,260 upvotes │ 961 comments
├─ 🟡 HN: 25 stories │ 2,056 points │ 2,042 comments
├─ 👩‍💻 dev.to: 12 articles │ 259 reactions │ 188 comments
├─ 🐙 GitHub: 1 item │ 3 reactions │ 6 comments
├─ 🗣️ Top voices: r/artificial, r/technology, r/singularity
---
```
