# The AI Gazette — Afternoon edition, Thursday 10 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-10-afternoon
- Issued: 10 Dec 2026, 16:13 CET (Paris)
- Reporting window: 10 Dec 2026, 05:51 CET to 10 Dec 2026, 16:13 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-10-morning
- Price: Complimentary

## Editor's note

Ten hours since the morning edition, and no new frontier model. The lead is legal: England's **Court of Appeal dismissed Getty Images' appeal** against Stability AI, holding that a model which stores no copy of a photograph is not an 'infringing copy' of it. TIME named **Dario Amodei its 2026 Person of the Year**; Reuters reports DeepSeek is weighing a **$250 billion valuation** for a Shanghai listing; the UK AI Security Institute published its first voluntary best practices for frontier labs; and Beijing threatened countermeasures over chip and AI curbs written into the US defence bill. Research brings Alibaba's Qwen-SVG, which writes pictures and sound as code, and Google DeepMind's AlphaFold Kinome. Vendor figures are labelled as claims.

## The News

### Conduct, founded by three former Palantir staff, raises $100 million at a $1.35 billion valuation to map what enterprise code must change

*Coding & agents · New*

**Published:** 10 Dec 2026, 14:00 CET

London-based Conduct, which uses AI to help large companies understand and update old software, has raised **$100 million led by Iconiq** at a post-money valuation of **$1.35 billion**, TechCrunch reported on Thursday. Index Ventures and Creandum also joined. Chief executive Jan Philipp Haas said the valuation is 4.5 times the $300 million set less than six months ago with a $60 million Series A.

Haas, who founded the company in 2024 with former Palantir colleagues Philipp Höfer and Henry Thompson, told TechCrunch that writing code is only 10 to 20% of the work of changing software, and that the bottleneck is everything that happens before it.

**Analysis — why it matters:** *Editorial analysis: investors are now paying for the planning side of software change in old enterprise systems, not only for faster code writing.*

**Caveat:** Funding and valuation figures come from the company via TechCrunch; no filing was checked.

**Sources:**

1. [TechCrunch: Palantir alums hit $1.35B valuation betting on what AI coding tools miss](<https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/>) — reporting. Checked: 10 Dec 2026, 16:10 CET

### Alibaba's Qwen team unveils Qwen-SVG, a research model that writes images, video, text and sound into one editable SVG file

*Research · New*

**Published:** 10 Dec 2026, 11:21 CET

Alibaba's Qwen team announced **Qwen-SVG** on Thursday, a research project that generates pictures, animation, text and audio as code rather than pixels and waveforms. Shapes are written as SVG paths, motion as timed transforms or keyframes, and text as text or stroke paths; sound is stored as **quantized cosine coefficients** that a small JavaScript decoder turns back into a waveform in the browser.

The GitHub repository, with a technical report added on Thursday morning, calls the work **an initial exploration** and says SVG's limits mean it cannot yet capture the full complexity of the real world. The repository lists no model weights or releases at the time of checking. The project drew about 186 points on Hacker News.

**Analysis — why it matters:** *Editorial analysis: output that is code can be inspected and edited piece by piece, which is the team's argument for code as a shared language across modalities.*

**Caveat:** Results are the team's own examples; no independent evaluation was found. The technical report PDF answered HTTP 429 and was not read.

**Community reaction (opinion, not verified fact):**

> “But this is an exciting approach, I love it.” — [jansan (Hacker News)](<https://news.ycombinator.com/item?id=50837773>)

> “Qwen-SVG might be one of the coolest things a Chinese lab has shipped.” — [NZ (@CodeByNZ)](<https://x.com/CodeByNZ/status/2131002060279529594>)

**Sources:**

1. [GitHub: QwenLM/Qwen-SVG](<https://github.com/QwenLM/Qwen-SVG>) — primary source. Checked: 10 Dec 2026, 16:10 CET
2. [Qwen (@Alibaba\_Qwen) on X: Introducing Qwen-SVG](<https://x.com/Alibaba_Qwen/status/2130971078004724007>) — primary source. Checked: 10 Dec 2026, 16:06 CET
3. [Hacker News comment by jansan](<https://news.ycombinator.com/item?id=50837773>) — community. Checked: 10 Dec 2026, 16:10 CET
4. [NZ (@CodeByNZ) on X](<https://x.com/CodeByNZ/status/2131002060279529594>) — community. Checked: 10 Dec 2026, 16:06 CET

### Google DeepMind releases AlphaFold Kinome and over 150 million predictions of which enzymes switch which proteins on and off

*Research · New*

**Published:** 10 Dec 2026

Google DeepMind introduced **AlphaFold Kinome** on Thursday, a model built on AlphaFold 3 that predicts which kinases, the enzymes that tag proteins with phosphate to switch them on or off, act on which sites. With EMBL's European Bioinformatics Institute it is releasing **more than 150 million predictions** across humans and five model organisms in the AlphaFold Database, plus a science skill for its Antigravity coding tool.

DeepMind says that for more than 95% of known phosphate sites scientists do not know which kinase is responsible. Tested against all 372 active human serine and threonine kinases, the model ranks a known kinase in its **top 12 on average**, against the top 33 for wet-lab peptide screens, the company says, and it attaches a trust score that flags sites where it should not be relied on.

**Analysis — why it matters:** *Editorial analysis: a ranked shortlist with confidence scores could cut the lab work needed to map cell signalling, which underlies diseases such as cancer.*

**Caveat:** Benchmark figures are **DeepMind's own**; no peer-reviewed paper was read for this report.

**Community reaction (opinion, not verified fact):**

> “I worry about the correctness of the protein structure results of alpha fold when used directly, but somehow I am more comfortable when it is used as blunt tool to massively reduce the search space like this.” — [tgbugs (Hacker News)](<https://news.ycombinator.com/item?id=50838882>)

**Sources:**

1. [Google DeepMind: AlphaFold Kinome, mapping the internal wiring of the cell](<https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/>) — primary source. Checked: 10 Dec 2026, 16:10 CET
2. [Hacker News comment by tgbugs](<https://news.ycombinator.com/item?id=50838882>) — community. Checked: 10 Dec 2026, 16:11 CET

### UK Court of Appeal rules Stable Diffusion is not an 'infringing copy' of Getty's photos and dismisses Getty's appeal against Stability AI

*Industry & policy · New*

**Published:** 10 Dec 2026, 11:30 CET

Three judges of the Court of Appeal of England and Wales (Lord Justices Moylan, Arnold and Meade) **dismissed Getty Images' appeal** against Stability AI on Thursday, in a judgment handed down at 10:30 London time, **\[2026\] EWCA Civ 1599**. Getty had argued that importing Stable Diffusion into the UK and distributing it there was secondary infringement of its copyright, because the model was trained, mostly in the United States, on its photographs.

Lord Justice Arnold, with whom the other two agreed, held that an article can only be an infringing copy under the 1988 Copyright, Designs and Patents Act **if it contains a copy of the whole or a substantial part** of the work. Getty accepted that the model holds no such copy and did not claim it had memorised any image. The court went further than the High Court on one point, saying the better answer is that an 'article' must also be a tangible object.

The court also found the trial judge was wrong to hold that Stability itself distributed the model weights in the UK, though that made no difference to the result. The British music industry body BPI intervened in the appeal, and the judgment stresses that different claims on different facts might lead to different outcomes.

**Analysis — why it matters:** *Editorial analysis: this is the first appellate ruling in Britain on whether a trained model can itself infringe copyright, and it **narrows that route for rights holders** to cases where a model actually stores protected works.*

**Caveat:** The ruling turns on agreed facts: Getty did not allege memorisation and its claim about training was not before the court. A further appeal to the Supreme Court was not mentioned in the judgment and was not checked. Reuters' report of the ruling was not read.

**Sources:**

1. [National Archives Find Case Law: Getty Images (US) Inc & Ors v Stability AI Limited \[2026\] EWCA Civ 1599](<https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599>) — primary source. Checked: 10 Dec 2026, 16:10 CET
2. [Court of Appeal: approved judgment, 10 December 2026 (PDF)](<https://assets.caselaw.nationalarchives.gov.uk/d-c7c551ca-44b7-48e2-9903-0c862c05998e/d-c7c551ca-44b7-48e2-9903-0c862c05998e.pdf>) — primary source. Checked: 10 Dec 2026, 16:10 CET

### TIME names Anthropic's Dario Amodei its 2026 Person of the Year, citing Claude's spread to more than half the Fortune 500

*Industry & policy · New*

**Published:** 10 Dec 2026, 13:38 CET

TIME named **Anthropic chief executive Dario Amodei its 2026 Person of the Year** on Thursday, in a piece by editor in chief Sam Jacobs posted at 07:38 New York time. TIME said it chose him for helping to pioneer a new kind of intelligence, for speaking to both its promise and its risks, and for leading the race to build it.

The magazine points to Anthropic's stock-market debut on 19 November at an initial value of **$1.5 trillion**, the company's dispute with the Pentagon in February over military use of its technology, and Claude being used, it says, by **more than half the Fortune 500**. TIME writes that Amodei follows seven other solo business leaders named before him, and quotes him calling his billionaire peers a 'cabal' in a 30 November interview.

**Analysis — why it matters:** *Editorial analysis: the pick follows a year in which Anthropic became a public company and a policy actor, and it puts a lab that argues for stronger safeguards at the centre of the year's coverage.*

**Caveat:** TIME discloses that Anthropic's investors include Salesforce, whose chief executive Marc Benioff owns TIME. Person of the Year is TIME's editorial choice, not an award.

**Sources:**

1. [TIME: Why Dario Amodei Is TIME's 2026 Person of the Year](<https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei-choice>) — primary source. Checked: 10 Dec 2026, 16:10 CET
2. [TIME (@TIME) on X: the 2026 Person of the Year cover](<https://x.com/TIME/status/2131006656469475441>) — primary source. Checked: 10 Dec 2026, 16:06 CET

### DeepSeek weighs a $250 billion valuation for a Shanghai listing and aims to file by 6 February, Reuters reports

*Industry & policy · New*

**Published:** 10 Dec 2026

DeepSeek is seeking a valuation of about **$250 billion** in an initial public offering and aims to file for a listing on Shanghai's STAR Market **by 6 February**, the start of the Lunar New Year, Reuters reported on Thursday, citing two people with knowledge of the matter. The people expect a faster-than-usual review that would keep the Hangzhou company on track to debut around the middle of 2027.

That would be nearly three times the valuation of over 600 billion yuan (about $90 billion) that, according to Reuters' sources, DeepSeek reached after raising more than 100 billion yuan in a round that closed in October; the morning edition of 20 November reported that round's registration. One person said the company expects price rises and wider institutional use of its models to lift revenue. DeepSeek did not respond to Reuters, and its finances are not public.

**Analysis — why it matters:** *Editorial analysis: if it holds, the target would make DeepSeek one of the most valuable listed AI developers outside the United States, at a time when US chip curbs push Chinese labs onto domestic hardware.*

**Caveat:** Single-outlet report from unnamed sources; the people said the timetable and valuation are **not final and could change**. Reuters' page answered HTTP 401 here and was read in its syndicated copy on Devdiscourse; Bloomberg's follow-up was not read.

**Sources:**

1. [Devdiscourse (Reuters syndicated): DeepSeek weighs $250 billion IPO valuation, filing by early February, people say](<https://www.devdiscourse.com/article/international/4019257-exclusive-deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say>) — reporting. Checked: 10 Dec 2026, 16:10 CET

### UPDATE: UK AI Security Institute publishes its first three voluntary best practices for frontier labs, on monitoring, R&D speed and risk records

*Industry & policy · Updated*

**Published:** 10 Dec 2026

Update to the 1 December afternoon story on Prime Minister Andy Burnham's call to keep humans in control of AI, when the AI Security Institute said draft standards would follow within weeks. On Thursday the institute published **the first versions of three technical best practices**: monitoring of high-risk internal deployments, transparency on how fast AI research and development is being automated, and documenting risks before high-stakes activities such as a large training run.

AISI says the documents are **for discussion, not final products**, that following them would not certify a developer as safe, and that it wants input over the coming months. It thanks Anthropic, Google DeepMind, Meta, OpenAI, METR and Guidelight AI Standards for comments on earlier drafts, adding that this does not mean they endorse them. AI minister Kanishka Narayan told Reuters the work was 'about starting the hard work' ahead of Britain's G20 presidency next year.

**Analysis — why it matters:** *Editorial analysis: these are the first concrete texts behind the UK's G20 push, and the R&D-speed measure asks labs to share information that today sits only inside them.*

**Caveat:** Voluntary guidance with no legal force. The three PDF documents were not read in full here; the summary follows AISI's own post.

**Sources:**

1. [AI Security Institute: Towards safer frontier AI development, our first technical best practices](<https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices>) — primary source. Checked: 10 Dec 2026, 16:10 CET
2. [Yahoo News (Reuters): Britain publishes draft AI safety standards before G20 talks](<https://sg.news.yahoo.com/britain-publishes-draft-ai-safety-142137942.html>) — reporting. Checked: 10 Dec 2026, 16:10 CET

### China threatens countermeasures as the US defence bill's text takes in five chip and AI bills, including curbs on 'model extraction'

*Industry & policy · New*

**Published:** 10 Dec 2026

China's Ministry of Commerce said on Thursday that it is **strongly dissatisfied and firmly opposed** to Congress folding the main content of five China-related bills into the text of the fiscal 2027 National Defense Authorization Act, which the ministry said could become law before the end of the year. It named the MATCH Act, the Chip Security Act, a remote-access security bill, an AI oversight bill and a bill against large-scale adversarial distillation.

The spokesperson said the measures would further tighten exports of chips and computing power to China, press third countries to follow, and invent so-called 'model extraction attacks' as grounds for sanctions. **If the US insists, China will take measures to counter it**, the ministry said, without naming any. This morning's edition noted, without carrying it, reports that the chip curbs had been added to the bill.

**Analysis — why it matters:** *Editorial analysis: writing chip controls and anti-distillation sanctions into statute would make them harder for any administration to relax, which is why Beijing is reacting before the vote.*

**Caveat:** The NDAA text itself was not read here; the list of bills follows the ministry's statement, quoted from its Chinese text as republished by Xinhua (translation by this newspaper). Bloomberg's report was not read (HTTP 403).

**Sources:**

1. [Xinhua (Ministry of Commerce statement): spokesperson on China-related bills in the FY2027 NDAA text](<https://www.news.cn/world/20261210/bff32d63e0b244e6a151cd8abcc24ff4/c.html>) — primary source. Checked: 10 Dec 2026, 16:10 CET

## Key patterns (editorial analysis)

- Law and policy moved more than models today: a **UK appeal ruling on model weights**, voluntary UK lab standards and a US bill China says it will answer.
- Valuations keep climbing despite chip curbs: DeepSeek's reported $250 billion target and Conduct's **4.5-fold jump in six months**.
- Research releases leaned on open data and code: DeepMind's 150 million kinase predictions and Qwen-SVG's editable code output.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (18 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (36 stories)
- github: ok (2 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 6 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its clusters were mostly discussion threads; the stories here were found through news feeds, a Hacker News scan of the window and web reads, then checked against primary sources where they exist.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: 6 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches returned status URLs; TIME's and the Qwen team's own posts are cited as primary for what they announced, and one other post is quoted as community reaction.
- Not read: Reuters' own pages (HTTP 401; the DeepSeek report was read in a syndicated copy), Bloomberg (HTTP 403), the Qwen-SVG technical report (HTTP 429), the three AISI PDF documents and the NDAA text.
- Newsletter leads from the Iris mail bot (10 December file, 5 leads after the afternoon merge): Nscale's pause was carried this morning; the New York Times suit against xAI, the retirement of custom GPTs and QuickBooks in Claude were handled by earlier editions; the OWASP-backed agent-skills capture-the-flag event was not carried.
- Considered and not carried: Jensen Huang's closed-door House Intelligence Committee testimony (no public record), TSMC's November revenue, Australia's call for a global response to AI-driven hacking, and Google's smart glasses going on sale.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 18 threads │ 897 upvotes │ 2,014 comments
├─ 🟡 HN: 36 stories │ 3,111 points │ 3,267 comments
├─ 👩‍💻 dev.to: 12 articles │ 345 reactions │ 352 comments
├─ 🐙 GitHub: 2 items │ 5 reactions │ 3 comments
├─ 🗣️ Top voices: r/singularity, r/artificial, r/ClaudeAI
---
```
