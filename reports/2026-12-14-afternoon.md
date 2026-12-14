# The AI Gazette — Afternoon edition, Monday 14 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-14-afternoon
- Issued: 14 Dec 2026, 16:15 CET (Paris)
- Reporting window: 14 Dec 2026, 00:00 CET to 14 Dec 2026, 16:09 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-14-morning
- Price: Complimentary

## Editor's note

The afternoon's model news comes from China: DeepSeek replaced the model behind its cheapest API name with **V4.1-Flash-1214**, says it was trained on Nvidia and **Huawei Ascend 950DT** chips together, and published the weights under the MIT licence. In Washington, a bipartisan group of senators led by Elizabeth Warren is asking Commerce Secretary Howard Lutnick to revoke Nvidia's export licences before he testifies on Thursday, The Washington Post reports. Also inside: Wall Street's first ratings on Anthropic arrive a day before **303 million locked-up shares** can be sold, South Korea opens a free government AI service on Tuesday, and Semafor reports OpenAI's plan for at least $8 billion of data centres in Texas. This edition's window starts at midnight Paris time rather than at the morning edition's 05:40, so that Semafor's Texas scoop, published at 01:24 and not carried by the morning edition, can run; nothing the morning edition carried is repeated. Five stories, no padding; vendor benchmark scores and analysts' targets are labelled as claims.

## The News

### DeepSeek ships V4.1-Flash-1214 with open MIT weights and computer use, and says Huawei's Ascend 950DT chips helped train it

*Models · New*

**Published:** 14 Dec 2026

DeepSeek on Monday updated V4.1 Flash, the smallest model of its V4.1 architecture family, to **DeepSeek-V4.1-Flash-1214** and put it live on its website, app and API under the existing deepseek-flash name, with **API pricing unchanged**, according to the 14 December entry in its API change log. The entry's first sentence says V4.1 Flash 'was **jointly trained on NVIDIA and Ascend 950DT GPUs**', Huawei's AI chip. The Hugging Face repository says the repository and the weights are licensed under the MIT licence.

DeepSeek's own scores for the new checkpoint are 61.1 on Terminal Bench 4.1, 46.5 on Terminal Bench Science 0.1, 13.1 on SWE-sweep, 83.3 on OSWorld V2.1 and 65.7 on THU-ResearchMath, a private Tsinghua University set of 65 research-level maths problems. On the model card the October checkpoint, 1017, scored 39.2 on Terminal Bench 4.1 and 74.9 on OSWorld V2.1, and the card lists 61.5 and 66.4 on Terminal Bench 4.1 for OpenAI's GPT 6.2 Sol and Anthropic's Claude Opus 5.5. DeepSeek says the model performs on par with open models several times its size but 'still trails leading proprietary models'.

The headline feature is **computer use**: with an agent harness and the permissions a user grants, DeepSeek says the model can operate a computer in the background, read the screen and carry out long multi-step tasks. It names DeepSeek Harness, OpenAI's Codex, Anthropic's Claude Code and OpenCode as supported frameworks. DeepSeek adds that parallel tool calls cut the number of waits for tool results, shortening end-to-end task time at a similar output length.

DeepSeek does not say how the training was split between the two chip makers. Phoenix Tech (ifeng), citing industry sources, reports that DeepSeek trained on the Ascend 950DT first and then used Nvidia chips for higher-precision adjustment, which it describes as a transitional approach; DeepSeek has not confirmed that. Phoenix Tech describes the change-log line as DeepSeek's first official statement that Ascend chips are part of its training. The 12 December afternoon edition reported Huawei's claim of more than 1 million Ascend products shipped this year.

**Analysis — why it matters:** *Analysis: if the claim holds, a leading Chinese lab now trains, not just serves, a widely used open model partly on domestic chips, as US senators push to cut off Nvidia sales to China. For developers, an MIT-licensed model with built-in computer use and near-frontier coding scores on its maker's tests lowers the cost of running agents on their own hardware.*

**Caveat:** All benchmark figures are **DeepSeek's own**, and THU-ResearchMath is a private test outsiders cannot rerun. The share of training done on Ascend chips is **not disclosed**, and the Ascend-then-Nvidia account comes from unnamed industry sources. The change log gives a date but no time; the release surfaced on Hacker News at 13:40 Paris time.

**Community reaction (opinion, not verified fact):**

> “A reminder that benchmarks really don’t tell anything in the open source model world. You have to try and see it yourself.” — [akutlay on Hacker News](<https://news.ycombinator.com/item?id=50889261>)

> “Looks like a massive improvement. Now just to find a system with 256gb RAM” — [yread on Hacker News](<https://news.ycombinator.com/item?id=50889275>)

**Sources:**

1. [DeepSeek API Docs: Change Log (14 December 2026 entry)](<https://api-docs.deepseek.com/updates/>) — primary source. Checked: 14 Dec 2026, 16:09 CET
2. [Hugging Face: deepseek-ai/DeepSeek-V4.1-Flash-1214 model card](<https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>) — primary source. Checked: 14 Dec 2026, 16:09 CET
3. [The Paper: DeepSeek V4.1 update, jointly trained on Nvidia and Ascend 950DT (in Chinese)](<https://www.thepaper.cn/newsDetail_forward_34697704>) — reporting. Checked: 14 Dec 2026, 16:09 CET
4. [Phoenix Tech (ifeng): DeepSeek names Nvidia and Ascend 950DT joint training (in Chinese)](<https://tech.ifeng.com/c/8yr8W52ulTt>) — reporting. Checked: 14 Dec 2026, 16:09 CET
5. [Hacker News discussion](<https://news.ycombinator.com/item?id=50889013>) — community. Checked: 14 Dec 2026, 16:09 CET

### UPDATE: Senators led by Warren ask Lutnick to revoke Nvidia's licences to sell AI chips to China and Southeast Asia before Thursday's hearing, the Post reports

*Industry & policy · Updated*

**Published:** 14 Dec 2026, 11:00 CET

Update to the 11 December morning edition, which reported Jensen Huang telling the House Intelligence Committee that Nvidia will keep ownership of the systems it supplies to regional clouds. A bipartisan group of senators led by Elizabeth Warren plans to ask Commerce Secretary Howard Lutnick for an **immediate crackdown on Nvidia AI-chip exports**, including **revoking the company's licences** to sell hardware to China and Southeast Asian countries, The Washington Post reported on Monday, citing a draft letter it reviewed.

According to the Post, the senators, who include Republicans Jim Banks and John Kennedy and Democrat Andy Kim, ask for **10 actions** aimed at companies suspected of smuggling and for a determination of whether Nvidia executives made false statements to regulators. They say a license review they requested in March appears never to have happened. 'Commerce's ongoing delays in addressing documented national security risks raise serious concerns,' the draft says, as quoted by the Post.

The letter is due before Lutnick testifies to the **Senate Banking Committee on Thursday**. The Post notes that Lutnick defended his record in posts last week blaming the Biden administration for lax enforcement, and that Senator Thom Tillis told NBC's Meet the Press on Sunday that 'it looks like all … roads lead to Lutnick'.

**Analysis — why it matters:** *Analysis: the request moves from reviewing Nvidia's licences, as in March, to revoking them, and it comes from both parties days before Lutnick's public testimony.*

**Caveat:** The Post described a **draft letter**; the final text and full list of signers had not been published when this edition went to press. A letter has no legal force on its own; only Commerce can revoke licences.

**Sources:**

1. [The Washington Post (via MSN syndication): Senators will call on Lutnick to launch Nvidia chip export crackdown](<https://www.msn.com/en-us/technology/tech-companies/senators-will-call-on-lutnick-to-launch-nvidia-chip-export-crackdown/ar-AA2jvPCT>) — reporting. Checked: 14 Dec 2026, 16:09 CET

### UPDATE: Wall Street's IPO banks start Anthropic at buy, but the stock slips before 303 million locked-up shares can be sold on Tuesday

*Industry & policy · Updated*

**Published:** 14 Dec 2026

Update to the 24 November afternoon edition, which reported Anthropic's shares falling below their $83 IPO price. On Monday, with the post-IPO quiet period over, brokerages began covering the company: Morgan Stanley, J.P.Morgan, Citigroup and TD Cowen, among the 22 banks that underwrote the listing, started broadly at **buy or equivalent**, Reuters reports, and Morgan Stanley named Anthropic its **top pick**. Barclays was more cautious, warning that slower enterprise adoption, data-centre delays and competition could weigh on profitability.

The shares fell anyway. Up to **303 million shares**, 2.2 per cent of the stock outstanding, become eligible for sale by 15 December, according to company filings and LSEG data cited by Reuters, with further releases in stages through November 2027; the stock was down 2.1 per cent at $119.10 in early trading. The Motley Fool counts at least 20 firms starting coverage, of which 17 were IPO underwriters, with price targets from $140 at Bernstein to $185 at Citi.

**Analysis — why it matters:** *Analysis: Anthropic is one of the few listed pure-play AI developers, so the first test of fresh supply after a run of underwriter buy ratings is a read on how investors value frontier labs.*

**Caveat:** Price targets and forecasts are **analysts' claims**, and most come from banks that sold the shares. Price moves were changing during the trading day.

**Sources:**

1. [CNA (Reuters): Anthropic falls as lockup expiry overshadows bullish Wall Street calls](<https://www.channelnewsasia.com/business/anthropic-falls-lockup-expiry-overshadows-bullish-wall-street-calls-6714831>) — reporting. Checked: 14 Dec 2026, 16:09 CET
2. [The Motley Fool: Morgan Stanley says Anthropic stock could soar 44%](<https://www.fool.com/investing/2026/12/14/morgan-stanley-says-anthropic-stock-could-soar-44-here-s-what-investors-need-to-know-before-303-million-shares-unlock-on-tuesday/>) — reporting. Checked: 14 Dec 2026, 16:09 CET

### South Korea opens 'AI for All', a free government AI service on domestic models from SK Telecom, KT and Kakao, on Tuesday

*Industry & policy · New*

**Published:** 14 Dec 2026

South Korea's science ministry on Monday presented **AI for All**, a free, government-backed AI service built only on domestically developed models, which opens at **10:00 on 15 December** Seoul time (02:00 in Paris), Reuters reports. It is offered with SK Telecom, KT and Kakao through apps, websites and, for some services, phone, text, messenger and television. The ministry presented it at an event in Seoul on Monday; the morning edition did not carry it.

The agents can obtain public certificates and book high-speed train tickets on a user's behalf, subject to approval and identity checks; Kakao's service is built on its Kanana model and LG AI Research's EXAONE, and KT offers agents in seven areas including real estate, finance and welfare. The government has earmarked about **250 billion won** ($189 million) in its 2027 budget, Reuters says, and a public trial from 15 to 30 December will collect feedback on accuracy, bias and safety.

**Analysis — why it matters:** *Analysis: experts quoted by Reuters say a nationwide, domestic-only service appears to be unique; it is a test of whether a government can keep users on home-grown models in a country where ChatGPT's app had 24.7 million monthly users in September.*

**Caveat:** The science minister's claim that the service reaches almost 90% of paid foreign services' performance named no services or criteria; Artificial Analysis scored the underlying models **8 to 11 on its index**, against 65 for the top-ranked Anthropic model, Reuters reports.

**Sources:**

1. [The Straits Times (Reuters): South Korea to launch free home-grown AI service](<https://www.straitstimes.com/asia/east-asia/south-korea-to-launch-free-homegrown-ai-service-in-challenge-to-foreign-rivals>) — reporting. Checked: 14 Dec 2026, 16:09 CET
2. [AOL (Reuters): South Korea to launch free homegrown AI service taking on foreign rivals](<https://www.aol.com/articles/south-korea-launch-free-homegrown-051035000.html>) — reporting. Checked: 14 Dec 2026, 16:09 CET

### OpenAI plans at least two data centres worth $4 billion or more each in Eastland County, Texas, on Wilks family land, Semafor reports

*Industry & policy · New*

**Published:** 14 Dec 2026, 01:24 CET

OpenAI's **Project Primrose** would put at least two data centres on a 3,500-acre site in Eastland County, about two hours west of Dallas, each **at least a $4 billion investment**, Semafor reported in an exclusive published at 01:24 Paris time on Monday, citing county records. An OpenAI spokesperson confirmed to Semafor that the land is a ranch owned by a subsidiary of the Wilks family's company; the family made its fortune in fracking.

County officials were due to vote on Monday on a **10-year property-tax waiver** in exchange for payments of $6 million a year per facility, and construction could start by next summer under the draft agreement, Semafor says. OpenAI's own Project Primrose page says the project 'is still a proposal, and we don’t have a signed agreement', and that it is gathering residents' input for a proposed Community Compact.

**Analysis — why it matters:** *Analysis: a multibillion-dollar AI campus here hinges on a local tax deal, and OpenAI's own page pitches it on paying the full cost of its electricity and on closed-loop cooling to keep water needs low.*

**Caveat:** The investment figure comes from draft county records reported by Semafor; OpenAI calls the project a proposal. The result of Monday's county vote was not known when this edition went to press.

**Sources:**

1. [Semafor: OpenAI plans new Texas data centers on land owned by billionaire fracking family](<https://www.semafor.com/article/12/13/2026/openai-plans-new-texas-data-centers-on-land-owned-by-billionaire-fracking-family>) — reporting. Checked: 14 Dec 2026, 16:09 CET
2. [OpenAI: Project Primrose](<https://openai.com/compute-campus/project-primrose/>) — primary source. Checked: 14 Dec 2026, 16:09 CET

## Key patterns (editorial analysis)

- Chinese labs are narrowing the gap on their own terms: DeepSeek's update pairs **MIT-licensed weights** with what Phoenix Tech calls its first official statement of training on Huawei chips, on the same day US senators press to revoke Nvidia's China licences.
- Agents are moving onto the desktop: DeepSeek's computer use and South Korea's government agents that book trains and fetch certificates both act on a user's behalf, with permissions and identity checks as the stated safeguard.
- The money side is being tested: Anthropic's first analyst ratings meet a **303 million-share unlock**, while OpenAI's Texas plan shows the build-out still depending on local tax deals.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (20 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (32 stories)
- github: ok (3 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: no relevant posts found via web search (partial)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its clusters were mostly items from before this window (a study of how much text AI writes, a survey on AI-made content, AIR Security's AI Hulud report); the stories here came from news feeds, a Hacker News scan of the window and web reads, then checked against primary sources where they exist.
- Window widened: this edition starts at 00:00 Paris time on 14 December instead of the morning edition's issue time (05:40), to carry Semafor's Project Primrose exclusive, published at 01:24, which the morning edition did not run. No story the morning edition carried is repeated.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: no relevant posts found via web search (partial). Four site:x.com searches (DeepSeek V4.1 Flash, GPT-6.3 Astra, the cryptographers' letter, the G20 in Miami) returned posts about earlier events; four posts were read through public oEmbed and all predate this window, so none is quoted. DeepSeek's own announcement post was found only as a link in a Hacker News comment and was not read.
- Routes and limits: The Washington Post's report was read through its free MSN syndication, not the Post's metered site; the Reuters reports were read through CNA, The Straits Times and AOL copies. A Reuters explainer on questions for Lutnick (Investing.com copy) refused every fetch route and was not used. Bloomberg's report on the Anthropic ratings and Bloomberg's DeepSeek report were not read.
- Considered and not carried: Meta's outage of Facebook, Instagram, WhatsApp and its Muse agent (Meta says an internal technical issue, not a cyberattack), Microsoft president Brad Smith's Fox News interview (restating the 8 December proposal), Tracebit's game lures for AI hacking agents (9 December), Nscale's Monarch pause (9 December), Claude's install-as-app feature (24 November) and a Google Antigravity CLI disk-write bug (open since 18 November).
- Newsletter leads from the Iris mail bot (14 December file): the cryptographers' letter, WhatsApp's AI-agent cut-off and the 60 Minutes interview were covered by earlier editions; the Gemini Live redesign and an Oregon cheese shop's AI mix-up could not be checked against primary sources in time and are left out.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 20 threads │ 5,003 upvotes │ 2,680 comments
├─ 🟡 HN: 32 stories │ 1,383 points │ 1,205 comments
├─ 👩‍💻 dev.to: 12 articles │ 139 reactions │ 50 comments
├─ 🐙 GitHub: 3 items │ 7 reactions │ 16 comments
├─ 🗣️ Top voices: r/artificial, r/technology, r/singularity
---
```
