# The AI Gazette — Afternoon edition, Thursday 31 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-31-afternoon
- Issued: 31 Dec 2026, 16:10 CET (Paris)
- Reporting window: 31 Dec 2026, 02:01 CET to 31 Dec 2026, 16:10 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-31-morning
- Price: Complimentary

## Editor's note

New York leads this edition: from tomorrow its AI safety law makes the biggest developers **register with the state and report serious incidents within 72 hours**. A researcher shows that Claude's desktop app sent the title of a private chat to an outside fraud-detection company. Two deals show what the AI boom is buying: **$8 billion of power supply for one data centre** in the United States and, according to a Korean newspaper, new Nvidia-funded factories in South Korea. Elon Musk opens Grok 5 to a few testers without publishing scores, and Beijing repeats its warning about thefts through company payment software. There is **no new frontier model on general release**. The window opens at 02:01 for the Grok 5 post. Two background items cover chatbots driving real cars and a request to keep AI-written code out of GNU software.

## The News

### Musk opens Grok 5 to a few testers and says it beats every public model on some Tesla and SpaceX tests, but shows no scores

*Models · New*

**Published:** 31 Dec 2026, 02:01 CET

Elon Musk wrote on X overnight that a test version of **Grok 5** is open to 'a select number of users'. He says it exceeds 'all publicly released frontier models on some real-world Tesla/SpaceX engineering benchmarks'.

He gave **no scores, no rivals' names and no release date**. Tesla North, a news site, believes it is the model he had been calling Grok 4.8, though Musk has not said so. It adds that his own chart on Saturday put that model sixth on a general index, behind Anthropic, OpenAI and Google.

For everyone else, September's **Grok 4.7** is still the newest version.

**Analysis — why it matters:** *The name matters less than the test. **A win on private, in-house tasks** tells outsiders little about how the model does on theirs.*

**Caveat:** The performance claim is **Musk's own and cannot be checked**. He also says the model has improved since the chart he shared.

**Sources:**

1. [Elon Musk on X: Grok 5 beta](<https://x.com/elonmusk/status/2138440381725319215>) — primary source. Checked: 31 Dec 2026, 16:02 CET
2. [Tesla North: Grok 5 Beta Is Here, but Only a Few People Can Try It](<https://teslanorth.com/2026/12/30/grok-5-beta-select-users-musk/>) — reporting. Checked: 31 Dec 2026, 16:06 CET

### UPDATE: From tomorrow, AI giants must tell New York about serious incidents within 72 hours; four of the six biggest have registered

*Industry & policy · Updated*

**Published:** 31 Dec 2026, 13:31 CET

Update to this paper's stories of 11 and 17 November on New York's AI safety law, the RAISE Act. It takes effect on **Friday 1 January**. Developers of the most powerful models with more than $500 million in yearly revenue must register with the state and publish a safety plan.

**Four of the 'big six' have registered** and the other two are 'in the process', the state's director of operations, Jackie Bray, told the news channel NY1. The governor's office will not name them before Friday. It confirmed only that Anthropic has agreed to comply.

Every developer of such models, large or small, must report a critical safety incident **within 72 hours**; California allows 15 days. Fines reach $1 million for a first violation and $3 million for each later one. Not registering costs $1,000 a day.

A similar law starts in Illinois on the same day. It also requires a statement on file with the state, and from 2028 **independent audits**.

**Analysis — why it matters:** *Most promises from AI companies about safety have been voluntary. In New York, **breaking your own published safety plan** can now cost money.*

**Caveat:** The law **counts few events as incidents**: most must involve injury, death or a catastrophe. Incident reports are exempt from the state's public records law. One New York University professor who backs the law as a first step still calls it 'transparency theater to a large extent'.

**Sources:**

1. [New York Department of Financial Services: Digital Safety and Technological Protections, the RAISE Act](<https://www.dfs.ny.gov/digit>) — primary source. Checked: 31 Dec 2026, 16:03 CET
2. [NY1: New laws for New Yorkers to look out for in 2027](<https://ny1.com/nyc/all-boroughs/politics/2027/12/30/new-laws-for-empire-state-to-look-out-for-in-2027>) — reporting. Checked: 31 Dec 2026, 16:06 CET
3. [The Next Web: New York's AI safety law starts on 1 January, with fines of up to $3M](<https://thenextweb.com/news/new-york-ai-safety-law-raise-act-starts>) — reporting. Checked: 31 Dec 2026, 16:06 CET
4. [CASRAI: New York says four of 'big six' AI firms have registered under its safety law](<https://casrai.org/news/new-york-raise-act-four-of-six-ai-firms-registered-list-names-january-2027>) — reporting. Checked: 31 Dec 2026, 16:06 CET
5. [Illinois Emergency Management Agency: Artificial Intelligence Safety Measures Program](<https://iemaohs.illinois.gov/hs/ai-safety-measures-act.html>) — primary source. Checked: 31 Dec 2026, 16:06 CET

### Claude's desktop app sent the title of a man's private health chat to an outside fraud-detection firm, his saved files show

*Industry & policy · New*

**Published:** 31 Dec 2026

AI researcher David Bellamy published files from his Mac on Thursday. One, from 11 September, shows the Claude app sending a request to **Sift, a US company that spots fake accounts**. It carried the title of a chat about a health complaint, his account ID and dozens of details about his computer.

**The text of his messages was not in it.** But Claude names each chat after its subject, so a title can give the topic away. The request went to an address on Anthropic's own domain that leads to Sift's server.

Anthropic names Sift in its public list of suppliers, for fraud and abuse detection. The list does not say what data Sift receives, according to one of three sites that examined the files. All three found **no public reply from Anthropic** on chat titles by Thursday.

This is not the hidden device check, Umber Finch, that this paper covered on 28 and 29 December and that Anthropic has removed. US customers filed a **proposed class action** over that check on Wednesday.

**Analysis — why it matters:** *People tell chatbots things they would not tell a shop. **Even a title can reveal an illness**, and few users know that a third company is in the loop.*

**Caveat:** The published file **documents one request from one computer**. A site that checked its own Mac found December requests with the account ID but no chat titles, so it is unclear whether titles are still sent. No court has ruled on the lawsuit.

**Community reaction (opinion, not verified fact):**

> “I don't understand how this got approved internally at Anthropic” — [personjerry on Hacker News](<https://news.ycombinator.com/item?id=51130564>)

> “But a fraud check doesn't need my chat titles.” — [Niz (@quantkernel)](<https://x.com/quantkernel/status/2138567282590916838>)

**Sources:**

1. [David Bellamy on GitHub: raw Claude Desktop cache evidence](<https://github.com/DavidBellamy/claude-sift-beacon-evidence>) — primary source. Checked: 31 Dec 2026, 16:06 CET
2. [Clash Report: Researcher Says Claude Sent Private Chat Titles to Fraud Firm Sift](<https://clashreport.com/world/articles/researcher-says-claude-sent-private-chat-titles-to-fraud-firm-sift-u04t6hy92d9>) — reporting. Checked: 31 Dec 2026, 16:06 CET
3. [i10X News: Claude chat titles reached fraud detection firm Sift with user IDs](<https://i10x.ai/news/claude-chat-titles-sift-fraud-detection-privacy>) — reporting. Checked: 31 Dec 2026, 16:06 CET
4. [Pasquale Pillitteri: Claude Desktop sends your account ID to Sift, and one user discovered a chat title too](<https://pasqualepillitteri.it/en/news/50976/claude-desktop-sends-your-account-id-to-sift-and-one-user>) — reporting. Checked: 31 Dec 2026, 16:03 CET
5. [Anthropic: Removing a fraud prevention test from Claude](<https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude>) — primary source. Checked: 31 Dec 2026, 16:06 CET
6. [Hall Attorneys: Boswell et al. v. Anthropic, PBC](<https://www.hallattorneys.com/anthropic>) — primary source. Checked: 31 Dec 2026, 16:06 CET
7. [Hacker News discussion](<https://news.ycombinator.com/item?id=51130170>) — community. Checked: 31 Dec 2026, 16:03 CET
8. [Niz on X](<https://x.com/quantkernel/status/2138567282590916838>) — community. Checked: 31 Dec 2026, 16:02 CET

### One data centre, $8 billion of new power supply: US utility Xcel signs a 20-year deal with a tech giant it will not name

*Industry & policy · New*

**Published:** 31 Dec 2026

Xcel Energy, a Minnesota-based utility, has agreed to supply a single data centre for 20 years. It plans about **4,400 megawatts of new generation** for the site, at a cost of roughly $8 billion, it told the US markets regulator.

Xcel would own 3,000 megawatts of that and buy the other 1,400 from other producers. The customer is described only as a **hyperscaler**, the industry's word for the largest cloud companies. Reuters reports that the site is for AI.

The filing says **the customer will pay the extra costs** of serving its demand for the whole contract. A day earlier a rival, NRG Energy, announced a deal of about 1,000 megawatts in Texas.

**Analysis — why it matters:** *Who pays for AI's electricity is a live political fight. Xcel is promising that **the bill goes to the tech company**, not to other customers.*

**Caveat:** Nothing is approved yet: Xcel expects to **ask regulators in 2027**. It does not name the customer, the place or the type of power plants.

**Sources:**

1. [Xcel Energy: Form 8-K, 30 December 2026](<https://www.sec.gov/Archives/edgar/data/0000072903/000007290326000195/xel-20261230.htm>) — primary source. Checked: 31 Dec 2026, 16:02 CET
2. [Reuters via Yahoo Finance: Xcel Energy signs AI data-center power deal with hyperscaler, to invest $8 billion](<https://finance.yahoo.com/energy/articles/xcel-energy-signs-ai-data-113739150.html>) — reporting. Checked: 31 Dec 2026, 16:06 CET

### Nvidia will put 9 trillion won into Samsung factories for a part under every AI chip, a Korean newspaper reports

*Industry & policy · New*

**Published:** 31 Dec 2026

Nvidia plans to spend **9 trillion won (about $6.8 billion)** on production lines at Samsung Electro-Mechanics, a sister company of the phone maker, the Korea Economic Daily reported on Thursday. About 7 trillion would go to its plant in Sejong and 2 trillion to Busan.

The lines make substrates, the layered boards that **connect a chip to the rest of the computer**. The paper says they are in short supply. It expects a contract in January, building work as early as the first quarter and a first new factory running in 2029.

Samsung Electro-Mechanics has already said that Nvidia agreed in October to provide 'large-scale funding' for the two sites and was considering more. **The amount is what is new.**

**Analysis — why it matters:** *Nvidia is paying suppliers years ahead so that **one missing part does not hold up its chips**.*

**Caveat:** The report **cites unnamed industry sources**, and we found no confirmation of the sum by either company. Only the free part of the article was read. It does not say whether the money is a loan, an advance payment or a stake.

**Sources:**

1. [Korea Economic Daily (in Korean, free part): Nvidia to invest 9 trillion won in Samsung Electro-Mechanics substrate facilities](<https://www.hankyung.com/article/202612313542i>) — reporting. Checked: 31 Dec 2026, 16:03 CET
2. [Shanghai Metals Market: summary of the Korea Economic Daily report](<https://news.metal.com/newscontent/VIZOJEO4OELH3KC53YLHWOJIP77NJ4ULIQ7BZTI-korea-economic-daily-nvidia-plans-to-invest-about-9-trillion-won-in-samsung-electro-mechanics-ai-chip-substrates>) — reporting. Checked: 31 Dec 2026, 16:06 CET
3. [Samsung Electro-Mechanics: collaboration with Nvidia strengthened to expand AI infrastructure](<https://www.samsungsem.com/global/newsroom/news/view.do?id=10703>) — primary source. Checked: 31 Dec 2026, 16:06 CET

### UPDATE: China issues a second alert in three days over AI-assisted thefts from company bank accounts, just before a public holiday

*Industry & policy · Updated*

**Published:** 31 Dec 2026

Update to yesterday afternoon's story on Chinese banks bringing back manual payment checks. China's **industry ministry has now issued its own warning**, two days after the police. It says attackers use AI and other tools to break into companies' office and finance software, forge payment orders and take the money.

The new alert tells companies what to do: install updates, keep finance systems **off the public internet**, change passwords regularly and switch off the payment link outside working hours. Criminals often strike on weekends and holidays, the police said on Tuesday, and Friday is a holiday.

**Analysis — why it matters:** *The advice fits any firm whose software can pay by itself: **a link that needs no human** also needs no human to be fooled.*

**Caveat:** **How much AI mattered is not established**: Reuters could not confirm how the hackers used it, according to The Next Web. The ministry names no victims and gives no total.

**Sources:**

1. [China's industry ministry via Eastmoney (in Chinese): risk notice on attacks through bank-enterprise payment links](<https://finance.eastmoney.com/a/202612313969155052.html>) — primary source. Checked: 31 Dec 2026, 16:06 CET
2. [The Next Web: China warns again that AI hackers are stealing from company bank accounts](<https://thenextweb.com/news/china-alert-ai-hackers-company-bank-accounts>) — reporting. Checked: 31 Dec 2026, 16:06 CET

## Background — older or undated context

*Earlier or undated items, carried for context only. They are not new reporting.*

### BACKGROUND: The GNU project asks its programmers to accept no AI-written code while it studies the copyright risk

*Coding & agents · Background — older context*

**Published:** 21 May 2026

Background from **21 May**, widely discussed today: GNU, whose free tools run on most Linux computers, asks its maintainers not to accept code written by AI models for now. The Free Software Foundation is still studying the **copyright questions**.

One worry is that AI output could make a program's copyright invalid. Code already added can stay, but maintainers should **keep the prompts** that produced it and make sure it can still be removed.

**Caveat:** This is **a request, not a ban**, and the page gives no date for a final answer.

**Sources:**

1. [GNU Project: Please Do Not Install Code Generated By LLMs Into GNU Packages](<https://www.gnu.org/philosophy/tentative-no-llm-code.html>) — primary source. Checked: 31 Dec 2026, 16:06 CET
2. [Hacker News discussion](<https://news.ycombinator.com/item?id=51131794>) — community. Checked: 31 Dec 2026, 16:03 CET

### BACKGROUND: A chatbot drove a real Tesla round a cone course with no driving training. It took up to 49 minutes; a person needed three

*Research · Background — older context*

**Published:** 16 Nov 2026

Background from **16 November**, back in the news after an Axios report on Wednesday. In a test called DrivingBench, eight general AI models steered a Tesla Model 3 round cones in an empty car park. They saw camera pictures and sent commands for steering and speed. A human sat ready to brake.

Only Google's **Gemini 4 Carbon** finished both courses, in five of its six trials. It took 26 to 49 minutes each time, stopping to think. A person using the same controls finished the first course in just under three minutes, but failed to finish the second in three tries.

**Caveat:** These are **a few trials by a small team**, on closed courses at very low speed. The authors say neither chatbots nor the robot models they also tested are good drivers yet.

**Sources:**

1. [DrivingBench: v2 report](<https://drivingbench.com/report/v2/>) — primary source. Checked: 31 Dec 2026, 16:06 CET
2. [DrivingBench: blog, with release dates](<https://drivingbench.com/blog/>) — primary source. Checked: 31 Dec 2026, 16:06 CET
3. [Axios: AI models are teaching themselves to drive real cars](<https://www.axios.com/2026/12/30/ai-language-models-drive-car-test>) — reporting. Checked: 31 Dec 2026, 16:03 CET

## Key patterns (editorial analysis)

- Rules for AI companies are now arriving **state by state**: New York and Illinois both start on the same day.
- The AI boom is locking in its supplies years ahead: **20 years of power** for one site, a factory due in 2029 for one chip part.
- Two stories today turn on **automatic links nobody watches**: an app that reports to a third company, and software that pays by itself.

## Source coverage

- Engine version: 5.1.2
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- hackernews: ok (29 stories)
- github: ok (5 items)
- dev.to: ok (12 articles)
- reddit: not reached (blocked): search and listings refused, HTTP 500 from the public archive, 0 items
- youtube: not searched (yt-dlp not installed on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 6 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- Polymarket not used: blocked in France (ANJ).
- X: 6 posts read via web search + public oEmbed (partial; not a full X search). Elon Musk's is cited as his own announcement and one is quoted as a community reaction.
- Reddit not reached (blocked): the engine returned no Reddit items. This is not a quiet Reddit.
- YouTube not searched.
- The window was widened from 05:35 to 02:01 on Thursday (Paris) for one story, Elon Musk's Grok 5 announcement, which this morning's edition did not carry. Xcel's filing was accepted at 02:49 and reported by Reuters at 12:37.
- The engine finished (exit 0) with evidence from Hacker News, dev.to and GitHub. Most stories came from a scan of news feeds, a Hacker News scan and web searches, each checked against the pages cited. Three of the 16 news-feed searches and the VentureBeat feed were rate-limited (HTTP 429).
- Paywalled: the rest of the Korea Economic Daily article, and The Information on smugglers who say a South Korean data centre was burned to hide Nvidia servers sold to China. That story is not carried: other outlets say The Information could not verify the fire.
- Axios, the New York regulator, the Korea Economic Daily and Pasquale Pillitteri's site refused a direct request and were read through a web reading service. Hacker News comments come from its public search API. Anthropic's supplier list was not opened in full; two sites that read it are cited.
- Considered but not carried: two Chinese releases of 30 December, Ant Group's LLaDA3.0-Air-Preview (an open 124-billion-parameter preview that its makers say answers about three times faster) and Xiaomi-Robotics-2 (weights not yet out); and Google's doubling of Gemini 3.8 and 3.6 Flash API prices on 1 January, listed on its price page since the autumn.
- Also not carried: Microsoft AI chief Mustafa Suleyman's predictions for 2027 and calls by Senator Chuck Schumer for an AI law. Eight AI companies promised to have outside safety assessors in place by today; no company list was found by press time.
- Newsletter leads: Iris's file for 31 December held eight leads, none with a source link. Three were already covered (SpaceX and Claude, the Gemini theft, OpenBMB's voice model) and none of the others is carried.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟡 HN: 29 stories │ 1,950 points │ 1,491 comments
├─ 👩‍💻 dev.to: 12 articles │ 101 reactions │ 65 comments
├─ 🐙 GitHub: 5 items
---
```
