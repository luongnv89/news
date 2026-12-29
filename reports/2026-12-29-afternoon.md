# The AI Gazette — Afternoon edition, Tuesday 29 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-29-afternoon
- Issued: 29 Dec 2026, 16:09 CET (Paris)
- Reporting window: 28 Dec 2026, 14:30 CET to 29 Dec 2026, 16:09 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-29-morning
- Price: Complimentary

## Editor's note

Google leads this edition: it says **an attacker copied code from two Gemini 4 models** on 24 and 25 December, and it has not said whether that includes the models' weights. An anonymous author has posted **18 million lines of machine-readable proof** claiming one of mathematics' great prizes, and the checks are still running. Wyoming declared an emergency after attacks its officials say were helped by AI. AI equipment helped push the US goods deficit to a record, Sand AI opened a large video model under strict terms, and Ant Group's robot company raised 6 billion yuan. All six news stories are new to this paper; there is no new frontier model. The window opens at 14:30 on Monday, to include three developments that this morning's paper missed.

## The News

### Sand AI opens the weights of MAGI-2, a 482-billion-parameter model that makes video with sound, but companies need permission even to test it

*Models · New*

**Published:** 28 Dec 2026, 16:57 CET

Sand AI has published the weights of **MAGI-2**, a model that generates video and its soundtrack together, from a text prompt, a first image, or reference images, clips and audio. It has **482 billion parameters**, about 27 billion of them active at a time, and makes 540p or 720p video with stereo sound.

Running it is a data-centre job. The model card asks for **eight graphics processors with about 240 GB of memory each**, and the main file set is 965 GB. Support added on Tuesday for the vLLM-Omni software offers compressed versions for cards with 80 GB or more.

The licence is the bigger limit. Non-commercial use is free, but **any use by a for-profit organisation needs a written licence**, internal evaluation included. MAGI-2 and its output may not be used to train other models without permission. GPUJournal notes that Sand AI's preview version in August came under the permissive Apache 2.0 licence, and that a hosted MAGI-2 launched on 24 November.

**Analysis — why it matters:** *Analysis: researchers get a large model that produces picture and sound in one pass, which they can inspect and adapt. For businesses it is **a downloadable demo, not an open alternative**: the terms, more than the hardware, decide who can use it.*

**Caveat:** The specifications come from Sand AI's own model card. **We found no independent quality test** of the released weights and did not run them.

**Sources:**

1. [Hugging Face: sand-ai/MAGI-2 model card](<https://huggingface.co/sand-ai/MAGI-2>) — primary source. Checked: 29 Dec 2026, 16:07 CET
2. [GitHub: SandAI-org/MAGI-2 inference code](<https://github.com/SandAI-org/MAGI-2>) — primary source. Checked: 29 Dec 2026, 16:07 CET
3. [GPUJournal: Sand AI releases the MAGI-2 weights](<https://gpujournal.ai/story/sand-ai-magi-2-open-weights-dec-28>) — reporting. Checked: 29 Dec 2026, 16:07 CET

### An anonymous author posts 18 million lines of Lean claiming to prove Langlands reciprocity and the Grand Riemann Hypothesis; four of eight computer checks have passed

*Research · New*

**Published:** 29 Dec 2026

An anonymous GitHub account called constantterm published a repository at 07:10 Paris time claiming **Langlands reciprocity for GL(n) over number fields** and the Grand Riemann Hypothesis, among other results. The proofs are written in Lean, a language that lets a computer check each step. There is no paper, only a short note signed 'anonymous'.

Roughly, Langlands reciprocity is a dictionary: it says patterns found in the solutions of equations match those of highly symmetrical functions. Andrew Wiles's proof of Fermat's Last Theorem used one small part of it. The Grand Riemann Hypothesis extends the famous 1859 conjecture to a vast family of related functions.

Andrew Sutherland of MIT is testing the code on an isolated machine. His page, last updated at 07:34 Paris time, lists **four of eight checks passed**, two still running and two with no verdict because the 99.7 GB file was too large for one checker. **Nothing has been rejected.**

On Christmas Day the mathematician John Baez had named this same pair, reciprocity plus Grand Riemann, as the first of his 'post-millennium problems', updated versions of mathematics' Millennium Prize Problems. This paper reported on 28 December on OpenAI's claim to a related prize problem, the Birch and Swinnerton-Dyer formula.

**Analysis — why it matters:** *Analysis: if it holds, a central goal of modern number theory was reached by **someone who has not given a name** and left no explanation. Checking that such code is valid is becoming routine. Checking that it says what its title claims, and learning why it is true, is still human work.*

**Caveat:** **This is a claim, not an accepted proof.** Sutherland writes that his checks do not answer whether the statements 'say what their names suggest', and those statements rest on 37,779 lines of definitions. The repository does not say who wrote it or whether AI was used. Even if correct, it covers GL(n), not the whole Langlands program.

**Community reaction (opinion, not verified fact):**

> “only referee that matters is the lean checker, two commits in the whole repo though” — [dnsbit3 on Hacker News](<https://news.ycombinator.com/item?id=51103961>)

**Sources:**

1. [GitHub: constantterm/gln repository](<https://github.com/constantterm/gln>) — primary source. Checked: 29 Dec 2026, 16:07 CET
2. [Andrew Sutherland, MIT: Verification files for Lean proofs of Langlands reciprocity](<https://math.mit.edu/~drew/gln/>) — primary source. Checked: 29 Dec 2026, 16:07 CET
3. [OfficeChai: Anonymous GitHub upload claims proof of Langlands reciprocity](<https://officechai.com/ai/anonymous-github-upload-claims-proof-of-langlands-reciprocity-a-core-part-of-maths-grand-unified-theory/>) — reporting. Checked: 29 Dec 2026, 16:07 CET
4. [John Baez: Post-Millennium Problem 1](<https://johncarlosbaez.wordpress.com/2026/12/25/>) — reporting. Checked: 29 Dec 2026, 16:07 CET
5. [Hacker News discussion](<https://news.ycombinator.com/item?id=51102377>) — community. Checked: 29 Dec 2026, 16:07 CET

### Google says an attacker copied code from two Gemini 4 models over Christmas, and does not say whether the models' weights were taken

*Industry & policy · New*

**Published:** 29 Dec 2026, 15:00 CET

Google said on Tuesday that someone broke into a cloud testing environment hosting Gemini models on 24 and 25 December and **obtained copies of code from versions of Gemini 4 Hydrogen and Gemini 4 Carbon**. It says the attacker exploited 'a vulnerability involving an employee credential', and that its security teams have since blocked the access.

Alphabet, Google's parent, reported the intrusion to the US markets regulator the same day under **Item 1.05 of Form 8-K**, the heading for material cybersecurity incidents. Google is working with law enforcement to identify the attacker.

The company says it sees **no signs of model tampering, insider involvement** or access to customer, user or training data, and no indication that the attacker reached other models, including unreleased ones. Its products are running normally, it says.

Google describes both models as widely available. This paper reported on 29 October that Carbon, pitched at security work, went first to vetted cyber defenders; Hydrogen, a cheaper model for coding and agents, followed on 13 November.

**Analysis — why it matters:** *Analysis: the missing detail decides how serious this is. **Weights are the trained model itself**, and a copy could be run without Google's safeguards or its account checks. Source code alone would reveal methods, but not hand over a working model.*

**Caveat:** Everything known comes from Google's post and Alphabet's filing. **Neither defines 'code'**, says how much was copied, when the intrusion was found, or who did it. The limits on the damage are Google's own findings, and the investigation is still open.

**Community reaction (opinion, not verified fact):**

> “they really, really need to explicitly say something like "No weights were exfiltrated" or "Weights were exfiltrated."” — [jephs on Hacker News](<https://news.ycombinator.com/item?id=51104159>)

**Sources:**

1. [Google: Unauthorized exfiltration from a testing environment](<https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/>) — primary source. Checked: 29 Dec 2026, 16:07 CET
2. [SEC: Alphabet Form 8-K, Item 1.05, filed 29 December 2026](<https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm>) — primary source. Checked: 29 Dec 2026, 16:07 CET
3. [Yahoo Finance: Google says hacker stole code from two Gemini AI models](<https://finance.yahoo.com/technology/article/google-says-hacker-stole-code-from-two-gemini-ai-models-143905984.html>) — reporting. Checked: 29 Dec 2026, 16:07 CET
4. [The Verge: Google says a hacker stole code from its AI testing environment](<https://www.theverge.com/tech/1063227/google-says-a-hacker-stole-code-from-its-ai-testing-environment>) — reporting. Checked: 29 Dec 2026, 16:07 CET
5. [Hacker News discussion](<https://news.ycombinator.com/item?id=51104011>) — community. Checked: 29 Dec 2026, 16:07 CET

### Wyoming declares a state of emergency after cyberattacks took personal data, and says AI helped the attackers in two of the four

*Industry & policy · New*

**Published:** 28 Dec 2026

Governor Mark Gordon signed an executive order on Monday declaring a **state of emergency over four cyber incidents** in December. Some personal information about state employees and members of the public was taken, mainly in an attack at 2 a.m. on 25 December, officials told a press conference.

Jeff Clines, the state's chief information officer, said the attacks of **20 and 25 December were assisted by artificial intelligence**, judging by their sophistication and speed, and tried to steal machine keys used for encryption. The state says it has seen no ransomware.

Five National Guard members and a team from the federal cyber agency CISA are helping. The state's incident page says the activity is part of 'a sustained nationwide campaign targeting state web applications'. Several sites, including the governor's own, are offline while applications are rebuilt; payroll and retirement systems are working.

This paper reported on 12 December on Maryland's emergency over AI-driven attacks and on a presidential order for federal agencies to secure exposed systems. Wyoming is the **fourth state to declare one this month**, after Maryland, Missouri and Kansas, The Next Web reports.

**Analysis — why it matters:** *Analysis: emergency powers are becoming a standard answer to attacks that arrive faster than state IT teams can patch. They bring in help quickly, but they do not shorten **the rebuilding, which officials say is 'not a quick patch fix'**.*

**Caveat:** The link to AI is **the state's inference from speed and sophistication**; it has published no technical evidence. Officials do not yet know how many people are affected, and have named no attacker.

**Sources:**

1. [State of Wyoming: Cybersecurity incident notice and public updates](<https://ets.wyo.gov/cybersecurity/2026-cyber-incident-update>) — primary source. Checked: 29 Dec 2026, 16:07 CET
2. [Wyoming Public Media: Gordon declares state of emergency over cyberattacks](<https://www.wyomingpublicmedia.org/politics-government/2026-12-28/gordon-declares-state-of-emergency-over-cyberattacks>) — reporting. Checked: 29 Dec 2026, 16:07 CET
3. [The Next Web: Wyoming declares a state of emergency after AI-assisted cyberattacks](<https://thenextweb.com/news/wyoming-cyberattacks-state-of-emergency-national-guard>) — reporting. Checked: 29 Dec 2026, 16:07 CET

### The US goods trade deficit hits a record $162.7 billion in November as companies import equipment for the AI build-out

*Industry & policy · New*

**Published:** 28 Dec 2026, 14:30 CET

The US trade deficit in goods widened by $13.0 billion in November to **$162.7 billion**, the Census Bureau's advance report showed on Monday. Exports fell by $6.6 billion to $210.9 billion, while imports rose by $6.5 billion to $373.6 billion.

Imports of capital goods, the category that includes computers, chips and telecoms gear, rose 5.2% in a month to **$181.5 billion, up 76.9% from a year earlier**. Reuters reports that the deficit is a record, passing March 2025, when importers were rushing to beat tariffs, and that AI investment drove the rise this time.

Trade took more than 3 percentage points off annualised US growth in the third quarter, Reuters adds, even as AI investment helped the economy grow at a 4.3% rate.

**Analysis — why it matters:** *Analysis: the AI boom now pulls national accounts both ways. Data-centre spending adds to growth, but much of the hardware is made abroad, so **part of the gain leaks out through imports**.*

**Caveat:** These are advance figures, seasonally adjusted but **not adjusted for prices**, and may be revised. The Census Bureau does not count AI goods separately: the link to AI is drawn by Reuters and others from the mix of capital goods.

**Sources:**

1. [US Census Bureau: Monthly advance economic indicators report, November 2026 (PDF)](<https://www.census.gov/econ/indicators/advance_report.pdf>) — primary source. Checked: 29 Dec 2026, 16:07 CET
2. [Reuters via ColoradoBiz: US goods trade deficit hits record $162.7 billion on AI imports](<https://coloradobiz.com/us-goods-trade-deficit-hits-record-162-7-billion-on-ai-imports>) — reporting. Checked: 29 Dec 2026, 16:07 CET
3. [Quartz: U.S. goods trade deficit unexpectedly widens to a record](<https://qz.com/us-goods-trade-deficit-record-ai-imports-122926>) — reporting. Checked: 29 Dec 2026, 16:07 CET

### Ant Group's robot-AI company Robbyant raises 6 billion yuan in its first funding round, while its chief says real use is still small trials

*Industry & policy · New*

**Published:** 29 Dec 2026

Robbyant, a Chinese company founded by the fintech group Ant, said on Tuesday that it had raised **6 billion yuan in a Series A round** from more than 20 investors. It will spend the money mainly on AI models that control robots and on getting them to customers.

The round values it at **more than 20 billion yuan**, two people with knowledge of the matter told Reuters. They named Lens Technology, Legend Capital, Primavera Capital and Cathay Capital among the investors. Robbyant disclosed neither its valuation nor its backers, and declined to comment further.

In a letter to staff, chief executive Zhu Xing wrote that real use is **still at the stage of small, early trials** and that the industry has not settled on how best to train its models, The Next Web reports. The letter gives no sales figures and no number of robots in use.

**Analysis — why it matters:** *Analysis: investors are paying for **the software that runs robots, ahead of proof that customers want it**. Robbyant's own chief executive says the technology and the market are both unsettled.*

**Caveat:** The valuation and investor names come from **unnamed sources**. Reuters converts the round to $840 million; other outlets, using a different exchange rate, say close to $900 million.

**Sources:**

1. [Reuters via The Hindu BusinessLine: Ant Group-founded AI firm Robbyant raises $840 million](<https://www.thehindubusinessline.com/info-tech/ant-group-founded-ai-firm-robbyantraises-840-million-in-funding-round/article71867858.ece>) — reporting. Checked: 29 Dec 2026, 16:07 CET
2. [Anadolu: Robbyant raises nearly $895M in Series A funding](<https://www.aa.com.tr/en/economy/robbyant-raises-nearly-895m-in-series-a-funding-to-advance-robotics/4174167>) — reporting. Checked: 29 Dec 2026, 16:07 CET
3. [The Next Web: Ant Group's Robbyant raises 6B yuan to build one AI brain for robots](<https://thenextweb.com/news/robbyant-funding-6-billion-yuan-ant-group-robot-ai>) — reporting. Checked: 29 Dec 2026, 16:07 CET

## Background — older or undated context

*Earlier or undated items, carried for context only. They are not new reporting.*

### BACKGROUND: Sony's PlayStation policy has allowed AI training on players' personal data since 29 September, and many players learned of it only around Christmas

*Industry & policy · Background — older context*

**Published:** 24 Dec 2026

Background: PlayStation's global privacy policy says Sony may use personal information for **developing and training AI and machine-learning models**. The policy took effect on **29 September 2026**, but emails telling players about it went out in late December. The gaming site Inven Global reported the change on 24 December; The Verge and The Next Web covered it on Tuesday.

The policy lists seven privacy choices, and **none covers AI training**. Players can limit the data their console shares, but the policy does not say that this keeps their data out of training. It does not say which data may be used, or whether training has begun.

**Caveat:** The policy **permits training; it does not show that training has happened**. The Verge asked Sony whether players can opt out and had no answer when its article was published.

**Sources:**

1. [PlayStation: Privacy policy, version 10](<https://www.playstation.com/en-us/legal/privacy-policy/>) — primary source. Checked: 29 Dec 2026, 16:07 CET
2. [The Verge: PlayStation has been training AI on your personal data for months](<https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training>) — reporting. Checked: 29 Dec 2026, 16:07 CET
3. [The Next Web: PlayStation tells players months later that it can train AI on their data](<https://thenextweb.com/news/playstation-privacy-policy-ai-training-no-opt-out>) — reporting. Checked: 29 Dec 2026, 16:07 CET

## Key patterns (editorial analysis)

- AI companies and the governments that rely on software are **both on the defensive**: Google lost model code to an intruder, and Wyoming called in the National Guard.
- What is left unsaid matters as much as what is announced: **weights or not** at Google, the author's name on the Langlands claim, and which player data Sony may use.
- Open does not always mean usable: MAGI-2 can be downloaded by anyone, but **companies may not even evaluate it** without a written licence.

## Source coverage

- Engine version: 5.1.2
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- hackernews: ok (31 stories)
- github: ok (7 items)
- dev.to: ok (12 articles)
- reddit: not reached (blocked): HTTP 403 on Reddit requests and an outage at the Arctic Shift archive, 0 items
- youtube: not searched (yt-dlp not installed on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 5 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- Polymarket not used: blocked in France (ANJ).
- X: 5 posts read via web search + public oEmbed (partial; not a full X search). None is quoted or used as a source.
- Reddit not reached (blocked): the engine returned no Reddit items. This is not a quiet Reddit.
- YouTube not searched.
- Window widened from 05:36 (this morning's edition) to 14:30 Paris on 28 December, about 15 hours, for three developments that no earlier edition carried: the US trade report (released 14:30), the MAGI-2 weights (published 16:57) and Wyoming's emergency order (Monday, US time).
- Read through a web-extraction tool because the sites answered plain requests with HTTP 403: ColoradoBiz (the Reuters trade report), Quartz and OfficeChai. Reuters's own report on the Google breach answered 403 at StreetInsider on every route and is not cited. The Hacker News pages answered HTTP 419; the threads were read through the public search API.
- The engine finished (exit 0) with evidence from Hacker News, dev.to and GitHub. The stories came from a Hacker News scan, a scan of news feeds and web searches, each checked against the pages cited. Six of the 16 news-feed searches and the VentureBeat feed were rate-limited (HTTP 429).
- Considered but not carried: Kimi K3.2 Flash's API opening on 28 December (the price and features are as this paper reported on 22 December), the breach of Ansible Galaxy (its finder says only that AI tools may have been used), a Microsoft Research paper on coding agents without a lead agent (submitted on 21 December), an Nvidia researcher's podcast remark about a 2-trillion-parameter Nemotron model, the Reed recruitment chief's comments on AI and UK jobs, and Turkey's tally of six Google antitrust probes (the AI case was opened on 2 November).
- Newsletter leads: Iris's file for 29 December held six leads, none with a source link. Tencent's Hy4.1-flash was published on 24 December, outside the window; the others were not verified and are not carried.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟡 HN: 31 stories │ 2,031 points │ 1,135 comments
├─ 👩‍💻 dev.to: 12 articles │ 98 reactions │ 77 comments
├─ 🐙 GitHub: 7 items │ 6 reactions │ 99 comments
---
```
