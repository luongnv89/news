# The AI Gazette — Afternoon edition, Friday 11 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-11-afternoon
- Issued: 11 Dec 2026, 16:19 CET (Paris)
- Reporting window: 10 Dec 2026, 10:00 CET to 11 Dec 2026, 16:17 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-11-morning
- Price: Complimentary

## Editor's note

Ten hours since the morning edition, and no new public frontier model. The lead is Anthropic, which says an unreleased internal model, **Model 7**, crossed the threshold in its own safety policy for AI that speeds up AI research, and that it can no longer call that risk 'low'. OpenAI turned out to have registered its **first mainland China company** in October, a Shanghai supply-chain unit; Meta researchers reconstructed movie clips, sound and dialogue from brain scans; and Google let Gemini in Chrome apply users' saved skills on its own. The window was widened back to Thursday morning, 10 December, to carry three items neither 10 December edition nor this morning's edition ran: Anthropic's risk update, Meta's brain decoder and the Chrome skills update (the last also a newsletter lead). Vendor figures and ratings are labelled as claims.

## The News

### Google lets Gemini in Chrome apply users' saved skills on its own and adds reference files, after people built millions of skills

*Coding & agents · New*

**Published:** 10 Dec 2026, 19:00 CET

Google is rolling out three updates to skills in Gemini in Chrome, the saved instructions people use for repeat tasks on the web. Gemini can now **apply saved skills automatically** when they are relevant to the page and the task; users can add **reference files** to a skill, such as a style guide or a checklist; and they can build a skill by chatting with Gemini, which asks clarifying questions. Google says people have created millions of skills since launch.

Automatic use can be switched on or off for each skill, and Gemini in Chrome asks for confirmation before sensitive actions such as sending an email or adding a calendar event, Google says. Before skills are saved they are scanned by VirusTotal for malicious behaviour, such as prompt injection, and for links to known malware or phishing sites.

Skills can be imported and downloaded in the open SKILL.md format. Google's developer post says Chrome supports up to 100 active skills, that skills may contain only instructions and reference files, not scripts, and that Gemini uses at most one skill per request. The updates are rolling out on Chrome desktop in all regions and languages where Gemini in Chrome is available.

**Analysis — why it matters:** *Analysis: letting the browser assistant pick a skill without being asked moves Chrome from on-demand prompts toward **standing instructions that act on their own**, which is why the confirmation step and the malware scan matter.*

**Caveat:** Google's post dates the update 10 December (18:00 UTC in its feed); it was also an unverified newsletter lead in today's file. Usage figures are Google's own.

**Sources:**

1. [Google: Get more done in Chrome with 3 updates to skills](<https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/>) — primary source. Checked: 11 Dec 2026, 16:15 CET
2. [Chrome for Developers: Build and import agent skills in Gemini in Chrome](<https://developer.chrome.com/blog/skills-in-gemini-in-chrome>) — primary source. Checked: 11 Dec 2026, 16:15 CET

### Anthropic says its unreleased Model 7 crossed its own threshold for AI-driven AI research, and it can no longer call that risk 'low'

*Research · New*

**Published:** 10 Dec 2026

Anthropic published two updates to its August Risk Report, both driven by an unreleased internal model it calls **Model 7**. It says Model 7 crosses its Responsible Scaling Policy threshold for 'Automated R&D in key domains', and it now rates the catastrophic risk from automating AI research and development as **'uncertain' instead of 'low'**: it can no longer confidently say the risk is low, but thinks calling it 'medium' or 'high' would overstate it. Anthropic dates the post 10 December; it reached Hacker News at 01:30 Paris time on 11 December, and this morning's edition did not carry it.

On misalignment, Anthropic keeps its rating at 'low' but says the risk has increased since August, when it thought the evidence suggested 'very low'. It says the change is not based on any internal incident: Model 7 is substantially more capable than the models covered in August, which makes it harder to be confident in its assessments.

The AI R&D update says Model 7 does not fully automate AI research. Its central estimate, from an internal capabilities index it calls AECI, is that the slope of capability progress rose **2.17 times** (95% confidence interval 1.74 to 2.67 times), with a break in the trend around October 2025. Anthropic says it has started to see cases where models develop an improvement on their own from start to finish that is good enough to be used in production, and that substantial further acceleration 'might become technically feasible in the next 3–12 months'.

Security is the main reason given for the new rating. Anthropic repeats that no frontier developer can yet stop the most sophisticated, well-resourced attackers from stealing model weights. Its measures include delaying its next major pretraining run by at least six weeks, **from November 2026 to January 2027** (first reported here on 30 November), an experimental 14-day wait before new frontier models are used for capabilities research, and highly restricted computing clusters it now requires for training and running its most capable models.

Separately, in an interview excerpt CBS released on 10 December ahead of Sunday's 60 Minutes, Dario Amodei said leaders from the traditional technology world do not understand the nature of AI systems. Asked by interviewer Ross Douthat whether he meant 'Jensen Huang and Mark Zuckerberg hypothetically', he replied: 'People like that.'

**Analysis — why it matters:** *Analysis: a lab saying in a formal risk document that its own AI is measurably speeding up its AI research is the situation its safety policy was written for. The stated response is **pacing and security**, not a stop, and Anthropic asks other labs to report on their internal models too.*

**Caveat:** These are **Anthropic's own assessments**, and it says much of the evidence is redacted. Its threshold is double the historical rate of progress; the lower end of its own confidence interval, 1.74 times, is below that. The post carries a date but no time; the Hacker News submission time is used for the window check.

**Community reaction (opinion, not verified fact):**

> “This wording admits a lot of possibilities. It's actually surprisingly loose, as it could capture GPU kernel improvements which I thought had been at the superhuman level for a while already.” — [mike\_hearn on Hacker News](<https://news.ycombinator.com/item?id=50851702>)

> “Maybe Jensen and Mark aren’t AI experts on the same deep technical level as people like Dario, Demis or Ilya, but this seems kinda odd.” — [u/TorturedPoet30 on r/singularity](<https://reddit.com/r/singularity/comments/1yhv7be/dario_says_people_like_jensen_huang_and_mark/19txl1j84p883/>)

**Sources:**

1. [Anthropic: Updating the alignment and AI R&D risk assessments from our August Risk Report](<https://www.anthropic.com/news/risk-report-updates>) — primary source. Checked: 11 Dec 2026, 16:15 CET
2. [Anthropic: AI R&D Risk Update, December 2026](<https://www.anthropic.com/dec-2026-aird-risk-update>) — primary source. Checked: 11 Dec 2026, 16:15 CET
3. [Anthropic: Alignment Risk Update, December 2026](<https://www.anthropic.com/dec-2026-alignment-risk-update>) — primary source. Checked: 11 Dec 2026, 16:15 CET
4. [NDTV Profit: what Dario Amodei said about Jensen Huang and Mark Zuckerberg (read through the Chrome-TLS route)](<https://www.ndtvprofit.com/business/jensen-huang-mark-zuckerberg-dont-understand-ais-complexity-heres-what-anthropic-ceo-dario-amodei-said-12448247>) — reporting. Checked: 11 Dec 2026, 16:16 CET
5. [Hacker News discussion](<https://news.ycombinator.com/item?id=50850547>) — community. Checked: 11 Dec 2026, 16:15 CET
6. [Hacker News comment by mike\_hearn](<https://news.ycombinator.com/item?id=50851702>) — community. Checked: 11 Dec 2026, 16:15 CET
7. [Reddit r/singularity comment (via the Arctic Shift archive)](<https://reddit.com/r/singularity/comments/1yhv7be/dario_says_people_like_jensen_huang_and_mark/19txl1j84p883/>) — community. Checked: 11 Dec 2026, 16:15 CET

### Meta researchers reconstruct the gist of movie scenes, sound and dialogue from 30 seconds of brain scans, in a paper not yet peer-reviewed

*Research · New*

**Published:** 10 Dec 2026, 10:29 CET

Meta's Brain & AI researchers have published **Brain Perception Decoder**, a model that reconstructs continuous video, sound and language from up to **30 seconds of fMRI** recorded while people watch full-length movies. The paper's abstract and an interactive demo went up in a facebookresearch repository whose first commit is dated 10 December.

The authors say the reconstructions are imperfect at the level of pixels, waveforms or words, but often capture **the gist of movie scenes** for individual participants. They say the model outperforms existing decoders on almost all metrics, and that it can find decodable features automatically, such as the number of people on screen, the gender of voices and the topics of dialogue.

The decoder builds on Meta's Universal Brain Model. The repository says the code will be released upon acceptance of the paper, which is listed as a manuscript.

**Analysis — why it matters:** *Analysis: earlier decoders mostly rebuilt still images or short clips from brain activity; this work decodes **video, sound and language together** over half a minute, though only in a scanner and only for what people were watching.*

**Caveat:** The paper is **not yet peer-reviewed** and the code is not released, so the results cannot be checked independently. The performance claims are the authors' own. The decoding works on fMRI of people watching films, not on private thoughts.

**Sources:**

1. [GitHub: facebookresearch/brain-perception-decoder (abstract and README)](<https://github.com/facebookresearch/brain-perception-decoder>) — primary source. Checked: 11 Dec 2026, 16:15 CET
2. [Meta AI demos: Brain Perception Decoder interactive demo](<https://aidemos.atmeta.com/brain-perception-decoder>) — primary source. Checked: 11 Dec 2026, 16:15 CET

### OpenAI registered its first mainland China company in October, a Shanghai supply-chain unit, as it builds hardware, Caijing and Reuters report

*Industry & policy · New*

**Published:** 11 Dec 2026, 13:15 CET

OpenAI has set up its first company in mainland China, a Shanghai unit called **Aolian (Shanghai) Supply Chain Management**, the Chinese business magazine Caijing reported on Friday, citing official registration records, The Next Web reports. An OpenAI spokesperson told Reuters the unit was set up 'to support supply chain operations'.

The company was registered in Shanghai's free trade zone on **12 October**. According to Caijing, citing the corporate data provider Qichacha, it is wholly owned by OAI International, part of OpenAI Group, with registered capital of **500,000 yuan** that it has until 2031 to pay in; OpenAI's vice president of tax and trade is listed as its legal representative.

Its registered business covers software development, supply chain management, imports and exports, procurement and industrial design, and the wholesale and sale of computer hardware, electronics and machinery. ChatGPT and OpenAI's models are still not officially available in mainland China, and nothing in the registration suggests the company will offer them there, The Next Web notes. The registration comes as OpenAI works on consumer devices with former Apple design chief Jony Ive.

**Analysis — why it matters:** *Analysis: OpenAI keeps its products out of China, but building devices runs through Chinese manufacturing, and a **local supply-chain entity** is the practical step that follows.*

**Caveat:** The registration details come from Caijing and Qichacha as reported by The Next Web; this paper did not read the Chinese registry, the Caijing article or the Reuters report directly. The company was registered in October; the news is that it became public on 11 December.

**Community reaction (opinion, not verified fact):**

> “OpenAI has kept mainland China firmly shut out of ChatGPT and its API, and Sam Altman has kept telling Washington that AI is a US-China showdown.” — [smlay (@Smlay\_ero)](<https://x.com/Smlay_ero/status/2131306354564636801>)

**Sources:**

1. [The Next Web: OpenAI sets up first mainland China subsidiary for supply chain work](<https://thenextweb.com/news/openai-first-mainland-china-subsidiary>) — reporting. Checked: 11 Dec 2026, 16:15 CET
2. [smlay on X (read via public oEmbed)](<https://x.com/Smlay_ero/status/2131306354564636801>) — community. Checked: 11 Dec 2026, 16:08 CET

## Key patterns (editorial analysis)

- Labs are now saying their own AI speeds up their AI research: Anthropic puts the rise at **2.17 times** and answers with pacing and tighter security.
- AI companies' physical footprint keeps growing: OpenAI's Shanghai unit exists to source hardware, not to sell ChatGPT in China.
- Assistants are being given standing instructions that act without a prompt, as in Chrome's automatic skills, with confirmation steps as the main guardrail.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (23 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (38 stories)
- github: ok (5 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 4 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its clusters were mostly discussion of US open-weight bills that earlier editions covered; the stories here were found through news feeds, a Hacker News scan of the window and web reads, then checked against primary sources where they exist.
- Window widened: it starts at 10:00 Paris time on Thursday 10 December rather than at the morning edition (05:47 on 11 December), to carry Anthropic's risk update, Meta's brain decoder and Google's Chrome skills update, which neither 10 December edition nor this morning's edition carried. Nothing else in the widened window that earlier editions ran is repeated.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: 4 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches returned status URLs; the posts read were about OpenAI's Shanghai unit, and one is quoted as community reaction. Searches on Anthropic's risk update and MiniMax returned only posts from before the window.
- Read through a non-direct route: NDTV Profit (HTTP 403 to plain requests) was read with scripts/fetch\_source.py's Chrome-like TLS route. Not read: the Caijing article, the Chinese business registry and the Reuters report on OpenAI's Shanghai unit (their facts are cited through The Next Web).
- Newsletter leads from the Iris mail bot (11 December file, 5 leads): the Gemini in Chrome skills update is carried; Google's Gemini minis, OpenAI's Dotmail, ChatGPT's violence interventions and the UK investigation of Meta were carried by earlier editions; the Perfect 'Intelligent Media' video feed could not be checked against a primary source in this run and is left out.
- Considered and not carried: ERCOT's 10 December audit disqualifying 18 large loads in Texas (its filing was not read), the expected GPT-6.3 Astra (only code references; OpenAI has announced nothing), MiniMax limiting M4's strongest abilities to vetted groups (no material change from the 8 December report), and reports that Nvidia and Microsoft are lobbying against open-weight curbs (single paywalled source).
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 23 threads │ 2,070 upvotes │ 3,775 comments
├─ 🟡 HN: 38 stories │ 3,912 points │ 2,285 comments
├─ 👩‍💻 dev.to: 12 articles │ 171 reactions │ 114 comments
├─ 🐙 GitHub: 5 items │ 17 reactions │ 55 comments
├─ 🗣️ Top voices: r/singularity, r/technology, r/OpenAI
---
```
