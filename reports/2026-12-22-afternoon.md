# The AI Gazette — Afternoon edition, Tuesday 22 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-22-afternoon
- Issued: 22 Dec 2026, 16:09 CET (Paris)
- Reporting window: 21 Dec 2026, 00:00 CET to 22 Dec 2026, 16:08 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-22-morning
- Price: Complimentary

## Editor's note

This afternoon brings no new frontier model. The lead is policy: the White House's AI task force issued a **19-page legal memo** saying existing federal laws already cover AI harms and telling agencies to enforce them. The chip-export package reported this morning drew its first replies: ASML says nothing changes in its operations for now, China threatens countermeasures, and the EU and Japan object. Reuters reports Intel has lined up Chinese commitments for **more than 2 million** of its Crescent Island AI chips. Google DeepMind published results for an agent that checks AI agents' actions before they run, developers' complaints about Claude 5.6's safeguards topped Hacker News, and an Indian nonprofit asked the competition regulator to keep Meta's Muse off WhatsApp. The window was **widened to Monday 00:00 Paris time** to carry two Monday items both earlier editions missed: Amazon's nuclear deal with Vistra and X-energy, and Italy's probe of Gemini's usage limits. Everything else in that widened period was either carried before or is not repeated.

## The News

### UPDATE: Developers say Claude 5.6's cyber safeguards block audits of their own code, as three posts against Anthropic's new limits top Hacker News

*Models · Updated*

**Published:** 22 Dec 2026, 07:05 CET

Update to this morning's edition, which reported the release of Claude Opus 5.6 and Sonnet 5.6 with classifiers that hand some work to older models. On Tuesday morning three posts criticising Anthropic's limits reached the top of Hacker News. The largest, submitted at 07:05 Paris time, describes Claude refusing to finish a cross-site-scripting audit of the poster's own website without 'Defense Access' and had passed **1,200 points** by mid-afternoon; a post announcing the cancellation of a Max subscription passed 850 points, and an Ask HN thread on where developers moved from Claude Code passed 700.

Anthropic's launch post says both models carry the **same cybersecurity classifiers** as Opus 5.5 and Sonnet 5.5, designed to stop tasks like writing software exploits, and that professionals doing defensive work can apply to its Cyber Verification Program, whose **Defense Access** tier it says it simplified and sped up. Anthropic's help page says individuals on Pro, Max and Ultra plans can apply for that tier.

The cancellation post cites Anthropic's 'recent restrictions on mathematics, research, biology, and security'. Not every user reports blocks: one commenter wrote that he uses Opus for security audits at work without a single refusal.

**Analysis — why it matters:** *Analysis: Anthropic said at launch it would 'rather start too strict' and narrow the safeguards as false positives fall; Tuesday's threads show that cost landing on **paying developers**, some of whom say they are moving to rival tools.*

**Caveat:** Hacker News posts and comments are anecdotes, not measurements, and the refusals they describe were not reproduced. Point counts were read through the Algolia API at about 16:05 Paris time because the site answered HTTP 419. No public reply from Anthropic to the threads was found.

**Community reaction (opinion, not verified fact):**

> “I’ve been using opus for security audits at work and I haven’t had a single refusal.” — [Gigachad on Hacker News](<https://news.ycombinator.com/item?id=51002504>)

> “First Codex, doing a lot with the old GPT-6 Astra. Now Antigravity, alternating between Neon and Carbon.” — [eli\_gottlieb on Hacker News](<https://news.ycombinator.com/item?id=51002967>)

**Sources:**

1. [Anthropic: Introducing Claude Opus 5.6 and Claude Sonnet 5.6](<https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6>) — primary source. Checked: 22 Dec 2026, 16:06 CET
2. [Claude Help Center: Cyber Verification Program](<https://support.claude.com/en/articles/14604842-cyber-verification-program>) — primary source. Checked: 22 Dec 2026, 16:06 CET
3. [Hacker News: Claude won't finish an XSS audit on my own website without Defense Access](<https://news.ycombinator.com/item?id=51002442>) — community. Checked: 22 Dec 2026, 16:06 CET
4. [Hacker News: I'm canceling my Anthropic Max subscription](<https://news.ycombinator.com/item?id=51002983>) — community. Checked: 22 Dec 2026, 16:06 CET
5. [Hacker News: Ask HN: Where did you move to from Claude Code](<https://news.ycombinator.com/item?id=51002896>) — community. Checked: 22 Dec 2026, 16:06 CET

### Google DeepMind says its security oversight agent cut successful prompt-injection attacks nearly threefold in outside testing, and begins rolling it out in Antigravity

*Coding & agents · New*

**Published:** 22 Dec 2026, 15:02 CET

Google DeepMind on Tuesday published an early assessment and a technical white paper on its **security oversight agent**, a defence that inspects what an autonomous AI agent is about to do, such as running a command or opening a link, before the action runs. Routine actions pass silently, detected threats are blocked, and high-stakes moves such as sending data to an unfamiliar site are designed to pause for approval or stop.

The system makes most decisions in code and calls an AI model only for targeted checks, and it uses Google tools such as Open Source Insights to block known malicious code. DeepMind says that in **Gray Swan AI's evaluations** of an agent using Gemini 3.8 Flash, adding it to existing safeguards cut successful prompt injections by **nearly 3x**, that attacks got through 4x less often than with a purely AI-based monitor, and that **nearly 99%** of actions in Google's live internal workflows pass without interruption.

The company says the system already protects tens of millions of internal developer actions at Google and has begun an initial rollout for individuals in Google Antigravity's Auto mode and for code execution in the Gemini app.

**Analysis — why it matters:** *Analysis: prompt injection, where hidden instructions in a web page, document or repository steer an agent, is the main security weakness of agents that act on their own; DeepMind's design puts the checks outside the model instead of relying on the model to refuse.*

**Caveat:** All figures are **Google DeepMind's own claims**, and it says no single safeguard stops every attack. The DeepMind page carries a 21 December date; Google DeepMind's RSS feed and Google's Keyword post date the publication to Tuesday 22 December, 15:02 Paris time.

**Sources:**

1. [Google DeepMind: Bringing real-time security oversight to AI agents](<https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/>) — primary source. Checked: 22 Dec 2026, 16:06 CET
2. [Google DeepMind: Security Oversight Agent white paper (PDF)](<https://storage.googleapis.com/gdm-deepmind-com-prod-public/media/documents/SecurityOversightAgent.pdf>) — primary source. Checked: 22 Dec 2026, 16:06 CET
3. [Google: DeepMind brings real-time security to AI agents](<https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/>) — primary source. Checked: 22 Dec 2026, 16:06 CET

### White House AI task force issues a 19-page memo saying existing US laws already cover AI harms, and tells agencies to enforce them

*Industry & policy · New*

**Published:** 22 Dec 2026, 13:00 CET

The White House **Super Intelligence (SI) Force**, President Trump's task force on AI, released a legal memorandum on Tuesday that catalogues the federal laws it says already protect Americans from AI-related harms. The White House's Rapid Response account announced it at 13:00 Paris time. The AP, which obtained a copy before its release, describes a **19-page document** put together by **FTC chairman Andrew Ferguson**, a vice chairman of the task force.

According to the AP, the memo addresses four broad risks: harms to children and families, fraud and financial crime, cyberattacks and threats to critical infrastructure, and threats to national security and US leadership in the technology. It lists **12 measures** from existing laws that the Justice Department can use, including identity-theft and wire-fraud authorities, and says the FTC can act on 'any false, misleading, or unsubstantiated claims about the performance, characteristics, safety, or efficacy' of AI systems.

Reuters reports that the White House post calls the existing authorities 'comprehensive in the activities and harms they cover', and that the memo recommends agencies consider whether to modernise their rules or introduce new ones, particularly to protect young people. The AP notes that the memo does not rule out that new authorities may be needed in a 'time of transition'.

**Analysis — why it matters:** *Analysis: with calls for AI guardrails growing and Democrats about to take control of Congress, the administration is answering with **enforcement of laws already on the books** rather than new legislation; what changes in practice depends on what the agencies choose to pursue.*

**Caveat:** The memo's full text was not found on whitehouse.gov during this edition's checks; its contents come from the AP, which obtained a copy, and from Reuters' account of the White House post, whose text X's public oEmbed returned only in part. The AP page answered plain requests with HTTP 403 and was read through a web-extraction tool.

**Sources:**

1. [White House Rapid Response (@RapidResponse47) on X: SI Force releases memorandum](<https://x.com/RapidResponse47/status/2135344614274154957>) — primary source. Checked: 22 Dec 2026, 16:03 CET
2. [AP: Under pressure on AI, Trump task force says in new memo it already has tools to protect Americans](<https://apnews.com/article/trump-ai-guardrails-nvidia-openai-6c095e3a3ca9e7fe69ff90e9dbfdde0c>) — reporting. Checked: 22 Dec 2026, 16:06 CET
3. [Reuters (via Yahoo Finance): White House AI task force says US already has laws to protect Americans](<https://ca.finance.yahoo.com/news/white-house-ai-task-force-135857688.html>) — reporting. Checked: 22 Dec 2026, 16:06 CET

### UPDATE: ASML says the MATCH Act changes nothing in its operations for now, as China threatens countermeasures and the EU and Japan object to the chip-export package

*Industry & policy · Updated*

**Published:** 22 Dec 2026

Update to this morning's edition, which reported the House passing the chip-export package 331 to 0 and sending it to President Trump. On Tuesday **ASML** said in a statement from Veldhoven that the congressional vote 'does not in itself introduce immediate changes to ASML's operations', and that it still intends to **raise its DUV immersion capacity by 30% in 2027**. It added that it remains concerned the MATCH Act 'could weaken ASML's ability to fulfill servicing obligations in China' and 'potentially accelerate the development of alternatives'.

China's commerce ministry said the legislation overstretches the concept of national security and seriously undermines the international trade order, AFP reports, and that China **will 'resolutely take countermeasures'** if the United States 'insists on going its own way'. European Council President António Costa said 'extraterritorial export control measures' cannot be considered 'an appropriate approach between close partners', and Dutch Prime Minister Rob Jetten called the act 'unnecessary and unwise', according to the AP.

Japan's trade minister **Ryosei Akazawa** said on Tuesday: 'We are concerned that this could undermine the premise that countries should cooperate in export controls under their own sovereignty,' Bloomberg reports via The Japan Times, while adding that Japan intends to keep cooperating closely with the United States. The package still needs the president's signature, and AFP notes that he could veto it.

**Analysis — why it matters:** *Analysis: the MATCH Act's pressure on allies' chipmaking-tool exports has now drawn objections from the Netherlands, the EU and Japan as well as China, so its implementation is likely to be negotiated rather than automatic, as ASML's statement suggests.*

**Caveat:** ASML's statement is the company's own assessment. The pages of ASML, the AP, AFP, The Japan Times and The Washington Times answered plain requests with HTTP 403 and were read through a web-extraction tool. The Chinese commerce ministry's statement was read only as AFP quotes it.

**Sources:**

1. [ASML: Statement on MATCH Act](<https://investor.asml.com/news-releases/news-release-details/asml-statement-match-act>) — primary source. Checked: 22 Dec 2026, 16:06 CET
2. [AFP: China threatens 'countermeasures' over US chip restrictions](<https://www.afp.com/en/china-threatens-countermeasures-over-new-us-chip-restrictions>) — reporting. Checked: 22 Dec 2026, 16:06 CET
3. [AP: European Union and the Netherlands push back on new US chip restrictions](<https://apnews.com/article/asml-match-act-china-chips-nvidia-semiconductor-ba1fe950c5155986810fb0067e1c94e3>) — reporting. Checked: 22 Dec 2026, 16:06 CET
4. [The Japan Times (Bloomberg): Japan says U.S. chip curbs could hurt other nations' sovereignty](<https://www.japantimes.co.jp/business/2026/12/22/japan-trade-minister-remark-us-chip-curbs/>) — reporting. Checked: 22 Dec 2026, 16:06 CET
5. [The Washington Times: Japan, EU condemn 'extraterritorial' effort in U.S. to control chip exports](<https://www.washingtontimes.com/news/2026/dec/22/japan-eu-condemn-extraterritorial-effort-us-control-chip-exports/>) — reporting. Checked: 22 Dec 2026, 16:06 CET

### Intel lines up commitments from ByteDance, Alibaba and Tencent for more than 2 million Crescent Island AI chips while Nvidia's China shipments are halted, Reuters reports

*Industry & policy · New*

**Published:** 22 Dec 2026

Intel has won purchase commitments in China for more than **2 million Crescent Island AI chips**, with ByteDance, Alibaba and Tencent among the customers, Reuters reported on Tuesday, citing three people familiar with the matter. One person put the value at potentially over $20 billion but said **no firm orders have been placed** yet; two said major Chinese cloud providers have already placed orders.

Intel is pricing the chip at **$8,000 to $11,000** apiece, one person said, which values the commitments at $16 billion to $22 billion. According to the report, Intel has told customers it can supply more than 500,000 a year, is targeting 1 million, and expects mass production to begin in the second quarter of 2027. Its salespeople are pitching Crescent Island as an alternative to Nvidia's RTX Pro 5500, whose shipments to China Nvidia has suspended amid scrutiny of its compliance with US export controls.

Intel declined to discuss customers that had not agreed to be named and said it was committed to 'serving customers worldwide while strictly adhering to applicable laws and regulations'. Nvidia, ByteDance, Alibaba and Tencent did not respond to Reuters.

**Analysis — why it matters:** *Analysis: the report lands the day after Congress sent its chip-export package to the president; Reuters itself notes that the same US crackdown that hobbled Nvidia in China could derail Intel's plans there.*

**Caveat:** This is an **unconfirmed Reuters report** based on anonymous sources, and commitments are not firm orders. Reuters' own page was not read; the story is cited from RTÉ's copy of the Reuters report.

**Sources:**

1. [RTÉ (Reuters): Intel wins major China AI chip commitments as Nvidia falters](<https://www.rte.ie/news/business/2026/1222/1603749-intel-wins-major-china-ai-chip-commitments/>) — reporting. Checked: 22 Dec 2026, 16:06 CET

### UPDATE: An Indian nonprofit asks the competition regulator to keep Meta's Muse off WhatsApp in India until rival AI assistants are let back in

*Industry & policy · Updated*

**Published:** 22 Dec 2026, 14:33 CET

Update to the 18 December afternoon edition, which reported India's IT minister saying the government would call Meta over WhatsApp shutting out rival AI agents. A nonprofit, **Together We Fight Society**, has now asked the **Competition Commission of India** to restrain Meta from offering or promoting Muse within WhatsApp in India for as long as third-party AI assistants and agents are excluded, TechCrunch reported on Tuesday after reviewing the 505-page complaint, filed last week. Reuters first reported the complaint earlier on Tuesday.

The complaint alleges that Meta is using WhatsApp's dominant position in Indian messaging, where it has more than 500 million users, to give Muse an unfair advantage. The CCI has **acknowledged receipt** but has not yet asked for more information, a person familiar with the matter told TechCrunch. Meta and the CCI did not respond to TechCrunch, and TechCrunch says India's IT ministry has yet to take formal action.

**Caveat:** The complaint is not public; its contents come from TechCrunch's review. A complaint is not a finding, and the CCI has not opened an investigation. Reuters' report was not read.

**Sources:**

1. [TechCrunch: Indian nonprofit asks competition regulator to block Muse on WhatsApp unless rival AI assistants are allowed](<https://techcrunch.com/2026/12/22/indian-nonprofit-asks-competition-regulator-to-block-muse-on-whatsapp-unless-rival-ai-assistants-are-allowed/>) — reporting. Checked: 22 Dec 2026, 16:06 CET

### Italy's competition authority opens a probe into Google over Gemini's usage limits and its switch to compute-based allowances

*Industry & policy · New*

**Published:** 21 Dec 2026

The **Italian Competition Authority (AGCM)** has opened an investigation into Google Ireland over possible unfair commercial practices in its subscription AI services, which include Gemini, according to a press release dated Rome, **21 December**. It is concerned that Google's information on **usage limits** may be incomplete and not clear enough for consumers to understand the services and the differences between plans.

The authority is also examining Google's switch to a system that calculates limits from **the computing resources** used to process requests. It says this may breach the Consumer Code because Google made the change without adequate notice, a right to terminate or the option to keep the original terms. A parallel probe targets Microsoft's new hour limits on Xbox Cloud Gaming; they are the first cases under Article 135-vicies semel of the Consumer Code.

The Register reports that Google announced the compute-based limits at its I/O conference in May, with allowances that refresh every five hours up to a weekly cap, and that the regulator has yet to establish whether either company broke the law.

**Caveat:** The press release is dated but not timed. It falls before this edition's usual window, which was widened to Monday 00:00 Paris time to carry it, and neither earlier edition reported it. Google's response was not available.

**Sources:**

1. [AGCM: Italian Competition Authority launches two investigations into Google and Microsoft](<https://en.agcm.it/en/media/press-releases/2026/12/PS13224-PS13238>) — primary source. Checked: 22 Dec 2026, 16:06 CET
2. [The Register: Italy probes Google and Microsoft over moving subscription goalposts](<https://www.theregister.com/saas/2026/12/22/italy-probes-google-and-microsoft-over-moving-subscription-goalposts/5318161>) — reporting. Checked: 22 Dec 2026, 16:06 CET

### Amazon backs a 960 MW, 12-reactor X-energy project at Vistra's Beaver Valley nuclear plant and signs a 20-year deal for the plant's existing power

*Industry & policy · New*

**Published:** 21 Dec 2026, 11:00 CET

Vistra, Amazon and X-energy announced on Monday at 11:00 Paris time agreements to begin feasibility work for a **12-unit X-energy Xe-100 small modular reactor** plant at Vistra's Beaver Valley nuclear site in Shippingport, Pennsylvania, targeting **960 MW** of new capacity for the PJM grid. Amazon will fund development through an agreement with Vistra and, after a feasibility determination, would sign a long-term purchase agreement for the new plant's power.

Separately, Amazon signed a **20-year power purchase agreement** for the existing plant's capacity of nearly 1,900 MW. POWER magazine, citing Vistra's 8-K filing, puts it at 1,872 MW, starting on 1 January 2027 and reaching full contracted capacity by 1 January 2029. The companies are moving the new reactors toward a final investment decision, which has not yet been taken.

**Analysis — why it matters:** *Analysis: AI-driven demand has hyperscalers underwriting both existing nuclear output and new reactors; the SMR part here is still at the **feasibility stage**.*

**Caveat:** Announced on Monday morning, before this edition's usual window, and missed by the two previous editions; the window was widened to carry it. The new plant's figures are the companies' own targets.

**Sources:**

1. [Vistra: Vistra, Amazon, and X-energy partner to advance development of 1-gigawatt advanced nuclear project in PJM](<https://investor.vistracorp.com/news-events/news-releases/detail/348/vistra-amazon-and-x-energy-partner-to-advance-development-of-1-gigawatt-advanced-nuclear-project-in-pjm>) — primary source. Checked: 22 Dec 2026, 16:06 CET
2. [X-energy: X-energy, Amazon, Vistra announce 1 GW advanced SMR project in Pennsylvania](<https://x-energy.com/news/x-energy-amazon-vistra-announce-1-gw-advanced-smr-project-in-pennsylvania/>) — primary source. Checked: 22 Dec 2026, 16:06 CET
3. [POWER: Amazon signs 20-year nuclear PPA for Beaver Valley, backs 960-MW Xe-100 project](<https://www.powermag.com/vistra-x-energy-confirm-amazon-backed-960-mw-nuclear-smr-plans-at-beaver-valley/>) — reporting. Checked: 22 Dec 2026, 16:06 CET

## Key patterns (editorial analysis)

- Washington answered calls for AI guardrails with **enforcement of existing law**, while Congress's chip package drew objections from allies as well as China.
- Safety limits now shape the products: Anthropic's classifiers drew a developer backlash, and Google DeepMind is shipping a checker that vets agents' actions before they run.
- China's AI chip demand is shifting with US policy: Reuters reports Intel filling the gap left by Nvidia's halted shipments.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: not reached (blocked): Reddit refused direct requests with HTTP 403 and no Arctic Shift posts came back, 0 threads
- hackernews: ok (30 stories)
- github: ok (3 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 1 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Hacker News, dev.to and GitHub. Its clusters did not pick up the afternoon's news, so the stories came from a Hacker News scan of the whole window, news and company feeds and web reads, each checked against primary pages where they exist.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit not reached: Reddit blocked direct requests (HTTP 403) and the run returned no Reddit threads, so this is not evidence of no Reddit discussion.
- X: 1 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches (the SI Force memo, Claude Defense Access, ASML and the MATCH Act, DeepMind's agent security) returned only posts from before the window; the White House Rapid Response post that announced the memo was read and gives its release time.
- Window widened to Monday 21 December 00:00 Paris time to carry two Monday items that neither earlier edition reported: the Vistra, Amazon and X-energy nuclear agreements and the Italian competition authority's Gemini probe.
- Routes and limits: the pages of the AP, ASML, AFP, The Japan Times and The Washington Times answered plain requests with HTTP 403 and were read through a web-extraction tool. Hacker News answered HTTP 419, so its threads were read through the Algolia API. Reuters' own pages were not read; its reports are cited through RTÉ's and Yahoo Finance's copies.
- Considered and not carried: Israel's 780 million dollar computing deal with Nebius, Google's deleted post on AI search sending fewer visitors to websites, Mistral's Voxtral 3.1 claims and OpenAI's game-studio access to Voyager (not verified against primary sources in time).
- Newsletter leads from the Iris mail bot (22 December file, four leads, none with a source link): the Claude cancellations lead is covered by the Claude update above; a GPT-4o-mini stereotype study, YouTube Music labelling AI songs and Gemini's chat-history import were not verified in time and are not carried.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟡 HN: 30 stories │ 2,911 points │ 1,363 comments
├─ 👩‍💻 dev.to: 12 articles │ 256 reactions │ 244 comments
├─ 🐙 GitHub: 3 items │ 13 reactions │ 23 comments
---
```
