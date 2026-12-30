# The AI Gazette — Afternoon edition, Wednesday 30 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-30-afternoon
- Issued: 30 Dec 2026, 16:07 CET (Paris)
- Reporting window: 29 Dec 2026, 16:09 CET to 30 Dec 2026, 16:06 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-30-morning
- Price: Complimentary

## Editor's note

South Korea leads this edition: it will put **4.645 trillion won into a new company** meant to rival OpenAI and Anthropic, and wants private investors to hold most of it. In the US, five Democratic governors set out shared rules for the most powerful AI, and filings show Oracle has **a $15.7 billion chip loan** ready to use. China's biggest banks bring back manual checks after thefts that police link to AI tools, India's central bank orders attack drills, and Alibaba releases new voice and image models. There is **no new frontier model**. The window reaches back to Tuesday 16:09 for the Oracle story. Two background items cover a Chinese training chip and an experiment that swaps neural networks for plain code.

## The News

### Alibaba releases voice models that listen while they talk and an image model it says survives 100 edits without spoiling the picture

*Models · New*

**Published:** 30 Dec 2026

Alibaba released two model families on Wednesday. **Qwen-Audio-4** has three voice models: Live for conversation, one that turns text into speech and one that turns speech into text. **Qwen-Image-3.5** makes and edits pictures.

Live can listen and speak at once and carry out coding tasks while the user talks, adding to or cancelling them by voice. It starts at **0.18 yuan (about 2.7 US cents) a minute**, TechNode reports. Part of the voice models' later training ran on Alibaba's own Zhenwu chips.

In blind listening votes run by Artificial Analysis, the text-to-speech model ranks first for voice cloning in English with 1,274 points against 1,245 for the next. With companies' own voices it leads by five points, which is **within the margin of error**.

The Qwen team says the image model keeps details unchanged through more than 100 edits in a row, takes up to 10 reference pictures and makes transparent backgrounds. Arena, which ranks models by user votes, puts it **tied for third in image editing**. The smaller image size costs $0.012 outside China, The Decoder reports.

**Analysis — why it matters:** *Talking and working at once is becoming the standard for voice AI. OpenBMB's MiniCPM-o 5.5, in this morning's edition, does it as a free download; Alibaba is **selling it by the minute**.*

**Caveat:** The 100-edit claim is **Alibaba's own**, shown in its demos. The Decoder says the image model's weights are not available to download, and Artificial Analysis lists no available API for the text-to-speech model.

**Sources:**

1. [Qwen team: Qwen-Image-3.5, From Generation to the 100th Edit](<https://qwen.ai/blog?id=qwen-image-3.5>) — primary source. Checked: 30 Dec 2026, 16:06 CET
2. [Qwen on X: announcement of Qwen-Image-3.5](<https://x.com/Alibaba_Qwen/status/2138184689110405281>) — primary source. Checked: 30 Dec 2026, 16:03 CET
3. [Arena on X: Qwen-Image-3.5 in the Image Edit Arena](<https://x.com/arena/status/2138185083374764109>) — primary source. Checked: 30 Dec 2026, 16:03 CET
4. [Artificial Analysis: Controlled Voice leaderboard](<https://artificialanalysis.ai/text-to-speech/leaderboard/controlled-voice>) — primary source. Checked: 30 Dec 2026, 16:06 CET
5. [Artificial Analysis: Provider Voice leaderboard](<https://artificialanalysis.ai/text-to-speech/leaderboard/provider-voice>) — primary source. Checked: 30 Dec 2026, 16:06 CET
6. [TechNode: Alibaba launches Qwen-Audio-4 models trained partly on its own AI chips](<https://technode.com/2026/12/30/alibaba-launches-qwen-audio-4-models-trained-partly-on-its-own-ai-chips>) — reporting. Checked: 30 Dec 2026, 16:03 CET
7. [The Decoder: Alibaba says Qwen-Image-3.5 can preserve image details through hundreds of edits](<https://the-decoder.com/alibaba-says-qwen-image-3-5-can-preserve-image-details-through-hundreds-of-edits/>) — reporting. Checked: 30 Dec 2026, 16:06 CET

### South Korea will put 4.645 trillion won into a new company to rival OpenAI and Anthropic, and wants private owners to hold more than 70%

*Industry & policy · New*

**Published:** 30 Dec 2026, 08:00 CET

South Korea's science ministry approved a plan on Wednesday to set up a 'frontier AI company' owned jointly by the state and private investors. The state will put in **4.645 trillion won (about $3.5 billion) in 2027** and hold less than 30%; private owners must hold more than 70%. The ministry wants the company **running by July 2027**.

Groups of companies can apply from Thursday until 30 March. A group led by a large company must invest at least **6.968 trillion won by 2030**. One led by a startup or smaller firm must invest at least 4.645 trillion. Any state money that would push the public share too high goes in as bonds that can later become shares.

Applicants must show how they will secure computing power on the scale of **10,000 Nvidia Vera Rubin chips** and start work in 2027 on models with at least 2 trillion parameters, the internal values a model learns. The first goal is to match the world's best open models next year. Defence, security and key industries such as telecoms and energy come first in line to use the results.

The Korea Times reports that the most advanced models would be offered only as an online service, with their inner workings kept private, while smaller ones would be released openly. Mergers and moving the headquarters or core technology abroad would be restricted.

This paper reported on 2 November that the 2027 budget set aside 4.7 trillion won for frontier AI, and on 28 December that an aide to the president aimed to match Chinese open models by the end of 2027. New today are the ownership rules, the entry price and the timetable.

**Analysis — why it matters:** *Most governments fund AI research or buy chips. South Korea is **taking a stake in one company** and asking private investors to carry most of the bill and the control.*

**Caveat:** This is **a plan, not a company**: no group has been chosen and no private money is committed. Matching the best open models within months of a July launch is the government's ambition.

**Sources:**

1. [South Korea's Ministry of Science and ICT: frontier AI project plan, press release of 30 December 2026 (Korean)](<https://eiec.kdi.re.kr/policy/callDownload.do?dtime=20261230165640&filenum=1&num=292358>) — primary source. Checked: 30 Dec 2026, 16:06 CET
2. [Yonhap: state and private sector to put more than 9 trillion won into frontier AI (Korean)](<https://www.yna.co.kr/view/AKR20261230120400017>) — reporting. Checked: 30 Dec 2026, 16:06 CET
3. [Korea JoongAng Daily: South Korea to invest $3.5 billion in public-private frontier AI company](<https://www.koreajoongangdaily.com/business/korea-to-invest-35-billion-in-publicprivate-frontier-ai-company/13047653>) — reporting. Checked: 30 Dec 2026, 16:06 CET
4. [The Korea Times: Korea to invest at least $6.76 bil. to set up frontier AI model developer](<https://www.koreatimes.co.kr/business/tech-science/20261230/korea-to-invest-at-least-676-bil-to-set-up-frontier-ai-model-developer>) — reporting. Checked: 30 Dec 2026, 16:03 CET

### Five Democratic governors want the power to order rogue AI shut down, and say every new model should be tested independently before release

*Industry & policy · New*

**Published:** 30 Dec 2026

The governors of **New Jersey, Pennsylvania, Delaware, Virginia and Maryland** agreed on Wednesday to work from the same principles on the most powerful AI models. New Jersey's Mikie Sherrill announced the effort alongside a joint article in The Washington Post.

The five want companies to report imminent dangers at once and whistleblowers to be protected. They want **'kill procedures'** that let governments order a company to shut down a system threatening lives, and legal liability when a model causes serious harm. Humans must stay in charge when AI builds new AI.

They also want each new model **tested by independent experts before and after release**, at the companies' expense and with the same access as the companies' own staff. 'If Washington won't lead, states must,' they wrote.

Virginia's Abigail Spanberger proposed letting her state cut computing power to dangerous models earlier this month (this paper, 11 December). Maryland's Wes Moore helped lead the bipartisan governors' principles of 22 November. The new framework goes further on shutdown powers and liability. This morning's edition covered the five AI chiefs due before Congress on 9 February.

**Analysis — why it matters:** *If several states pass matching rules, AI companies could face **something close to a national standard without Congress**. The governors say they want to avoid a patchwork of state laws.*

**Caveat:** These are principles from **five governors of one party, not laws**. The announcement names no bills, dates or penalties, and state legislatures would have to act.

**Sources:**

1. [Office of the Governor of New Jersey: Governor Sherrill announces joint effort on AI safety with other governors, with the full article](<https://www.nj.gov/governor/news/2026/20261230a.shtml>) — primary source. Checked: 30 Dec 2026, 16:06 CET
2. [Insider NJ: Governor Sherrill Announces Joint Effort on AI Safety with Other Governors](<https://insidernj.com/governor-sherrill-announces-joint-effort-on-ai-safety-with-other-governors>) — reporting. Checked: 30 Dec 2026, 16:06 CET

### Filings show Oracle can borrow $15.7 billion from an unnamed supplier; a report says it is Broadcom, lending so Oracle can buy OpenAI's own chips

*Industry & policy · New*

**Published:** 29 Dec 2026

Oracle has a loan agreement worth **up to $15.7 billion with 'a supplier'**, its quarterly report of 15 December shows. A day later Broadcom, which builds custom AI chips, disclosed a loan of the same size to 'a customer' for racks of AI equipment. Neither filing names the other company.

The Information reported on Tuesday that the two are one deal: Broadcom would lend Oracle the money to buy **Jalapeño, the chip OpenAI designed with Broadcom**, and Oracle would lease the chips to OpenAI. CNBC and The Next Web, whose accounts this paper read, compared the filings and found that the terms match.

Both loans can be drawn until **29 March 2029**, and each part must be repaid within five years, with the equipment as security. Oracle pays a fixed 5.5% a year. It had borrowed nothing by 30 November.

On Tuesday a Michigan judge also **froze a property tax break** for Oracle's $43 billion data centre in Saline Township, two days before it was due to start. A resident says a required public hearing was never held. Building can go on, and a court hearing is set for 5 January.

**Analysis — why it matters:** *If the report is right, a chip supplier is **lending a customer the money to buy its product**, for use by the company that designed it. The risk of one slowdown would then spread to all three.*

**Caveat:** The link to Broadcom, OpenAI and Jalapeño **rests on The Information's two unnamed sources**; its article is paywalled and was not read. Semafor reported on 15 December that the lender was Nvidia, The Next Web notes.

**Sources:**

1. [Oracle: quarterly report for the period to 30 November 2026, borrowings note (SEC)](<https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/R13.htm>) — primary source. Checked: 30 Dec 2026, 16:04 CET
2. [Broadcom: annual report for the year to 1 November 2026 (SEC)](<https://www.sec.gov/Archives/edgar/data/1730168/000173016826000094/avgo-20261101.htm>) — primary source. Checked: 30 Dec 2026, 16:03 CET
3. [CNBC: Oracle lines up to $15.7 billion from Broadcom for OpenAI chips, report says](<https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html>) — reporting. Checked: 30 Dec 2026, 16:06 CET
4. [The Next Web: Broadcom to lend Oracle $15.7B for OpenAI's chips, The Information reports](<https://thenextweb.com/news/oracle-broadcom-loan-openai-jalapeno-chips>) — reporting. Checked: 30 Dec 2026, 16:06 CET
5. [The Sun Times News: Judge Temporarily Halts Oracle's Saline Township Data Center Tax Break](<https://thesuntimesnews.com/judge-temporarily-halts-oracles-saline-township-data-center-tax-break>) — reporting. Checked: 30 Dec 2026, 16:06 CET

### UPDATE: China's biggest banks bring back manual checks on company payments after thefts that police say used AI tools

*Industry & policy · Updated*

**Published:** 30 Dec 2026, 09:38 CET

Update to this paper's 28 December story on Chinese banks raising their security budgets. The four largest state banks and several others are **resuming manual checks on corporate payments**, four people told Reuters. They have also urged business clients to disconnect outside software links that could let hackers in.

Police have now described the method. The Ministry of Public Security's criminal investigation bureau said on Tuesday that hackers used AI tools to find holes in companies' office and accounting software, then **forged payment orders**. The weak point is a direct link that lets a company's software pay through its bank with no person involved.

The Global Times, a state newspaper, cites two police cases. A Shanghai company lost **more than 18 million yuan (about $2.7 million)** in over 400 transfers. A firm in Urumqi saw hundreds of irregular transfers in 17 hours.

The payments industry association now says the attacks mainly hit **companies' own finance systems**. Reuters' sources say settlement accounts linked to dozens of payment firms were compromised.

**Analysis — why it matters:** *Automatic payments were built to remove people from the process. The first defence against faster attackers is **putting a person back in**.*

**Caveat:** Reuters **could not establish how AI was used or whether it mattered much**. Its sources are unnamed, the four banks did not immediately respond, and there is no official total of the losses.

**Sources:**

1. [Reuters via CNA: Chinese banks tighten payment controls after AI-powered cyberattacks, sources say](<https://www.channelnewsasia.com/east-asia/china-banks-payment-controls-ai-cyberattacks-6742801>) — reporting. Checked: 30 Dec 2026, 16:06 CET
2. [Global Times: China's payment association to urge sweeping security checks amid reports of AI-assisted cyberattacks](<https://www.globaltimes.cn/page/202612/1377188.shtml>) — reporting. Checked: 30 Dec 2026, 16:06 CET

### India's central bank tells banks to rehearse more than two dozen cyberattacks and report the results within 10 days, Reuters reports

*Industry & policy · New*

**Published:** 30 Dec 2026

The Reserve Bank of India asked banks last week to simulate **more than two dozen attack and fraud scenarios**, three people told Reuters. The tests cover stolen customer logins, one-time passwords and the country's instant and high-value payment systems. Banks must send in results **within 10 days of finishing**.

Such tests were voluntary until now. The central bank believes many lenders, especially smaller ones, do not fully follow its existing security rules, one of the people said. It also urged banks to use automated tools that spot attacks and decoy systems that lure hackers.

Five Indian banks have reported attacks this month, and one small lender lost **more than 900 million rupees ($9.6 million)**. Firms the central bank regulates reported 384 incidents this year, more than double last year's total, the government told parliament on Tuesday.

**Analysis — why it matters:** *A drill with a deadline gives the regulator **results it can compare**, not just assurances that banks are ready.*

**Caveat:** The order is **confidential and known only through Reuters' unnamed sources**; the central bank did not immediately comment. The report does not say that AI was used in this month's attacks on Indian banks.

**Sources:**

1. [Reuters via Dawn: India asks banks to simulate cyberattacks as AI-powered threats mount, sources say](<https://www.dawn.com/news/2054751>) — reporting. Checked: 30 Dec 2026, 16:04 CET

## Background — older or undated context

*Earlier or undated items, carried for context only. They are not new reporting.*

### BACKGROUND: A researcher had GPT-6.3 Astra write an image classifier with no neural network, and it beat the one that started the AI boom

*Research · Background — older context*

**Published:** 24 Dec 2026

Background from **24 December**, widely discussed today: Jiayi Weng asked OpenAI's GPT-6.3 Astra to write ordinary code that recognises photos, with neural networks banned. The program got **66.0% of images right on ImageNet**, a standard test. AlexNet, the 2012 network that set off the deep-learning boom, scores 56.5%.

The part that reads a photo is **237 lines of Python**. It compares patches of the picture with 992 patterns learned from the training photos, a technique that came second to AlexNet in 2012. Weng also had the model write players for 57 Atari games; they beat DeepMind's Agent57 in 19 and lost in 37.

In Go, the model won 19% of its games against the Pachi program when it chose each move itself. A Go program it wrote and kept improving **won 75%**, and uses no AI model while playing.

**Caveat:** This is **one person's blog post, not peer-reviewed**, though the code is public. The score is far below modern neural networks, and the Atari comparison uses different starting conditions.

**Community reaction (opinion, not verified fact):**

> “I wonder how much of the improvement comes from overfitting to the specific benchmark.” — [langs on Hacker News](<https://news.ycombinator.com/item?id=51115808>)

> “remind me of the charts in the book "Genetic Programming" by John R. Koza from 1992.” — [mg on Hacker News](<https://news.ycombinator.com/item?id=51115769>)

**Sources:**

1. [Jiayi Weng: Beating Neural Nets with Code](<https://trinkle23897.github.io/beating-neural-nets/>) — primary source. Checked: 30 Dec 2026, 16:06 CET
2. [Hacker News discussion](<https://news.ycombinator.com/item?id=51115249>) — community. Checked: 30 Dec 2026, 16:04 CET

### BACKGROUND: China's Moore Threads shows a chip for training AI and claims to beat an unnamed 'flagship', but its own filing says there are no sales yet

*Industry & policy · Background — older context*

**Published:** 29 Dec 2026

Background from **Tuesday 29 December**: at its developer conference in Beijing, Moore Threads launched the MTT S6000, which it says has three times the AI computing power of its last chip. A machine linking 256 of them does **6% more work than an 'international flagship' system**, the company says, without naming the rival.

In a stock exchange filing the same day, the company said its new products **have brought in no sales revenue** and that it is still discussing needs and orders with key customers, The Next Web reports. It gave no prices or delivery dates and did not say who makes the chip.

Online retailer JD.com said it is testing the S6000. The launch came three days before a US law that will ban sales of Nvidia's Blackwell chips to China.

**Caveat:** The performance figures are **the company's own**, and The Next Web found no independent test. The filing itself was not read.

**Sources:**

1. [The Next Web: Moore Threads unveils AI chip as CEO says US leads 7 to 1 in computing](<https://thenextweb.com/news/moore-threads-ai-chip-s6000-us-china-computing-gap>) — reporting. Checked: 30 Dec 2026, 16:06 CET

## Key patterns (editorial analysis)

- Governments are **moving from advice to ownership and orders**: Seoul buys into an AI company, India's central bank sets compulsory drills, and five US governors ask for shutdown powers.
- The money behind AI chips is **getting harder to trace**: Oracle and Broadcom each disclosed a $15.7 billion loan without saying who is on the other side.
- Attackers who work at machine speed are pushing banks **back to human checks**, at least for now.

## Source coverage

- Engine version: 5.1.2
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- hackernews: ok (32 stories)
- github: ok (5 items)
- dev.to: ok (12 articles)
- reddit: not reached (blocked): HTTP 403 on Reddit requests and HTTP 500 from the public archive, 0 items
- youtube: not searched (yt-dlp not installed on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 5 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- Polymarket not used: blocked in France (ANJ).
- X: 5 posts read via web search + public oEmbed (partial; not a full X search). Two are cited as the account holders' own announcements (Qwen, Arena).
- Reddit not reached (blocked): the engine returned no Reddit items. This is not a quiet Reddit.
- YouTube not searched.
- The window was widened from 05:37 on Wednesday to 16:09 on Tuesday (Paris) for one story, the Oracle loan. This morning's edition left it out because The Information's report is paywalled; the two companies' filings have now been read and confirm the loan itself, though not the reported link to OpenAI's chips.
- The engine finished (exit 0) with evidence from Hacker News, dev.to and GitHub. Most stories came from a scan of news feeds and from web searches, each checked against the pages cited. Two of the 16 news-feed searches and the VentureBeat feed were rate-limited (HTTP 429).
- Read in syndicated copies: Reuters on Chinese banks at CNA and on India's central bank at Dawn. The Chinese police notice is given as the Global Times reports it. Dawn, TechNode, The Korea Times and Hacker News were read once and then refused or delayed a second automatic check; Hacker News comments come from its public search API.
- Google's Gemini code theft (29 December afternoon) is not updated: the Financial Times report that the FBI is investigating is paywalled, the FBI neither confirms nor denies it, and Google still has not said whether the models' weights were taken.
- Considered but not carried: a developer's claim that Claude Opus 5.6 removed features from his project without telling him. It rests on his X post alone; this paper covered the same reported behaviour on 25 and 26 December.
- Also not carried: Anthropic's 30-day data retention for Opus 5.6 (its terms date from 21 December), the OpenAI Foundation's $1 billion in signed grants (announced 23 December) and NRG's $3.2 billion gas plant for a Texas data centre.
- Newsletter leads: Iris's file for 30 December held seven leads, none with a source link. None was verified and none is carried.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟡 HN: 32 stories │ 2,323 points │ 1,515 comments
├─ 👩‍💻 dev.to: 12 articles │ 206 reactions │ 189 comments
├─ 🐙 GitHub: 5 items │ 1 reactions │ 2 comments
---
```
