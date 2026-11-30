# The AI Gazette — Afternoon edition, Monday 30 November 2026

*Models, machines, and matters of consequence*

- Issue: 2026-11-30-afternoon
- Issued: 30 Nov 2026, 16:08 CET (Paris)
- Reporting window: 30 Nov 2026, 05:38 CET to 30 Nov 2026, 16:06 CET
- Timezone: Europe/Paris
- Previous issue: 2026-11-30-morning
- Price: Complimentary

## Editor's note

Since this morning's edition, **six verified developments** and **no new frontier model**. Leading: Dario Amodei says Anthropic has pushed the pretraining of its next model back by at least six weeks, to January, and sets out five principles for frontier AI law, including a waiting period before a new model may help improve its successors. Nvidia, its chief executive back in place, expands its export-control compliance programme; AWS adds AI-native documents, spreadsheets and slides to its Quick workspace; Reflection AI releases open safeguards for its open-weight Beam model and asks NIST for open-model standards; OpenAI asks a Delhi court to rule that Indian copyright law cannot reach training done abroad; and Google lets users keep Search history on while opting out of generative-AI training.

## The News

### Reflection AI releases open safeguards and a safety benchmark for its open-weight Beam model, and asks NIST to write open-model safety guidance

*Models · New*

**Published:** 30 Nov 2026

Reflection AI, maker of the 501-billion-parameter open-weight model Beam, published on Monday a set of safety tools under its **Project Iris** initiative: the Iris Safety Evaluations benchmark, with prompts, judging rubric and scoring code on Hugging Face and GitHub, and two safeguards whose weights it is releasing.

The **Iris Cyber Probe** is a 350,000-parameter monitor that reads Beam's internal activations to flag cyber misuse during generation and can steer the model or halt it; it runs inside the SGLang and vLLM inference engines. Reflection says that on its internal test set it **flags 93.1% of harmful agent sessions at a 5% false-positive rate**, wrongly flags 0.56% of benign coding sessions and costs 0.8% of throughput. The second safeguard, Iris Content Guard, is a 28.7-billion-parameter classifier (3.2 billion active) that scores whole conversations and runs on one 80 GB H100.

In a separate post the company asks the **National Institute of Standards and Technology** to develop voluntary safety best practices for open-weight models, building on its AI Risk Management Framework, and asks Congress to direct and fund that work. Reflection says it will contribute its frameworks and evaluation data to a NIST-led process and adopt the resulting standard.

**Analysis — why it matters:** *Analysis: open-weight releases can have their safeguards removed by anyone who downloads them, so tooling that deployers can inspect and run themselves is one of the few safety levers that travels with the model. The NIST request also puts an American open-model maker on record for voluntary, not mandatory, rules.*

**Caveat:** The detection figures are **Reflection's own, on its internal test set**, labelled partly by an LLM judge; the probe covers cyber misuse only so far, and no independent replication has been published.

**Sources:**

1. [Reflection: Building resilient frontier open intelligence: Releasing our safeguards and evaluations](<https://reflection.ai/blog/iris-safety-release>) — primary source. Checked: 30 Nov 2026, 16:06 CET
2. [Reflection: Iris Cyber Probe, monitoring activations for real-time detection of cyber misuse](<https://reflection.ai/blog/iris-cyber-probe>) — primary source. Checked: 30 Nov 2026, 16:06 CET
3. [Reflection: Why NIST should develop guidance for open-weight model safety](<https://reflection.ai/blog/why-nist-should-develop-guidance-for-open-weight-model-safety>) — primary source. Checked: 30 Nov 2026, 16:06 CET
4. [Hugging Face: reflection/Iris-Cyber-Probe](<https://huggingface.co/reflection/Iris-Cyber-Probe>) — primary source. Checked: 30 Nov 2026, 16:06 CET

### AWS adds Quick Docs, Sheets and Slides, office apps in which AI agents edit alongside people, with previews from December

*Coding & agents · New*

**Published:** 30 Nov 2026, 09:01 CET

Amazon Web Services announced **Quick Docs, Quick Sheets and Quick Slides** on Monday, documents, spreadsheets and presentations added to AWS Quick, its AI workspace for businesses. AWS says agents in the apps can keep data up to date, leave and answer comments and make tracked edits, and that the agent has its own cursor so people can see where it is working.

**Quick Docs enters preview in December**; Quick Sheets and Quick Slides follow in preview in **January 2027**. AWS says the technology behind Quick Docs is already used by more than 150,000 Amazon employees a month, and that Quick Sheets supports more than 500 common spreadsheet functions and pivot tables.

The same announcement adds an industry catalogue of connectors, agents, skills and plugins in preview for seven sectors, a link that lets Quick hand tasks to Amazon's Kiro coding agent, proactive suggestions and a voice mode, and a plan with HP to offer Quick on select HP AI PCs in 2027, splitting work between the cloud and the device. AWS marketing chief Julia White told Bloomberg the apps were built with help from AI coding agents, The Verge reports.

**Analysis — why it matters:** *Analysis: Amazon is challenging Microsoft's and Google's office suites, as TechCrunch and The Verge put it, by designing the apps around agents rather than adding a chatbot to existing apps. Whether firms move documents off Word and Excel is untested; the apps import and export Microsoft formats, The Verge reports.*

**Caveat:** Previews only: **no pricing or general-availability date** has been given, and The Verge says Amazon has not yet said whether the apps will be limited to AWS customers.

**Sources:**

1. [About Amazon: AWS Quick, one AI workspace for work](<https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work>) — primary source. Checked: 30 Nov 2026, 16:06 CET
2. [TechCrunch: Amazon launches AI-native Docs, Sheets and Slides to challenge Microsoft and Google](<https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/>) — reporting. Checked: 30 Nov 2026, 16:06 CET
3. [The Verge: Amazon launches AI office apps to challenge Microsoft and Google](<https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides>) — reporting. Checked: 30 Nov 2026, 16:06 CET

### Amodei says Anthropic has delayed pretraining its next model by at least six weeks, and proposes a legal waiting period before new models can improve their successors

*Industry & policy · New*

**Published:** 30 Nov 2026

Anthropic chief executive Dario Amodei published 'We Must Pace the Frontier, Part 2' on his personal site on Monday. In it he says Anthropic **delayed the pretraining of its next model** by at least six weeks, **from November to January**, mainly to improve the security of its model weights and the quality of the model's alignment, and that it will extend the delay if it is not satisfied with that progress by January.

Amodei writes that the delay was not caused by any safety or security incident or by a credible concern that one had occurred. He also says Anthropic **recently paused the general release of new frontier models**, pushing back some launches until its misuse classifiers improve, and delayed full internal deployment of a frontier model while testing and monitoring continued. Smaller-scale internal research has not been paused.

The essay lists the work done during the delay: dozens of technical staff moved from the RL, pretraining and inference teams to alignment, security, monitoring and safeguards, with **more than 100 more now moving**; highly restricted computing clusters for the most sensitive models; and **more than 18,000 security issues found and fixed** in Anthropic's internal systems. Anthropic will also trial a **14-day waiting period**: for the first 14 days after training a model that advances the frontier, it will not use that model for research aimed at making future models more capable.

The policy half proposes five principles for frontier AI legislation: risk assessments before training or internal deployment of a new frontier model; mandatory testing by government agencies or licensed third parties, with power to block releases and internal training runs; embedded evaluators with employee-like access; a **60-to-90-day waiting period** as a 'speed limit' on recursive self-improvement; and a qualified agency that could block models that reach capability thresholds without matching safety and security. He says a federal law should be a floor, with states free to go further, and that it should not weaken tort liability.

Background: Amodei's first essay, 'We Must Pace the Frontier', appeared in September and proposed embedded evaluators, government-industry coordination on pace and safety talks with China; Part 2 says Anthropic has since begun working with embedded evaluators. Anadolu Agency reported the delay on Monday afternoon.

**Analysis — why it matters:** *Analysis: a frontier lab saying it has held back its own next pretraining run, with a date attached, is a concrete commitment rather than a principle, and the **14-day self-imposed wait** is a first working version of the 'speed limit' it asks lawmakers to impose. How much the delay costs Anthropic, and whether rivals follow, cannot be checked from outside.*

**Caveat:** **These are Anthropic's own statements**; no outside party has verified the delay, the staff moves or the 18,000 figure. The essay page carries only 'November 2026'; Monday 30 November is the date of Amodei's own post announcing it and of the first reports. Most of the measures are described as experiments, not permanent commitments.

**Community reaction (opinion, not verified fact):**

> “Just difficult to take anything seriously from these frontier lab people.” — [par (Hacker News)](<https://news.ycombinator.com/item?id=50699726>)

> “I somehow feel like I'm reading the writing of an attorney rather than a technologist.” — [sebmellen (Hacker News)](<https://news.ycombinator.com/item?id=50699738>)

**Sources:**

1. [Dario Amodei: We Must Pace the Frontier, Part 2](<https://darioamodei.com/post/we-must-pace-the-frontier-part-2>) — primary source. Checked: 30 Nov 2026, 16:06 CET
2. [Dario Amodei: We Must Pace the Frontier (September essay)](<https://darioamodei.com/post/we-must-pace-the-frontier>) — primary source. Checked: 30 Nov 2026, 16:06 CET
3. [Anadolu Agency: Anthropic delays training next AI model by at least 6 weeks over safety](<https://www.aa.com.tr/en/science-technology/anthropic-delays-training-next-ai-model-by-at-least-6-weeks-over-safety/4143050>) — reporting. Checked: 30 Nov 2026, 16:06 CET
4. [Hacker News: comment on We Must Pace the Frontier, Part 2](<https://news.ycombinator.com/item?id=50699726>) — community. Checked: 30 Nov 2026, 16:06 CET
5. [Hacker News: comment on We Must Pace the Frontier, Part 2 (second)](<https://news.ycombinator.com/item?id=50699738>) — community. Checked: 30 Nov 2026, 16:06 CET

### UPDATE: Nvidia will require its location-verification tool for GPUs at non-US neoclouds and creates a chief compliance officer role

*Industry & policy · Updated*

**Published:** 30 Nov 2026, 15:00 CET

Update to this morning's edition, which reported Gigabyte tracing the Blackwell rack found in Shanghai to a Malaysian customer and the White House saying controls would tighten if China got the chips. The new development: on Monday afternoon Nvidia announced an **expansion of its national security and export control compliance programmes**, quoting Jensen Huang as President and CEO.

Nvidia says it will **require Fleet Intelligence for non-US neocloud providers**, a tool it introduced in 2025 that lets customers verify the identity and location of their GPUs for audits by the US Bureau of Industry and Security; it says the tool now covers more than 100,000 data-centre GPUs. It will keep carrying out post-shipment checks at customer sites, and says it is applying the Commerce Department's new remote-access rules worldwide and supports legislation to put them on a statutory footing.

The company is also creating a **chief compliance officer** reporting to the CEO and the board, for which it is evaluating outside candidates; moving its chief security officer to report directly to the CEO; and naming a new vice president for global intelligence and national security to lead a team that will assess national-security risk in products, services and customers. These build on the board's National Security and Export Control Oversight Committee, created on 17 November.

**Analysis — why it matters:** *Analysis: requiring a location-verification tool for overseas cloud providers is the first concrete step Nvidia has named against the kind of diversion the Shanghai rack points to, days before Huang is due before the Senate Banking Committee on 3 December.*

**Caveat:** **These are Nvidia's own commitments**; the release gives no date by which Fleet Intelligence becomes mandatory and does not say how many neocloud GPUs it does not yet cover. It does not mention the Shanghai rack or Megaspeed.

**Sources:**

1. [NVIDIA Newsroom: NVIDIA Announces Expanded National Security and Export Controls Compliance Programs](<https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs>) — primary source. Checked: 30 Nov 2026, 16:06 CET
2. [NVIDIA Newsroom: Board of Directors Establishes National Security and Export Control Oversight Committee](<https://nvidianews.nvidia.com/news/nvidia-board-of-directors-establishes-national-security-and-export-control-oversight-committee>) — primary source. Checked: 30 Nov 2026, 16:06 CET

### OpenAI asks the Delhi High Court to rule that Indian copyright law cannot cover AI training done on servers abroad, Reuters reports

*Industry & policy · New*

**Published:** 30 Nov 2026, 09:41 CET

OpenAI has asked the Delhi High Court to rule that **India's copyright law cannot cover AI training done on servers abroad**, Reuters reported on Monday. Its filing, dated 21 November and first reported now, challenges part of a July ruling in the copyright suit brought by the Indian news agency ANI.

In July the judge held that OpenAI's use of ANI's content to train ChatGPT was protected by a fair-dealing exemption for research, but that Indian copyright law applied because the content was accessed from India. OpenAI wants that second finding overturned. 'The training claim admittedly concerns acts occurring entirely outside the territory of India,' it said in the filing, according to Reuters.

ANI told Reuters that training starts with taking content from its website in India, so Indian law applies. The **appeal is due to be heard on 5 December**. Reuters, which holds a 26% interest in ANI, says it is not involved in the agency's business.

**Analysis — why it matters:** *Analysis: the case asks whether publishers can sue where a chatbot is used or only where its model is trained. A win for OpenAI in one of ChatGPT's largest markets would make it harder for Indian publishers to challenge offshore training in Indian courts.*

**Caveat:** Read through Reuters' report (syndicated on Yahoo); the filing itself was not seen. OpenAI had not commented to Reuters.

**Sources:**

1. [Reuters via Yahoo News: OpenAI asks Indian court to rule copyright law cannot cover overseas AI training](<https://www.yahoo.com/news/politics/articles/openai-asks-indian-court-rule-084122736.html>) — reporting. Checked: 30 Nov 2026, 16:06 CET
2. [TNW: OpenAI challenges Indian copyright ruling over AI training done abroad](<https://thenextweb.com/news/openai-india-copyright-overseas-ai-training>) — reporting. Checked: 30 Nov 2026, 16:06 CET

### Google lets users keep Search Services History on while opting out of having it used to train generative AI models

*Industry & policy · New*

**Published:** 30 Nov 2026

Google announced on Monday a new setting that lets users **keep Search Services History on and opt out** of having their future activity in Search services, including Google Search, Maps and Shopping, used to **train generative AI models**. The setting will roll out globally over the coming months and is managed from the Search Services History settings page, Google says.

**Analysis — why it matters:** *Analysis: separating Search history from model training lets users keep a personalised history without their future Search, Maps and Shopping activity feeding Google's generative models, which Google itself describes as more granular control over their data.*

**Caveat:** The post covers **future activity only** and gives no rollout date for individual countries; it does not say whether past activity already used for training is affected.

**Sources:**

1. [Google: We're rolling out a new model training control for Search Services History](<https://blog.google/products-and-platforms/products/search/search-services-history-controls/>) — primary source. Checked: 30 Nov 2026, 16:06 CET

## Key patterns (editorial analysis)

- Pacing moved from essay to schedule: Anthropic names **a January start for its next pretraining run** and a 14-day internal wait.
- Export-control compliance is becoming product: Nvidia will **make location verification a condition for overseas neoclouds**.
- Open-weight safety is shipping as inspectable tools, with Reflection asking for **voluntary NIST standards** rather than mandatory rules.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (19 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (38 stories)
- github: ok (3 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: not searched (no consent-free source configured)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its top clusters were commentary and community posts (an essay on AI ability, a crowdsourced P versus NP agent project, Belgium's halt of a Google data centre, North Korea's chatbot). This edition's stories were found through a Hacker News scan of the window, Google News RSS queries, publisher feeds, post-engine web supplements and the source pages. Item counts are not counts of verified developments.
- Window: from this morning's edition (30 November, 05:38 Paris time) to 16:06. Not widened.
- Polymarket not used: blocked in France (ANJ). X not searched. YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial. Three Google News queries and VentureBeat's feed answered HTTP 429, and DeepMind's feed did not parse. Missing coverage does not mean nobody discussed these stories.
- Unread: Reuters pages are not readable from this machine, so Reuters' OpenAI-ANI report was read through its Yahoo syndication; Bloomberg's and CNBC's interviews with AWS executives were not read and are cited only as The Verge reports them. Amodei's own post on X announcing the essay was used only to date it.
- Newsletter leads from the Iris mail bot: today's three leads were checked. Anthropic's statement on degraded answers in June ran on 28 November, OpenAI's protein-design claim on 25 November, and firecrawl appears in GitHub Trending; none was carried again.
- Considered and not carried: Queensland's pause of the Anthropic-anchored Western Downs data-centre application (gazetted on 27 November, first reported before this window), Google halting its Belgian data-centre works (reported 29 November), Concordia AI's DeepSeek V4 Pro safety evaluation (27 November), Alibaba's Qwen-Audio-3.1-Live (23 November), a new account of OpenAI's counterclaims against Apple (carried 28 November) and the AI-written nvdriver project (created 27 November).
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 19 threads │ 7,267 upvotes │ 2,401 comments
├─ 🟡 HN: 38 stories │ 1,247 points │ 589 comments
├─ 👩‍💻 dev.to: 12 articles │ 133 reactions │ 85 comments
├─ 🐙 GitHub: 3 items │ 9 reactions │ 12 comments
├─ 🗣️ Top voices: r/technology, r/artificial, r/singularity
---
```
