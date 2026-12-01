# The AI Gazette — Afternoon edition, Tuesday 1 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-01-afternoon
- Issued: 1 Dec 2026, 16:08 CET (Paris)
- Reporting window: 30 Nov 2026, 16:00 CET to 1 Dec 2026, 16:08 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-01-morning
- Price: Complimentary

## Editor's note

Since this morning's edition, **eight verified developments** and **no new frontier model**. Leading: Jensen Huang went before two House committees in a closed-door, sworn interview, and his prepared remarks say he did not believe Alice Huang was a spy and gave her no confidential Nvidia information. Nvidia's Washington GTC brought a space-qualified Vera Rubin system co-designed with SpaceX, a preview of Nemotron 4 Super and a partnership with Cerebras; AWS and Anthropic will put Claude in customers' own data centres. Three governments moved on AI-enabled hacking: Britain blamed AI tools for the attack on its benefits system, Canada warned it may take services offline, and the FBI opened a 90-day defence campaign. Prime Minister Andy Burnham called for a 'Manchester Compact' to keep humans in control of AI, after an AI Security Institute letter on AI building AI; and Apple raised its trade-secret claims against OpenAI to 481. The window was widened back to 16:00 Paris time on 30 November to take in Monday developments that no earlier edition carried.

## The News

### Nvidia previews Nemotron 4 Super, the first of a new open model family due in early 2027, and launches a Model Risk Bench with Microsoft and others

*Models · New*

**Published:** 1 Dec 2026, 11:00 CET

Nvidia said on Tuesday that **Nemotron 4 Super** will be the first model in its new Nemotron 4 open family, **coming in early 2027**, followed by Ultra and Lightning models. It describes a new architecture meant to keep agents fast as context grows, and claims up to 5 times higher throughput across coding, math and multilingual benchmarks. Mistral, Perplexity, Nous Research and others contribute data and agent traces through its Nemotron Coalition.

Available later this month is **Nemotron 3.5 Decision**, an open 8-billion-parameter model for fast choices among set options, such as which tool to call or when to escalate to a larger model. Nvidia also previewed GR00T 2 for robots, Alpamayo 2 Edge for industrial vehicles and a 5-billion-parameter CodonFM model for RNA research.

The new **Model Risk Bench** gathers contributions from Microsoft, Cisco, Hugging Face, MITRE, Scale AI and others to help companies assess model risks such as cybersecurity, data protection, content and bias, and Artificial Analysis aligns its Safety Index to the same risk taxonomy.

**Analysis — why it matters:** *Editorial analysis: Nvidia is positioning its open models as the US answer to Chinese open weights, but the flagship is a preview: **no weights ship today**.*

**Caveat:** Throughput and accuracy figures are **Nvidia's claims**, not independent benchmarks; Nemotron 4 Super is announced, not released.

**Sources:**

1. [NVIDIA Newsroom: NVIDIA Open Models Advance Frontier for Enterprises and Industries](<https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>) — primary source. Checked: 1 Dec 2026, 16:05 CET
2. [NVIDIA Blog: NVIDIA Announces Model Risk Bench to Help Identify and Mitigate Safety Risks](<https://blogs.nvidia.com/blog/open-model-risk-management-framework/>) — primary source. Checked: 1 Dec 2026, 16:05 CET

### AWS and Anthropic will run Claude inside customers' own data centres for the first time, through AWS AI Factories

*Coding & agents · New*

**Published:** 1 Dec 2026, 15:00 CET

Amazon Web Services and Anthropic announced at AWS re:Invent on Tuesday that enterprise customers will be able to **run Claude in their own data centres** for the first time, TechCrunch reports. It will come through AWS AI Factories, a fully managed AWS system installed on the customer's premises, and through Bedrock.

The companies also announced **Claude Managed Agents for Amazon Bedrock**, for running Claude agents inside a customer's own AWS infrastructure. The systems rely on a new version of Amazon's hardware, **Nitro v7**, which AWS says isolates workloads so that neither AWS nor Anthropic can access prompts, outputs or uploaded files; Amazon says this is one reason Anthropic allowed on-premises deployment.

**Analysis — why it matters:** *Editorial analysis: a closed frontier model reaching the most regulated data centres takes away one of the main reasons buyers had for choosing open-weight models.*

**Caveat:** Reported by TechCrunch; **no AWS or Anthropic announcement page was read** before this edition, and pricing, models and availability dates were not given in what was read.

**Sources:**

1. [TechCrunch: AWS is making Anthropic Claude available on-premises for the first time](<https://techcrunch.com/2026/12/01/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/>) — reporting. Checked: 1 Dec 2026, 16:05 CET

### UPDATE: Jensen Huang tells House investigators under oath that he never thought Alice Huang was a spy and gave her no confidential Nvidia information

*Industry & policy · Updated*

**Published:** 1 Dec 2026, 13:12 CET

Update to the 30 November afternoon edition, which reported Nvidia making its GPU location-verification tool mandatory at non-US neoclouds and creating a chief compliance officer role. The new development: Huang, reinstated as Nvidia's chief executive on 23 November, arrived on Capitol Hill on Tuesday for a **closed-door, transcribed interview** with the chairs and ranking members of the House Foreign Affairs Committee and the Select Committee on China, starting at 9 a.m. Eastern time (15:00 Paris).

According to his prepared remarks, reported by NBC News, Huang will say: 'During my interactions with Alice Huang, I did not believe she was a Chinese intelligence asset or a spy, and I never received what is known as a defensive intelligence briefing about her from the U.S. government.' He says he believes he **did not provide sensitive or confidential information** about Nvidia to her, and that he 'made serious mistakes' in his personal life.

The remarks also say Nvidia has complied with export-control and national-security laws and has not sold restricted chips to any customer it believed was diverting them to China. Committee chair Brian Mast said Huang is **under oath**, expected the session to last about seven hours and said a transcript could follow within about 30 hours, after Huang reviews it. The House Intelligence Committee, part of the original request, was dropped from the interview. Huang is due before the **Senate Banking Committee in public on Thursday**.

**Analysis — why it matters:** *Editorial analysis: this is the first time Huang answers Congress directly on the affair that cost, then returned, his job, and the record will be sworn. What he says on chip diversion matters as much for export policy as for Nvidia.*

**Caveat:** The interview is closed; the quotations are from **prepared remarks as NBC News reported them**, not from a transcript. Bloomberg's report on what Huang told the House and its copy of his full statement are paywalled and were not read.

**Sources:**

1. [NBC News: Live updates, Nvidia's Jensen Huang is facing questions from Congress](<https://www.nbcnews.com/politics/trump-administration/live-blog/trump-nvidia-jensen-huang-congress-senate-majority-leader-live-updates-rcna612074>) — reporting. Checked: 1 Dec 2026, 16:05 CET
2. [House Foreign Affairs Committee: Media advisory, Jensen Huang to appear before House Foreign Affairs and Select Committee on CCP](<https://foreignaffairs.house.gov/news/press-releases/media-advisory-jensen-huang-to-appear-before-house-foreign-affairs-and-select-committee-on-ccp>) — primary source. Checked: 1 Dec 2026, 16:05 CET

### Nvidia and SpaceX co-design Kyber Galaxy, a space-qualified Vera Rubin system for orbital data centres, with a first launch planned next year

*Industry & policy · New*

**Published:** 1 Dec 2026, 11:00 CET

At its GTC Washington, D.C. event on Tuesday, Nvidia announced **Kyber Galaxy**, a space-qualified version of its Vera Rubin NVL72 system, co-designed with SpaceX for orbital data centres. Nvidia says it links **72 Rubin GPUs and 36 Vera CPUs** with NVLink and matches the compute density of the ground system in one-third of the size, in a cableless design built for radiation tolerance.

The systems are to be integrated with SpaceX satellites that are fully solar powered in low Earth orbit, cooled by liquid loops and deployable radiators. The Verge, citing CNBC, reports that the companies said on a call they plan to **launch the first Kyber Galaxy system next year**, as part of SpaceX's Starmind constellation. This newspaper reported on 26 November that the FCC had authorised SpaceX to deploy up to 1 million Starmind data-centre satellites.

Elon Musk said in Nvidia's release that 'the most economically compelling place to put compute will be space'. Nvidia also extends its geospatial software (the GeoNeMo toolkit and the cuGeo and cuRF libraries) to orbit.

**Analysis — why it matters:** *Editorial analysis: orbital compute moves from a licence to a named hardware design from the leading GPU maker. Whether it is cheaper than ground data centres is still a claim, not a result.*

**Caveat:** Performance, density and cost statements are **Nvidia and SpaceX claims**; Nvidia's release says the products will be offered on a when-and-if-available basis. The launch timing comes from CNBC as cited by The Verge; CNBC was not read directly.

**Sources:**

1. [NVIDIA Newsroom: NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX](<https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex>) — primary source. Checked: 1 Dec 2026, 16:05 CET
2. [The Verge: Nvidia reveals AI servers designed for SpaceX satellites that will launch next year](<https://www.theverge.com/tech/1047999/spacex-nvidia-gpus-ai-data-centers-space>) — reporting. Checked: 1 Dec 2026, 16:05 CET

### Nvidia and rival Cerebras sign a multiyear deal to split AI inference between GB300 racks and Cerebras wafer-scale systems

*Industry & policy · New*

**Published:** 1 Dec 2026, 11:00 CET

Cerebras and Nvidia announced a **multiyear strategic collaboration** on Tuesday for 'disaggregated' inference: Nvidia GB300 NVL72 racks process the prompt, Cerebras CS-3 systems generate the tokens, and Nvidia's open-source Dynamo software coordinates the two, with key-value cache transfers between them.

The companies say the setup will be **available in Cerebras Cloud this year** and that deployments in customers' data centres have begun. Their 2027 roadmap adds Vera Rubin NVL72 and Cerebras CS-4 and CS-5 systems, and Cerebras is exploring Nvidia's NVLink Fusion interconnect.

**Analysis — why it matters:** *Editorial analysis: the market leader is pairing its GPUs with a competitor's chips rather than competing on every stage of inference, a sign that **fast token generation for agents** is where buyers now push.*

**Caveat:** Speed and throughput-per-megawatt benefits are the companies' claims; no figures were published.

**Sources:**

1. [NVIDIA Newsroom: Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference](<https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference>) — primary source. Checked: 1 Dec 2026, 16:05 CET

### Britain blames AI tools for the attack that took benefits services offline, Canada may pull web services, and the FBI opens a 90-day defence campaign

*Industry & policy · New*

**Published:** 30 Nov 2026

Britain's Work and Pensions Secretary Pat McFadden told the Commons on Monday: 'We believe that this was a **deliberate and malicious attack enabled by AI tools**', The Register reports. The Department for Work and Pensions took online services offline after suspicious activity on Thursday; its notice says it has found no evidence of customer data loss. McFadden ordered **three reviews**, and the government will table an amendment on whether its own services should fall under the Cyber Security and Resilience Bill.

Canada's Office of the Chief Information Officer said on Monday that over several weeks the government had detected unauthorised activity in its networks that 'appears to be the result of malicious cyber threat actors using **AI-enabled tools**', and that it may take some public web pages and services offline while patches are applied. It did not name the attackers or the departments affected.

In the United States, Axios reported on Monday evening that the FBI is launching **Countershift**, a 90-day campaign running to 1 March across all 55 field offices, with CISA and the NSA, to help companies, utilities and local governments defend against faster, AI-driven attacks.

**Analysis — why it matters:** *Editorial analysis: governments are now attributing specific incidents to AI-enabled attackers, not just warning about them. None has yet published how AI was used.*

**Caveat:** The UK and Canada have **not explained how AI was used** or who the attackers were. The Commons record (Hansard) answered HTTP 403 and was not read; McFadden's quotation is as The Register reports it. Canada's statement was read through a web-extraction tool after plain requests timed out, and Axios (HTTP 403 to plain requests) the same way.

**Community reaction (opinion, not verified fact):**

> “This is pretty much war now, isn't it? Look at all the institutions, agencies, and infrastructure that was targeted over the last month.” — [u/thegoldengoober (r/OpenAI)](<https://reddit.com/r/OpenAI/comments/1y9mmfn/uk_pm_andy_burnham_reads_a_letter_he_received/19tftd9b5s51d/>)

**Sources:**

1. [The Register: UK ministers blame AI-assisted hackers for benefits system meltdown](<https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605>) — reporting. Checked: 1 Dec 2026, 16:05 CET
2. [GOV.UK: Temporary disruption to some DWP online services](<https://www.gov.uk/government/news/temporary-disruption-to-some-dwp-online-services>) — primary source. Checked: 1 Dec 2026, 16:05 CET
3. [Treasury Board of Canada Secretariat: Statement from the Office of the Chief Information Officer on cyber threat activity](<https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html>) — primary source. Checked: 1 Dec 2026, 16:06 CET
4. [CBC News: Federal government says it has detected suspected AI-assisted cyberattack](<https://www.cbc.ca/news/canada/federal-government-suspected-ai-cyberattack-9.7442795>) — reporting. Checked: 1 Dec 2026, 16:05 CET
5. [Axios: Exclusive, New FBI program targets AI cyberattacks](<https://www.axios.com/2026/11/30/fbi-program-ai-cyberattacks>) — reporting. Checked: 1 Dec 2026, 16:02 CET

### Burnham calls for a 'Manchester Compact' to keep humans in control of AI, after the AI Security Institute warns that AI is now building AI

*Industry & policy · New*

**Published:** 30 Nov 2026, 16:14 CET

Prime Minister Andy Burnham told Parliament's Liaison Committee on Monday that nations must 'draw a line in the sand' so that **humans always retain control over AI systems**. He proposed four guardrails (human control and intervention, disclosure of risks and incidents, independent verification, and AI kept from bad actors), said Britain will seek a **Manchester Compact** under its G20 presidency next year, and created an AI Cabinet Committee that he will chair.

He released a letter, dated 29 November, from the directors of the AI Security Institute. It says AI companies are now using AI to build their next models and that **current safety techniques have significant limitations**. It cites company-reported figures: OpenAI researchers each direct almost six eight-hour days of agent work per day they work, and Anthropic's models led 26 per cent of its AI R&D work in August, up from under 1 per cent in February. The letter notes these figures are self-reported and unaudited.

AISI's view is that AI in AI research will 'highly likely' speed up progress substantially in 2027, with significant uncertainty. The government says AISI will publish proposed international standards before the next G20 meeting in Miami.

**Analysis — why it matters:** *Editorial analysis: a G7 head of government now frames recursive self-improvement as an agenda item for leaders, a day after Anthropic and OpenAI published their own pacing proposals.*

**Caveat:** The guardrails are proposals for an international agreement, **not law**. The company figures in AISI's letter are self-reported; AISI says how far automation goes is 'highly uncertain'.

**Community reaction (opinion, not verified fact):**

> “This is a very sobering letter. The UK is currently the third biggest country in terms of AI investment and a lot of the basic science is still done in the UK.” — [u/Cultural\_Material\_98 (r/OpenAI)](<https://reddit.com/r/OpenAI/comments/1y9mmfn/uk_pm_andy_burnham_reads_a_letter_he_received/19tfu62osyb9g/>)

**Sources:**

1. [GOV.UK: Prime Minister Andy Burnham, We need to draw a line in the sand, humans must remain in control of AI](<https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai>) — primary source. Checked: 1 Dec 2026, 16:05 CET
2. [AI Security Institute: Letter to Prime Minister Andy Burnham, 29 November 2026 (PDF)](<https://assets.publishing.service.gov.uk/media/6b0d94c4c49f083f621bd8e6/Letter_to_Prime_Minister_Andy_Burnham_from_AI_Security_Institute_29_November_2026.pdf>) — primary source. Checked: 1 Dec 2026, 16:05 CET
3. [The Register: UK prime minister urges global safeguards against losing control of AI](<https://www.theregister.com/ai-and-ml/2026/12/01/uk-prime-minister-urges-global-safeguards-against-losing-control-of-ai/5313631>) — reporting. Checked: 1 Dec 2026, 16:05 CET

### UPDATE: Apple asks to raise its trade-secret claims against OpenAI from 104 to at least 481, pointing at hardware chief Tang Tan

*Industry & policy · Updated*

**Published:** 30 Nov 2026

Update to the 28 November morning edition, which reported OpenAI's counterclaims against Apple. The new development: in a filing on Monday 30 November in federal court in San Jose, Apple sought leave to file an amended complaint that identifies **at least 481 trade secrets**, up from 104, and calls the figure 'the tip of the iceberg', Bloomberg reports.

Apple alleges that **Tang Tan**, a former Apple executive who is now OpenAI's chief hardware officer, transferred tens of thousands of confidential files and his entire work email account from his company MacBook to a personal machine, and tried to conceal it. It says the alleged theft also covered product strategy, costs, sales and personnel information.

Unite.AI reports that the defendants agreed to the filing schedule in a joint stipulation, which still needs **Judge Edward J. Davila's approval**; the trial date would be unchanged.

**Analysis — why it matters:** *Editorial analysis: the case now sits directly on OpenAI's device plans, and a ruling for Apple could restrict hardware built with the disputed information.*

**Caveat:** These are **Apple's allegations**, not court findings; OpenAI and Tan deny stealing trade secrets, and the court has not yet allowed the amendment. The court filing itself was not read; the account comes from Bloomberg (through Yahoo Finance) and Unite.AI.

**Sources:**

1. [Bloomberg (via Yahoo Finance): Apple Alleges OpenAI Stole 481 Secrets, Calls Out Hardware Chief](<https://finance.yahoo.com/technology/ai/articles/apple-alleges-openai-stole-481-005106802.html>) — reporting. Checked: 1 Dec 2026, 16:05 CET
2. [Unite.AI: Apple Seeks to Amend OpenAI Lawsuit with 481 Asserted Trade Secrets](<https://www.unite.ai/apple-seeks-to-amend-openai-lawsuit-with-481-asserted-trade-secrets>) — reporting. Checked: 1 Dec 2026, 16:05 CET

## Key patterns (editorial analysis)

- AI-enabled hacking has moved from forecasts to attributions: Britain and Canada each **blamed AI tools for live incidents** in one day.
- Compute is chasing new places to run: **orbit with SpaceX**, and inside customers' own buildings for Claude.
- Nvidia is opening its stack to partners and rivals at once, from **Cerebras chips to open Nemotron models**.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (20 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (40 stories)
- github: ok (3 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: not searched (no consent-free source configured)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) in about 95 seconds with evidence from Reddit, Hacker News, dev.to and GitHub. Its top clusters were community posts (a crowd-trained model project, a Linux maintainer's complaint about AI-written patches, a resurfaced OpenAI misalignment report, reactions to the labs' pacing statements). This edition's stories were found through a Hacker News scan of the window, Google News RSS queries, publisher feeds, post-engine web supplements and the source pages. Item counts are not counts of verified developments.
- Window: widened back to 16:00 Paris time on 30 November (the previous edition was issued at 05:37 today) to take in Monday developments no earlier edition carried: the Prime Minister's statement and the AISI letter (16:14 Paris), the UK and Canadian statements on AI-enabled attacks, the FBI campaign and Apple's filing. Nvidia's announcements and the AWS-Anthropic news date from today.
- Polymarket not used: blocked in France (ANJ). X not searched. YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial. VentureBeat's feed answered HTTP 429. Missing coverage does not mean nobody discussed these stories.
- Unread or indirect: Bloomberg's report on Huang's House interview and its copy of his statement (paywalled); the Reuters exclusive on Megaspeed's Nvidia deals (Reuters pages cannot be read here); Hansard (HTTP 403); the Apple court filing; CNBC's report on the Kyber Galaxy launch timing. Axios answered plain requests with HTTP 403 and Canada's statement page timed out; both were read through a web-extraction tool, not fetch\_source.py. No AWS or Anthropic announcement page was found before publication.
- Newsletter leads from the Iris mail bot: today's file holds four leads; Rocket's shutdown, Huang's reinstatement and Anthropic's lattice papers ran in earlier editions, and the Black Friday agent-shopping figures were not carried, as in this morning's edition.
- Considered and not carried: a report that President Trump floated a US stake in Nvidia (seen only in a Bloomberg markets headline, paywalled); Malaysia asking the US for Nvidia chip buyer lists (Bloomberg, paywalled); Oxford naming 'slopaganda' its word of the year; Hetzner's EU-hosted inference API; and a resurfaced OpenAI misalignment report (posted in early November).
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 20 threads │ 1,098 upvotes │ 1,608 comments
├─ 🟡 HN: 40 stories │ 1,986 points │ 936 comments
├─ 👩‍💻 dev.to: 12 articles │ 146 reactions │ 85 comments
├─ 🐙 GitHub: 3 items │ 11 reactions │ 20 comments
├─ 🗣️ Top voices: r/singularity, r/OpenAI, r/ClaudeAI
---
```
