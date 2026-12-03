# The AI Gazette — Afternoon edition, Thursday 3 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-03-afternoon
- Issued: 3 Dec 2026, 16:07 CET (Paris)
- Reporting window: 3 Dec 2026, 05:15 CET to 3 Dec 2026, 16:06 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-03-morning
- Price: Complimentary

## Editor's note

Seven stories since this morning's edition, and no new frontier model. The lead is an update on Nvidia: Jensen Huang's **first public Senate hearing** opened at 16:00 Paris time, hours after CNBC reported that Nvidia chips trained the image-analysis AI of a Chinese satellite network, one of whose satellites Iran used to watch US bases. Sweden's grid operator **pauses new grid connections of 50 MW or more** until mid-2027 because of data-centre demand, Google DeepMind posts a claimed proof of a 1984 number-theory conjecture produced with Gemini 4 agents, Cloudflare brings its post-quantum deadline forward to 2027, Anthropic plans an applied AI lab in India, and two startups, Majestic Labs and Pangram, report orders and funding. The window was widened by 38 minutes, to 05:15 Paris time, to carry DeepMind's papers, posted at 05:18 and not carried by the morning edition.

## The News

### Google DeepMind posts a 191-page claimed proof of a 1984 number-theory prediction, produced by Gemini 4 agents steered by mathematician Carlo Pagano

*Research · New*

**Published:** 3 Dec 2026, 05:18 CET

Google DeepMind added two preprints to its public 'superhuman' repository on GitHub at 05:18 Paris time, just before this morning's edition was issued and not carried by it. The first, **191 pages** long and signed by Carlo Pagano of Google DeepMind and Concordia University, states in its abstract that 'the average size of the 5-torsion subgroup of the class group of an imaginary quadratic field equals 2 as predicted by Cohen and Lenstra', a 1984 conjecture.

The second paper claims that the second moment of the 3-torsion in class groups of quadratic fields is bounded, which implies that 3 divides the class number of a positive proportion of both real and imaginary quadratic fields, according to the repository.

The repository says both papers were obtained by DeepMind's **Cogentic multi-agent harness running an internal version of Gemini 4**, steered by Pagano, who also used a second DeepMind system, Aletheia 2. It says the main theorems were formalized in Lean 4 with no custom axioms, and that the Lean code 'will be added here shortly'.

**Analysis — why it matters:** *Analysis: if it holds, this settles a case of a central question in arithmetic statistics that specialists had come to see as very hard, and it is another sign that AI labs are aiming their agents at open mathematics rather than benchmarks.*

**Caveat:** These are **preprints, not peer reviewed**, and the Lean 4 formalization had not been published when this edition went to press, so no one outside DeepMind can yet check it. The claims about how the proofs were obtained are DeepMind's own.

**Sources:**

1. [GitHub, google-deepmind/superhuman: Cohen-Lenstra heuristics](<https://github.com/google-deepmind/superhuman/tree/main/cohen_lenstra>) — primary source. Checked: 3 Dec 2026, 16:04 CET
2. [Carlo Pagano: The average 5-torsion in class groups of imaginary quadratic fields (PDF)](<https://raw.githubusercontent.com/google-deepmind/superhuman/main/cohen_lenstra/average_5_torsion.pdf>) — primary source. Checked: 3 Dec 2026, 16:04 CET

### UPDATE: Huang faces senators in public as CNBC reports 16 Nvidia A800 chips trained the AI of the Chinese satellite network Iran drew on to watch US bases

*Industry & policy · Updated*

**Published:** 3 Dec 2026, 16:00 CET

Update to yesterday morning's edition, which reported Jensen Huang's closed-door House interview and the Commerce Secretary's withdrawal from a Senate hearing. The new developments: Huang's **first public hearing**, before the Senate Banking Committee, opened at 10:00 in Washington (16:00 Paris time), and CNBC published an exclusive linking Nvidia chips to Iran's targeting of US forces.

CNBC reported, from documents supplied by the private intelligence firm Tesari, that Chang Guang Satellite Technology, which runs China's Jilin-1 satellite network, trained its image-analysis model CGEarthEye on **16 Nvidia A800 chips**, as its researchers wrote in a 2025 arXiv paper. The State Department sanctioned Chang Guang in May for imagery that it says enabled Iranian strikes on US forces; the Financial Times reported in April that Iran's Revolutionary Guard bought a Jilin-1 satellite, TEE-01B. Nvidia told CNBC the A800 is a four-generation-old chip it has not sold since 2023, delivered to Chinese customers in compliance with export rules; CNBC says it is not clear when the chips were bought.

In his written statement to the committee, Huang says Nvidia has created the roles of **Chief Compliance Officer and Vice President of Global Intelligence**, that its board has set up a National Security and Export Control Oversight Committee, and that he is elevating the Chief Security Officer to report to him. He says he 'did not believe Megaspeed was diverting chips to China', wants to 'get to the bottom of this', and 'did not see clearly enough, until recently, NVIDIA's place in geopolitics'.

Chairman Tim Scott opened by telling Huang that 'our national security was jeopardized' and that he could be 'part of the clean-up crew or the cover-up crew', according to the text of his opening statement published by Yahoo Finance. Commerce Secretary Howard Lutnick, who had pulled out of a Senate appearance, said on Wednesday evening he would testify publicly on 17 December.

**Analysis — why it matters:** *Analysis: the hearing moves the Nvidia affair from closed rooms to the public record, and the CNBC report gives lawmakers a concrete case of export-controlled chips ending up in a military supply chain, which is the question at the centre of the export-control debate.*

**Caveat:** The satellite link rests on documents **reviewed by CNBC and supplied by Tesari**, a private firm; Chang Guang and its cloud provider did not respond to CNBC, and China's foreign ministry called the FT's satellite report untrue. The hearing was still under way when this edition went to press, so the senators' questions and Huang's answers are not covered here. The committee's PDF answered HTTP 403 to plain requests and was read through the host's web-extraction tool.

**Sources:**

1. [CNBC: Nvidia's chips helped train a Chinese satellite's AI. Then Iran used it to attack the U.S.](<https://www.cnbc.com/2026/12/03/nvidia-china-iran-satellite-attack.html>) — reporting. Checked: 3 Dec 2026, 16:04 CET
2. [Senate Banking Committee: Statement of Jensen Huang, 3 December 2026 (PDF)](<https://www.banking.senate.gov/imo/media/doc/huang_testimony_12-3-26.pdf>) — primary source. Checked: 3 Dec 2026, 16:04 CET
3. [Yahoo Finance: Nvidia CEO testimony live, with Senator Scott's opening statement](<https://finance.yahoo.com/news/live/nvidia-ceo-testimony-live-jensen-huang-appears-before-senate-banking-committee-120000965.html>) — reporting. Checked: 3 Dec 2026, 16:04 CET
4. [arXiv: CGEarthEye, a remote sensing vision foundation model based on the Jilin-1 satellite constellation](<https://arxiv.org/abs/2507.00356>) — primary source. Checked: 3 Dec 2026, 16:04 CET

### Sweden's grid operator stops approving new 50 MW-plus connections until mid-2027 as data-centre requests outrun supply

*Industry & policy · New*

**Published:** 3 Dec 2026, 13:00 CET

Svenska kraftnät, Sweden's transmission grid operator, said on Thursday that it will give **no new connection decisions until 30 June 2027** for customers drawing 50 MW or more, nor approve significant changes to connection agreements already offered. It names the sharp rise in demand from large data centres, among other power-hungry businesses, as the reason.

The operator estimates that requests worth about **2,750 MW** are directly affected and that about 6,900 MW more could be during the pause. It has already allocated 7,150 MW for new or expanded use to be connected by 2035, close to 30 per cent of Sweden's peak demand of about 25,000 MW, and its queue holds requests for a further 26,700 MW. Signed agreements, reserved capacity and places in the queue are not affected.

Applicants that bring new power generation matching their consumption in the same area have very good prospects of a connection, the operator says, and its main study during the pause is whether to require such investment from large new users. Director General Maja Lundbäck told Swedish Radio that letting in more and more large users risks higher prices for households and companies, SVT reported.

**Analysis — why it matters:** *Analysis: the Nordics have been a favoured site for AI data centres because of cheap clean power; a national pause on large connections, with a hint that new users may have to bring their own generation, changes the terms for every project in the queue.*

**Caveat:** This is a **temporary decision by the grid operator**, not a law; it says it may review the period depending on its findings. Figures are the operator's own estimates.

**Sources:**

1. [Svenska kraftnät: Decisions on new large grid connections paused (in Swedish)](<https://www.svk.se/press-och-nyheter/nyheter/allmanna-nyheter/2026/besked-om-nya-stora-elanslutningar-pausas-for-att-varna-elforsorjningen/>) — primary source. Checked: 3 Dec 2026, 16:04 CET
2. [SVT Nyheter: New grid connections paused, 'risk of higher prices' (in Swedish)](<https://www.svt.se/nyheter/inrikes/nya-elanslutningar-pausas-risk-for-hogre-priser>) — reporting. Checked: 3 Dec 2026, 16:04 CET

### UPDATE: Cloudflare brings its fully post-quantum deadline forward two years to 2027, citing AI-accelerated research

*Industry & policy · Updated*

**Published:** 3 Dec 2026, 13:13 CET

Update to this morning's edition, which reported the NSA's advice to move immediately to post-quantum encryption and the joint statement from eight companies, Cloudflare among them. The new development: Cloudflare says it will make **all its products and internal infrastructure fully post-quantum by the end of 2027**, instead of the 2029 target it announced last year.

Cloudflare writes that 'AI-accelerated research' gave it a second reason to move, after quantum computers, and that its own analysis and the US government's joint statement led it to bring the date forward. Its timeline: key internal systems such as its certificate authority by the end of 2026, **post-quantum MTC certificates** ready in the first quarter of 2027, post-quantum tokens and authenticated TLS and SSH by mid-2027, then everything else, including a requirement that critical vendors use post-quantum cryptography.

The company says 73 per cent of browser connections to its network already use post-quantum encryption, but still rely on classical certificates for authentication, which is the part it is now speeding up. It says its post-quantum certificates will be free.

**Analysis — why it matters:** *Analysis: Cloudflare sits in front of a large share of web traffic, so its timeline sets a practical pace for sites that rely on it, and it is the first big infrastructure firm in this story to put a dated plan behind the joint statement.*

**Caveat:** Cloudflare does not say what the AI-related discoveries are; like the government statement, it gives no detail of any attack. The milestones are the company's plan, not completed work.

**Community reaction (opinion, not verified fact):**

> “If Cloudflare issues all of your certs, proxies all of your traffic, controls your DNS and domain registrations… Then they are the biggest threat to your security.” — [synack on Hacker News](<https://news.ycombinator.com/item?id=50744676>)

> “That seems... wildly unambitious? I'd expect the target to be Q1'27.” — [Destiner on Hacker News](<https://news.ycombinator.com/item?id=50744729>)

**Sources:**

1. [Cloudflare: Cloudflare will be fully post-quantum in 2027](<https://blog.cloudflare.com/project-quantum-leap/>) — primary source. Checked: 3 Dec 2026, 16:04 CET
2. [Hacker News discussion of Cloudflare's post](<https://news.ycombinator.com/item?id=50744609>) — community. Checked: 3 Dec 2026, 16:04 CET

### Anthropic plans an applied AI lab in India for early 2027 to work with government agencies on citizen services, health and farming

*Industry & policy · New*

**Published:** 3 Dec 2026

Anthropic said on Thursday it will set up an applied frontier AI lab in India, expected to be **operational in early 2027**, with a small team of local engineers working with central and state government agencies, research institutions and non-profits, the Hindustan Times and BusinessLine reported. The lab will apply Anthropic's existing models to problems those institutions have chosen, not build new models.

Mariano-Florentino (Tino) Cuéllar, Anthropic's chief global affairs officer, announced it during a three-day visit to Bengaluru and New Delhi. He told reporters that early projects could include government portals such as property-tax payment, followed by health care and skilling. Anthropic says it already works with India's National e-Governance Division on citizen services and with **CERT-In**, the national cyber emergency team, on AI-driven defence; it calls India the second-largest market for Claude.ai after the US.

**Analysis — why it matters:** *Analysis: frontier labs are competing for government partnerships in large markets; this one is framed as public-benefit work, but it also deepens Anthropic's ties to Indian agencies in its second-largest consumer market.*

**Caveat:** Anthropic's own announcement could not be found on its newsroom from here; the details come from Indian and European reporting of the company's statement and Cuéllar's remarks. No budget or headcount was given.

**Sources:**

1. [Hindustan Times: Anthropic to set up India lab to apply AI to citizen services, scientific research](<https://www.hindustantimes.com/india-news/anthropic-to-set-up-india-lab-to-apply-ai-to-citizen-services-scientific-research-101796304431355.html>) — reporting. Checked: 3 Dec 2026, 16:04 CET
2. [BusinessLine: Anthropic to start applied frontier AI lab in India, to be operational in early 2027](<https://www.thehindubusinessline.com/news/anthropic-to-start-applied-frontier-ai-lab-in-india-to-be-operational-in-early-2027/article71772792.ece>) — reporting. Checked: 3 Dec 2026, 16:04 CET
3. [The Next Web: Anthropic plans applied AI lab in India for public services by 2027](<https://thenextweb.com/news/anthropic-india-applied-ai-lab-2027>) — reporting. Checked: 3 Dec 2026, 16:04 CET

### Chip startup Majestic Labs says it has $600 million of orders for Prometheus, a memory-heavy AI server it pitches against Nvidia for agents

*Industry & policy · New*

**Published:** 3 Dec 2026

Majestic Labs, a three-year-old startup founded by former Google and Meta chip engineers, said on Thursday that its order backlog for Prometheus, the AI server it unveiled in April, has reached **$600 million** in six months, Globes and Calcalist reported. The buyers are AI infrastructure operators and model labs; the company did not name them. Its chief executive, Ofer Shacham, told Calcalist the deliveries are due in 2027 and 2028, with the first racks reaching customers in early 2027.

The company bets that AI agents, which keep long contexts open for hours or weeks, make memory the bottleneck. It says a Prometheus server carries up to **256 TB of memory** and, in a new analysis, that it can serve up to 23 times as many agents per dollar as an Nvidia GB300 NVL72 system.

**Analysis — why it matters:** *Analysis: orders, not just funding, are the test for Nvidia challengers; a backlog of this size suggests buyers are willing to try alternative designs for agent workloads, though nothing has shipped yet.*

**Caveat:** The order figure and the **23-times claim are the company's own**; the comparison comes from Majestic's performance model, not measurements on shipping hardware, and the servers have not yet been delivered.

**Sources:**

1. [Globes: Nvidia rival Majestic Labs reports $600m orders for AI server](<https://en.globes.co.il/en/article-nvidia-rival-majestic-labs-reports-600m-orders-for-ai-server-1001566196>) — reporting. Checked: 3 Dec 2026, 16:04 CET
2. [Calcalist (Ctech): Majestic Labs secures $600 million in orders in six months](<https://www.calcalistech.com/ctechnews/article/thnk4pzhi>) — reporting. Checked: 3 Dec 2026, 16:04 CET
3. [Unite.AI: Majestic Labs books orders for memory-first Prometheus AI server](<https://www.unite.ai/majestic-labs-books-orders-for-memory-first-prometheus-ai-server/>) — reporting. Checked: 3 Dec 2026, 16:04 CET

### AI-text detector Pangram raises $50 million led by Andreessen Horowitz and widens detection to images and video

*Industry & policy · New*

**Published:** 3 Dec 2026

Pangram, a Brooklyn startup that detects AI-written text, said on Thursday it has raised a **$50 million Series A at a $250 million valuation**, led by Andreessen Horowitz with Menlo Ventures, Haystack, ScOp, Script Capital and Cadenza. Its chief executive, Max Spero, wrote that the money will push AI detection for 'text, images, and now video'.

Pangram says its text detector has a false-positive rate of about **1 in 10,000** on documents of at least 50 words in its own tests, and that it works less reliably on short passages, code, translations and formatted text such as poetry, Securities.io reported from the company's published figures.

**Analysis — why it matters:** *Analysis: investors are betting that schools, publishers and platforms will pay to sort human from machine writing, even as the reliability of such detectors, especially when used to punish people, remains disputed.*

**Caveat:** The accuracy figures are Pangram's own evaluations, not independent tests.

**Sources:**

1. [Pangram: Series A announcement](<https://www.pangram.com/blog/series-a>) — primary source. Checked: 3 Dec 2026, 16:04 CET
2. [Securities.io: Pangram raises $50 million Series A at $250 million valuation](<https://www.securities.io/pangram-raises-50-million-series-a-at-250-million-valuation/>) — reporting. Checked: 3 Dec 2026, 16:04 CET

## Key patterns (editorial analysis)

- Export controls now have a concrete case to point to: CNBC's report ties **export-controlled Nvidia chips** to the satellite network behind Iran's watch on US bases, on the day Huang testified in public.
- Power, not chips, is becoming the constraint in Europe: Sweden will **stop approving large grid connections** until mid-2027 unless new users bring their own generation.
- AI labs are pointing agents at hard open problems: DeepMind claims a proof of a **1984 conjecture**, while Cloudflare cites AI-accelerated research as its reason to finish its post-quantum move by 2027.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (19 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (37 stories)
- github: ok (3 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: not searched (no consent-free source configured)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) in about 90 seconds with evidence from Reddit, Hacker News, dev.to and GitHub. Its top clusters were community discussion (an AI kill-chain explainer from July, AI illustrations, objections to AI, Iran's threats against data centres, Amazon's Ergo, Senator Sanders), none of them a new verified development in this window. The stories were found through a Hacker News scan of the window, Google News RSS queries, publisher feeds, post-engine web supplements and the source pages. Item counts are not counts of verified developments.
- Window: from 05:15 Paris time on 3 December, widened by 38 minutes before the previous edition's issue time (05:52) to carry Google DeepMind's papers, posted at 05:18 and not carried by that edition, to 16:06.
- Polymarket not used: blocked in France (ANJ). X not searched. YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial. Some Google News queries and VentureBeat's feed answered HTTP 429. Missing coverage does not mean nobody discussed these stories.
- Read through other routes: the Senate Banking Committee's copy of Huang's statement (HTTP 403 to plain requests, and every fetch\_source.py route failed) through the host's web-extraction tool; DeepMind's paper through GitHub's raw file host after the GitHub page answered HTTP 429.
- Not read: Anthropic's own announcement of the India lab (not found on its newsroom), Bloomberg's reports on Majestic Labs and Pangram and on Meta's talks to rent Google TPUs through Crux AI (paywalled), and Politico's live coverage (HTTP 403). The Senate hearing was still in progress at press time.
- Newsletter leads from the Iris mail bot: today's file was read; of its four leads, two (the NSA's encryption guidance and OpenAI's Grok Build deal) were carried by the morning edition, one (counterfeit Claude Code skills carrying malware) came without a source link and was not verified for this edition, and one (Warren Buffett's death) is not AI news.
- Considered and not carried: Microsoft AI chief Mustafa Suleyman's criticism of Anthropic's model-welfare work (from a podcast released on 30 November), Snowflake's multi-billion-dollar Azure commitment (2 December, before this window), Microsoft's standalone Copilot plan (1 December), and the joint AI projects of eight European companies announced in Paris on 2 December.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 19 threads │ 792 upvotes │ 4,401 comments
├─ 🟡 HN: 37 stories │ 3,526 points │ 2,364 comments
├─ 👩‍💻 dev.to: 12 articles │ 116 reactions │ 29 comments
├─ 🐙 GitHub: 3 items │ 9 reactions │ 22 comments
├─ 🗣️ Top voices: r/artificial, r/technology, r/singularity
```
