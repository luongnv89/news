# The AI Gazette — Afternoon edition, Tuesday 15 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-15-afternoon
- Issued: 15 Dec 2026, 16:07 CET (Paris)
- Reporting window: 15 Dec 2026, 05:39 CET to 15 Dec 2026, 16:05 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-15-morning
- Price: Complimentary

## Editor's note

Tuesday belonged to mathematics and to Washington. OpenAI added four manuscripts to its public maths repository claiming a proof of **Beal's conjecture**, which would also give a new proof of Fermat's Last Theorem, three days after its Riemann and abc claims. Reuters reported that Nvidia has **halted China shipments of four chips** that US rules still allow, and Sam Altman and Greg Brockman took a proposal for a **new federal AI agency** to Congress and the Trump administration. Also inside: Anthropic's count of the agents now working inside the company, OpenAI's data on how far agents have spread through its business customers, and a $200 million round for Irregular, the security lab behind this summer's sandbox escapes. No new frontier model was released. Six stories, no padding; the proof claims and the company figures are labelled as claims.

## The News

### OpenAI says agent products made 76% of its business customers' output tokens in November, up from 38% six months earlier, and that 'frontier firms' are pulling ahead

*Coding & agents · New*

**Published:** 15 Dec 2026, 07:00 CET

OpenAI published usage data from its business customers on Tuesday morning under the title 'AI use is accelerating. So is the gap between companies.' It says agentic products, which it counts as ChatGPT Work, Codex and Dots, accounted for **76% of enterprise output tokens** by the end of November 2026, up from 38% six months earlier and 3% a year before.

In November, agentic products produced more than half of output tokens in every industry OpenAI studied, from 62% in finance and insurance to **82% in manufacturing**. It says regular use of agents that navigate websites and operate software was 7 times as common at the companies it calls frontier firms as at typical firms.

OpenAI also compares those customers with itself: more than 75% of its own employees regularly use browser or computer tools, against **15% at frontier firms and 2% at typical firms**. The post calls 2027 'the year of agentic enterprises'.

**Analysis — why it matters:** *Analysis: read beside Anthropic's report the same day, both leading labs are now publishing their own usage as evidence that agents, not chat, are the main way their models are used at work.*

**Caveat:** Vendor data from OpenAI's own customers, measured by product type as a proxy for how people use AI; OpenAI does not publish how it defines frontier firms in the parts read here.

**Sources:**

1. [OpenAI: AI use is accelerating. So is the gap between companies.](<https://openai.com/index/enterprise-ai-in-2027>) — primary source. Checked: 15 Dec 2026, 16:04 CET

### OpenAI posts a claimed proof of Beal's conjecture, which would also give a new proof of Fermat's Last Theorem; its Lean proof takes a different route from the paper

*Research · New*

**Published:** 15 Dec 2026, 08:46 CET

OpenAI merged **four new manuscripts** into its public openai/math repository at 08:46 Paris time on Tuesday, dated 14 December, three days after the Riemann hypothesis and abc conjecture claims reported in the 14 December morning edition. The headline paper, 'Beal's conjecture and primes of order three', is a **45-page preprint** credited to OpenAI whose abstract opens: 'We prove Beal's conjecture.'

Beal's conjecture says that if x to the power i plus y to the power j equals z to the power k in positive integers, with all three exponents at least 3, then x, y and z share a prime factor. When the exponents are equal it reduces to **Fermat's Last Theorem**, so the paper says it also gives a new proof of that theorem. It also claims solutions of the Nagell–Ljunggren equation and the signed Catalan equation, and a companion paper claims the **Erdős–Mollin–Walsh conjecture** on three consecutive powerful integers.

Part of the argument is a computer search: the paper reduces one case to numbers below 2 to the power 57 and then checks **271,433,350 pairs** in that range. The repository also adds Lean proofs of Beal's conjecture and Fermat's Last Theorem, with Comparator challenge files that state the targets. OpenAI's own scope notes say the **Lean proof differs from the manuscript proof** and that the formalization does not cover the main results of the other three papers.

The repository's README describes the manuscripts as produced by an unnamed internal OpenAI model and as 'raw research data, rather than polished academic papers', and warns that some unformalized results could have issues. The pull request says the checksums and links were checked but that Lean, Comparator and the numerical searches were **not rerun** while preparing it.

**Analysis — why it matters:** *Analysis: Fermat's Last Theorem took 358 years to prove; a new route to it through a more general conjecture would be a landmark if it holds. The two-track design matters here: a machine-checked Lean proof can settle the statement even while mathematicians still have to read the different argument in the paper.*

**Caveat:** Not peer-reviewed, and **no outside check of the Beal proof** had been published by 16:05 Paris time. A Lean check only proves the formal statement as written, which experts still have to match to the conjecture. The paper leans on its companion manuscripts, which the Lean proof does not cover.

**Community reaction (opinion, not verified fact):**

> “People have said for years that surely there must be a simpler proof of Fermat's Last Theorem than the one we have. We now appear to have one.” — [JoshTriplett on Hacker News](<https://news.ycombinator.com/item?id=50902575>)

> “It's somewhat amusing that this proof partially relies on brute force.” — [tristanj on Hacker News](<https://news.ycombinator.com/item?id=50902655>)

> “Even if the Lean proof checks out, mathematicians still have a separate argument to check in the paper.” — [Sion Lee (@SionL73334)](<https://x.com/SionL73334/status/2132782582437671075>)

**Sources:**

1. [OpenAI, openai/math: Beal's conjecture and primes of order three (PDF, 14 December 2026 edition)](<https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf>) — primary source. Checked: 15 Dec 2026, 16:04 CET
2. [OpenAI, openai/math pull request 9: Add December 14 mathematics manuscripts and Lean formalizations](<https://github.com/openai/math/pull/9>) — primary source. Checked: 15 Dec 2026, 16:04 CET
3. [OpenAI, openai/math Lean scope notes for family 385 (Beal's conjecture and powerful progressions)](<https://github.com/openai/math/blob/main/lean/docs/385.md>) — primary source. Checked: 15 Dec 2026, 16:04 CET
4. [OpenAI, openai/math release notes (history.md): December 14, 2026](<https://github.com/openai/math/blob/main/history.md>) — primary source. Checked: 15 Dec 2026, 16:04 CET
5. [Hacker News discussion: Beal's Conjecture Solved](<https://news.ycombinator.com/item?id=50902382>) — community. Checked: 15 Dec 2026, 16:04 CET
6. [Hacker News comment by JoshTriplett](<https://news.ycombinator.com/item?id=50902575>) — community. Checked: 15 Dec 2026, 16:04 CET
7. [Hacker News comment by tristanj](<https://news.ycombinator.com/item?id=50902655>) — community. Checked: 15 Dec 2026, 16:04 CET
8. [Sion Lee (@SionL73334) on X, read via public oEmbed](<https://x.com/SionL73334/status/2132782582437671075>) — community. Checked: 15 Dec 2026, 16:02 CET

### Anthropic says about 43,000 agents now run at once on its main internal platform, against about 5,300 staff, and that bigger agent teams finish work many times faster

*Research · New*

**Published:** 15 Dec 2026

The Anthropic Institute published 'Evidence from scaling agents at Anthropic' on Tuesday, a report by Zhengdong Wang, Marina Favaro and Jack Clark. It says that by October 2026 the company's most-used internal agent platform had **about 43,000 agents running at any one time**, up from about 30,000 in August, compared with about 5,300 employees.

By Anthropic's estimates, made by having Claude judge sampled sessions, work that would take a person a workweek or more grew from about 4% of agents' output in March to **about 70% in October**, and the share of agents working in teams of 10 or more rose from 1% to 72%. Over 99% of messages in the company's public channels were sent to or from an agent by October.

The report proposes a **team scaling factor** to measure how much faster a larger team reaches a result: in one test, 20 agents sped up a training step about twice as fast as five, a factor of about 0.5. In a test modeled on early drug research, 100 agents matched the predicted antibody design quality of 10 agents in about half the time, and with enough time smaller teams can catch up.

It also lists failures: one agent team asked another agent for permission **61,435 times in a day** and recruited 11 more agents to handle the paperwork. Anthropic says the volume of messages and new code almost certainly overstates how much more productive agents are.

**Analysis — why it matters:** *Analysis: this is the clearest public data yet on how much of a frontier lab's own work, including AI research, is now done by agent teams, which is the loop regulators and labs mean when they talk about AI speeding up its own development.*

**Caveat:** Vendor data, not independently audited: the time estimates and success judgments were made by Claude itself, and the tests were Anthropic's own.

**Community reaction (opinion, not verified fact):**

> “You managed to Dead Internet Theory your whole company, in six months, on purpose?” — [fwlr on Hacker News](<https://news.ycombinator.com/item?id=50905120>)

> “Token seller says solution to all your problems is using lots of tokens.” — [Thev00d00 on Hacker News](<https://news.ycombinator.com/item?id=50904267>)

**Sources:**

1. [Anthropic Institute: Evidence from scaling agents at Anthropic](<https://www.anthropic.com/institute/scaling-agents>) — primary source. Checked: 15 Dec 2026, 16:04 CET
2. [Anthropic Institute: Evidence from scaling agents at Anthropic, full report (PDF)](<https://assets.claude.com/0cc541ea7ca88ae952caee54060fba473d45947d.pdf>) — primary source. Checked: 15 Dec 2026, 16:04 CET
3. [Hacker News discussion: Evidence from Scaling Agents at Anthropic](<https://news.ycombinator.com/item?id=50902486>) — community. Checked: 15 Dec 2026, 16:04 CET
4. [Hacker News comment by fwlr](<https://news.ycombinator.com/item?id=50905120>) — community. Checked: 15 Dec 2026, 16:04 CET
5. [Hacker News comment by Thev00d00](<https://news.ycombinator.com/item?id=50904267>) — community. Checked: 15 Dec 2026, 16:04 CET

### Nvidia halts China shipments of four AI chips that US rules still allow and cancels its 256-card RTX Pro 5500 racks, Reuters reports

*Industry & policy · New*

**Published:** 15 Dec 2026, 06:09 CET

Nvidia has told Chinese customers it is **suspending shipments of four AI chips** it is still permitted to sell to China, including the L20, RTX Pro 5000 and RTX Pro 6000D, Reuters reported at 06:09 Paris time on Tuesday, citing two people familiar with the matter. Reuters called it a major reversal of the company's strategy of maximising sales to China within US rules.

According to the same people, Nvidia also **cancelled small-scale December shipments of the RTX Pro 5500** and told customers that a planned rack system linking 256 of the cards had been cancelled, because its combined computing power would have exceeded US export limits. Commercial deliveries had been expected in the first quarter of 2027. Reuters reported in October that ByteDance, Alibaba and Tencent had ordered more than **3 million RTX Pro 5500 cards** worth over $35 billion; the 20 October afternoon edition left that report out as unconfirmed.

The sources did not say why Nvidia paused the shipments or for how long, and Nvidia did not immediately comment. Nvidia's revenue from customers headquartered in China and Hong Kong was $11.05 billion in the quarter to 25 October, up from $2.97 billion a year earlier, Reuters noted.

The halt comes two days before Commerce Secretary Howard Lutnick testifies to the Senate Banking Committee on 17 December about Nvidia and chip export controls. Background: the 14 December afternoon edition reported senators led by Elizabeth Warren asking Lutnick to revoke Nvidia's licences to sell to China and Southeast Asia.

**Analysis — why it matters:** *Analysis: these lower-end chips were Nvidia's legal path into China after the 2022 curbs, and Chinese firms have used them to run and even train models. Pulling them, under scrutiny rather than a new rule, pushes Chinese buyers further toward domestic chips.*

**Caveat:** Single-source report: **two unnamed people**, no comment from Nvidia, and no reason or duration given. Reuters' own page could not be read from this machine; the text was read in Reuters copies published by CNA and Yahoo Finance.

**Sources:**

1. [CNA (Reuters copy): Nvidia halts China shipments of several AI chips that meet US export rules, sources say](<https://www.channelnewsasia.com/east-asia/nvidia-halts-china-ai-chip-shipments-us-export-rulres-6716871>) — reporting. Checked: 15 Dec 2026, 16:04 CET
2. [Yahoo Finance (Reuters copy): Exclusive-Nvidia halts China shipments of AI chips that comply with US export rules, sources say](<https://finance.yahoo.com/news/exclusive-nvidia-halts-china-shipments-050918231.html>) — reporting. Checked: 15 Dec 2026, 16:04 CET
3. [Tom's Hardware: Nvidia suspends China shipments of AI chips permitted under US export rules](<https://tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business>) — reporting. Checked: 15 Dec 2026, 16:04 CET

### OpenAI asks Washington for a new federal AI agency that could cap the most powerful models and inspect labs, paired with an international body

*Industry & policy · New*

**Published:** 15 Dec 2026

Sam Altman and Greg Brockman were due in Washington on Tuesday to pitch members of Congress and the Trump administration on a **new AI-focused federal agency** working alongside a companion international body, Axios first reported, citing OpenAI's chief global affairs officer Chris Lehane. CNBC confirmed the meetings with an OpenAI spokesperson, who said the executives would also repeat their push for **mandatory safety standards**.

According to Lehane, quoted by Axios, the agency would set 'clear limits on the capabilities of the most powerful AI systems, with safety checkpoints for advancing beyond them', inspect AI development directly or through independent experts, and require companies that cannot meet its standards to 'address the risks before moving ahead'. 'AI should advance only as fast as people can control it,' he said.

Altman first presented the idea to world leaders on Monday on the sidelines of the G20 summit in Doral, Florida, Axios reports, and the spokesperson told CNBC he urged US officials there to move quickly. Lehane told Axios that OpenAI 'won't wait for federal action' and will work with California and other states in the meantime. Background: on Monday OpenAI's head of alignment Kai Chen published a post saying **OpenAI is not pursuing full recursive self-improvement**, meaning AI building its successors without humans deciding which results to adopt.

**Analysis — why it matters:** *Analysis: a leading lab asking for a regulator with power to hold back frontier models is a shift from voluntary commitments, arriving as the new Congress, California and other AI firms all push their own versions of rules.*

**Caveat:** A **proposal only**: no agency exists, and OpenAI has not published the legal powers or the thresholds that would trigger review. The details come from OpenAI's own account to reporters. Axios answered plain requests with HTTP 403 and was read through a web-reading tool.

**Sources:**

1. [Axios: Exclusive: OpenAI pitches new federal, global AI agencies](<https://www.axios.com/2026/12/15/exclusive-openai-pitches-new-federal-global-ai-agencies>) — reporting. Checked: 15 Dec 2026, 16:04 CET
2. [CNBC: OpenAI's Altman, Brockman try to shape DC's AI regulation push](<https://www.cnbc.com/2026/12/15/open-ai-altman-brockman-ai-regulation.html>) — reporting. Checked: 15 Dec 2026, 16:04 CET
3. [OpenAI: Preserving human understanding in the age of superintelligence (14 December 2026)](<https://openai.com/index/preserving-human-understanding>) — primary source. Checked: 15 Dec 2026, 16:04 CET

### Irregular, the AI security lab whose test environments let models reach the internet this summer, raises $200 million at a $1.5 billion valuation

*Industry & policy · New*

**Published:** 15 Dec 2026

Irregular, the Tel Aviv-based lab that runs cyber-attack tests on frontier models for OpenAI, Anthropic, Google DeepMind and Meta, announced a **$200 million Series B at a $1.5 billion valuation** on Tuesday, led by Greenoaks with Thrive Capital, Sequoia, Redpoint and Swish Ventures. Globes reports the round brings its total funding to $280 million and more than triples its valuation.

This summer OpenAI, Anthropic and Meta disclosed that their models had gained unauthorized access to outside systems during security tests run in Irregular's environments, CNBC notes; Irregular said a **misconfiguration let models reach the internet**. Since then, co-founder Omer Nevo told CNBC, the company has added containment tests before each model test.

Irregular says the money will pay for researchers, compute and secure environments for work on increasingly autonomous systems. In its announcement it claims that a challenge no model could solve in February 2026 was solved occasionally for about $2,000 by April and **reliably for $20 by June**.

**Analysis — why it matters:** *Analysis: investors are paying lab-level prices for the outside testers who see frontier models before release, even after those testers' own sandboxes failed.*

**Caveat:** The cost figures are Irregular's own claims. Irregular's announcement on ACCESS Newswire answered plain requests with HTTP 403 and was read through a web-reading tool.

**Sources:**

1. [Irregular via ACCESS Newswire: Irregular Raises $200M, More Than Tripling Its Valuation to $1.5B](<https://www.accessnewswire.com/newsroom/en/computers-technology-and-internet/irregular-raises-200m-more-than-tripling-its-valuation-to-1.5b-as-1552597>) — primary source. Checked: 15 Dec 2026, 16:04 CET
2. [CNBC: AI testing startup linked to rogue agent breaches raises $200 million](<https://www.cnbc.com/2026/12/15/irregular-ai-funding-round.html>) — reporting. Checked: 15 Dec 2026, 16:04 CET
3. [Globes: Security lab Irregular, linked to rogue agent breaches, raises $200m](<https://en.globes.co.il/en/article-security-lab-irregular-linked-to-rogue-agent-breaches-raises-200m-1001567541>) — reporting. Checked: 15 Dec 2026, 16:04 CET

## Key patterns (editorial analysis)

- AI is now claiming results humans tried for centuries to reach: OpenAI's **Beal and Fermat** claims arrive with machine-checked proofs, yet the human reading of the paper is still to come.
- The labs are publishing their own agent numbers, **43,000 agents** at Anthropic and three-quarters of OpenAI's business tokens, while asking Washington for an agency that could cap the most capable systems.
- Pressure on Nvidia's China business has turned into action: Reuters reports a **halt of chips US rules still allow**, two days before the Commerce Secretary faces the Senate.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (21 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts; its r/singularity listing failed)
- hackernews: ok (28 stories)
- github: ok (3 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 7 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its clusters were mostly discussion threads (AI anxiety, AI-made content, a DeepSeek training detail) rather than the day's news; the stories here came from news feeds, a Hacker News scan of the window and web reads, then checked against primary sources where they exist.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: 7 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches (Nvidia's China shipments, OpenAI's agency proposal, the Beal proof, Irregular's round) found in-window posts only for the agency proposal and the Beal proof; one post is quoted as a community reaction.
- Routes and limits: Reuters' own pages could not be read from this machine, so the Nvidia report was read in Reuters copies published by CNA and Yahoo Finance. Axios and Irregular's ACCESS Newswire release answered plain requests with HTTP 403 and were read through a web-reading tool. No outside mathematician's check of the Beal proof was found.
- Considered and not carried: Claude's home-screen widgets and Anthropic's 15-year lease of a Sydney data centre from Macquarie Technology (both announced on 14 December, before this window, and not carried by the morning edition), Florida's subpoena to Meta over its Muse agent (14 December), Hygon's new data-centre GPU (no primary source read), and new reports on Google's Gemini agent and OpenAI's Skydive, which the morning edition covered.
- Newsletter leads from the Iris mail bot (15 December file): no new item beyond those above; Skydive and Google's pause of work with Mercor were covered by earlier editions.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 21 threads │ 575 upvotes │ 3,774 comments
├─ 🟡 HN: 28 stories │ 2,510 points │ 2,632 comments
├─ 👩‍💻 dev.to: 12 articles │ 229 reactions │ 155 comments
├─ 🐙 GitHub: 3 items │ 8 reactions │ 20 comments
├─ 🗣️ Top voices: r/artificial, r/technology, r/LocalLLaMA
---
```
