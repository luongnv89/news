# The AI Gazette — Afternoon edition, Saturday 12 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-12-afternoon
- Issued: 12 Dec 2026, 16:06 CET (Paris)
- Reporting window: 11 Dec 2026, 00:00 CET to 12 Dec 2026, 16:06 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-12-morning
- Price: Complimentary

## Editor's note

A quiet Saturday, and no new frontier model. The day's news is about who gets AI's gains and who controls its rules: **Huawei** says it shipped more than a million Ascend AI chips this year and is limited by supply, not demand; Vice President Vance's prepared speech tells big-company chiefs to share AI gains with workers; Congress has passed a bill letting the president appoint the head of the **Copyright Office**; and Kaiser nurses have set a strike date over AI. Google also put a price on Gemini 4 cache writes, and Grok Bot can now look at whatever is on a Mac's screen. To carry Friday's stories that neither of the last two editions ran, the window is widened to start at midnight on Friday 11 December, Paris time, about 30 hours before the morning edition's issue time; nothing those editions carried is repeated. Company figures are labelled as claims.

## The News

### Google will bill Gemini 4 cache writes at 1.25 times the input price from 12 January, ending free writes in the Gemini API

*Models · New*

**Published:** 11 Dec 2026

Google's Gemini API release notes for 11 December announce that from **12 January 2027** tokens written to the prompt cache on all Gemini 4 models will cost **1.25 times** the service tier's base input rate. Cache writes carry no surcharge today.

In return, cached context stays eligible for the 95 per cent read discount for a **minimum of 5 minutes**, which Google says makes cache hits more predictable for workloads that repeat prefixes, such as agent loops. Caching stays on by default, so single-turn or one-off prompts will pay the higher rate on cacheable input unless developers turn cache writes off per request, an option they can add now.

**Analysis — why it matters:** *Analysis: this moves Google to the same structure Anthropic already charges for Claude's five-minute cache writes. Teams running many unique prompts through Gemini 4 should check whether to opt out before 12 January.*

**Sources:**

1. [Google AI for Developers: Gemini API release notes](<https://ai.google.dev/gemini-api/docs/changelog>) — primary source. Checked: 12 Dec 2026, 16:04 CET
2. [Google AI for Developers: Context caching](<https://ai.google.dev/gemini-api/docs/caching>) — primary source. Checked: 12 Dec 2026, 16:04 CET
3. [Anthropic: Prompt caching (Claude Platform docs)](<https://platform.claude.com/docs/en/build-with-claude/prompt-caching>) — reporting. Checked: 12 Dec 2026, 16:06 CET

### Grok Bot 1.11.1 lets Mac users point the agent at anything on their screen and approve purchases from chat

*Coding & agents · New*

**Published:** 11 Dec 2026

Grok Bot, the agent app from Elon Musk's AI company, shipped version **1.11.1** on 11 December. Its headline feature, **Point and Chat** on macOS, opens from the menu bar or a keyboard shortcut so users can point a Bot at anything on the screen, such as a Slack thread, a table in a spreadsheet or a calendar day, and ask about it or start work without switching apps.

The same release lets users ask a Bot in chat to turn **purchase auto-approve** on or off, or say 'pay now, auto approve' to approve an order on the spot, and the team audit log now records when a guardrail or hook blocks or pauses an agent's action. The official Grok Bot account announced the screen feature on Friday evening, Paris time, Tao Media reports.

**Analysis — why it matters:** *Analysis: agents are moving from separate chat windows into whatever app is open, and from asking before every purchase to spending on a spoken instruction. The audit-log entry is the counterweight teams will need.*

**Caveat:** The changelog lists Point and Chat for macOS; Tao Media cites the announcement as covering Mac, Windows and Linux, which was not checked. The demo's claims were not tested here.

**Sources:**

1. [Grok: Grok Bot changelog (1.11.1)](<https://grok.com/product/bot/changelog>) — primary source. Checked: 12 Dec 2026, 16:04 CET
2. [Tao Media: Grok Bot adds screen selection for questions across desktop apps](<https://www.tao.media/grok-bot-adds-screen-selection-for-questions-across-desktop-apps/>) — reporting. Checked: 12 Dec 2026, 16:04 CET

### Huawei says it shipped more than 1 million Ascend AI computing products in 2026 and expects tenfold growth in five years, with supply the limit

*Industry & policy · New*

**Published:** 11 Dec 2026

Huawei shipped **more than 1 million Ascend AI computing products** in 2026, beating the company's own expectations, rotating chairman Eric Xu told Huawei's annual conference for its core suppliers. His speech was posted on Huawei's internal Xinsheng community and was reported on Saturday by Bloomberg, the South China Morning Post and The Next Web; no earlier edition carried it.

Xu said Ascend sales should grow **tenfold over the next five years**, with a new chip generation roughly every year and computing power about doubling each time, The Next Web reports. He also said Huawei's business should pass a record **1 trillion yuan** (about 150 billion dollars) this year, which is a projection, not a reported result.

He named supply as the brake. 'The main bottleneck restricting our development over the next few years is still insufficient supply,' Xu said, according to the SCMP, pointing to limits on advanced chipmaking processes, key equipment and raw materials, and he urged suppliers to build capacity early and develop local alternatives.

**Analysis — why it matters:** *Analysis: a million-unit year makes Huawei the clearest alternative to Nvidia inside China, at the moment US rules and the Megaspeed case are squeezing Nvidia's path there. Xu's own words put the limit on factories and materials, not on demand.*

**Caveat:** The shipment figure is **Huawei's own count**, given to suppliers; it did not say which products or units it counts. The speech itself sits on Huawei's internal site and was not read here: the figures come from The Next Web's report, and the SCMP article (bot wall, HTTP 403) was not read. Reports differ on whether the speech went up on 11 or 12 December, Beijing time.

**Community reaction (opinion, not verified fact):**

> “Huawei's Ascend AI chips passed one million shipments in 2026, by Huawei's count. Supply is still the main weakness.” — [Poe Zhao (@poezhao0605)](<https://x.com/poezhao0605/status/2131601197366997035>)

> “ByteDance, Alibaba, Tencent, and DeepSeek are scaling on Ascend not out of charity, but because Washington blocked Nvidia” — [Paul Triolo (@pstAsiatech)](<https://x.com/pstAsiatech/status/2131600996476334590>)

**Sources:**

1. [The Next Web: Huawei says it shipped more than 1 million Ascend AI products in 2026](<https://thenextweb.com/news/huawei-says-it-shipped-more-than-1-million-ascend-ai-products-in-2026>) — reporting. Checked: 12 Dec 2026, 16:04 CET
2. [Bloomberg on X: Ascend shipments exceeded 1 million in 2026](<https://x.com/business/status/2131616294474494076>) — community. Checked: 12 Dec 2026, 16:02 CET
3. [Poe Zhao on X](<https://x.com/poezhao0605/status/2131601197366997035>) — community. Checked: 12 Dec 2026, 16:02 CET
4. [Paul Triolo on X](<https://x.com/pstAsiatech/status/2131600996476334590>) — community. Checked: 12 Dec 2026, 16:02 CET

### Vance's prepared speech tells America's top CEOs to share AI gains through wages and worker stock, or face a 'revolution', Axios reports

*Industry & policy · New*

**Published:** 12 Dec 2026

Vice President JD Vance will tell a special **Business Roundtable** meeting in Miami on Saturday that companies must share the gains from AI with their workers, according to remarks prepared for the speech and obtained by Axios. The group represents more than 250 chief executives of the largest US companies; the meeting comes ahead of the G20 summit at Trump Doral on Monday and Tuesday.

'Super intelligence will cause productivity to explode,' Vance says in the prepared text. 'But if that boom in productivity isn't accompanied by an increase in workers' wages, we'll have a **revolution on our hands**.' He urges executives to let **workers' ownership stakes** grow with AI-driven productivity and to give stock to employees 'on the line, at the counter, and driving the trucks'.

Vance also rejects universal basic income, Anadolu reports from the same remarks: 'We don't need a society of dependents desperate for a government check. We need more owners.' He used the word 'revolution' in a Wall Street Journal interview on Friday as well.

**Analysis — why it matters:** *Analysis: the White House's second-ranking official is framing AI's economic gains as a political risk for business, not only a growth story, in front of the executives who decide how those gains are paid out. It is a speech, not a policy: no rule or incentive was announced.*

**Caveat:** These are **prepared remarks** reported by Axios before delivery; what Vance actually said on stage was not checked. Axios answered plain requests with HTTP 403 and was read through a web-extraction tool.

**Sources:**

1. [Axios: Exclusive: Vance speech will prod CEOs to share AI gains with workers](<https://www.axios.com/2026/12/12/vance-anti-ai-revolution-ceos-share-gains>) — reporting. Checked: 12 Dec 2026, 16:04 CET
2. [Anadolu Agency: Vance to urge US CEOs to share AI-driven wealth with workers](<https://www.aa.com.tr/en/americas/vance-to-urge-us-ceos-to-share-ai-driven-wealth-with-workers-report/4156902>) — reporting. Checked: 12 Dec 2026, 16:04 CET

### Congress passes a funding bill, 82-14 in the Senate, that lets the president appoint the head of the US Copyright Office

*Industry & policy · New*

**Published:** 11 Dec 2026

The US Senate voted **82-14** late on Friday, US time, to pass the stopgap funding bill the House had approved 344-74 on Wednesday, sending it to President Trump hours before a midnight shutdown deadline. Besides funding most agencies until **19 March 2027**, the package carries a full-year legislative-branch spending bill that changes who runs the Copyright Office.

Under that provision the register of copyrights, who heads the office, becomes a **presidential appointee** confirmed by the Senate, instead of being chosen by the Librarian of Congress, Roll Call and Reuters report. Reuters says it clears the way for Trump to replace Shira Perlmutter, whose office said in May 2025 that training AI on copyrighted works may not always be legal, and whom the administration has tried to remove since.

This morning's edition named the provision but had not checked the final text or the vote; both are now confirmed by reporting. As of Saturday the White House had not announced that Trump had signed the bill.

**Analysis — why it matters:** *Analysis: the Copyright Office does not decide court cases, but judges do look to its reports on whether AI training is fair use. Putting its head under presidential appointment gives an administration that has sided with AI developers a say over that guidance.*

**Caveat:** The signing had not been confirmed when this edition went to press. The provision's details come from Roll Call (8 December) and Reuters, read through its CNA copy; the bill text itself was not read.

**Sources:**

1. [CNA (Reuters): US Senate passes funding bill that also gives Trump control over Copyright Office](<https://www.channelnewsasia.com/business/us-senate-passes-funding-bill-also-gives-trump-control-over-copyright-office-6711391>) — reporting. Checked: 12 Dec 2026, 16:04 CET
2. [Government Executive: Government shutdown averted after Senate passes stopgap funding bill](<https://www.govexec.com/management/2026/12/stopgap-funding-bill-avert-government-shutdown-clears-early-senate-vote/417736/>) — reporting. Checked: 12 Dec 2026, 16:04 CET
3. [Roll Call: Legislative Branch spending bill would change control of copyright office](<https://rollcall.com/2026/12/08/legislative-branch-spending-bill-would-change-control-of-copyright-office>) — reporting. Checked: 12 Dec 2026, 16:04 CET
4. [House Appropriations Committee: House passes bill to keep government open](<https://appropriations.house.gov/news/press-releases/house-passes-bill-keep-government-open-enact-milcon-va-and-leg-branch>) — primary source. Checked: 12 Dec 2026, 16:04 CET

### Kaiser Permanente nurses at 22 California facilities give notice of a two-day strike on 21-22 December over the use of AI

*Industry & policy · New*

**Published:** 11 Dec 2026

Nurses at 22 Kaiser Permanente facilities in northern and central California and Los Angeles have given notice of a **two-day strike from 7 a.m. on 21 December** to 7 a.m. on 23 December, the California Nurses Association/National Nurses United said on Friday. The union names the hospital group's use of artificial intelligence as the core unresolved issue.

The union says it has held dozens of bargaining sessions since July 2026 with little movement on its proposed contract language, which would **protect nurse and patient data** and **limit nurses' liability** for what it calls unsafe, untested technology. 'We believe our patients should not be treated like guinea pigs and we want written protections against unsafe A.I. for ourselves and our patients,' said Michelle Gutierrez Vo, who chairs the bargaining council.

The association represents 25,000 registered nurses and nurse practitioners at the 22 facilities; that is the bargaining unit, not a count of nurses expected to walk out.

**Analysis — why it matters:** *Analysis: this puts AI rules for clinical work into a union contract fight with a date and picket lines attached, rather than leaving them to vendor policies or state law. Other health systems in bargaining will watch the outcome.*

**Caveat:** A strike notice is not a strike: talks can settle it before 21 December. Kaiser's response was not read for this edition, and the union names no specific AI product.

**Sources:**

1. [National Nurses United: Kaiser Permanente nurses give notice they plan to hold two-day strike over unsafe A.I.](<https://www.nationalnursesunited.org/press/kaiser-permanente-nurses-give-notice-they-plan-to-hold-two-day-strike-over-unsafe-ai>) — primary source. Checked: 12 Dec 2026, 16:04 CET

## Key patterns (editorial analysis)

- China's AI chip supply is now limited by **factories and materials**, not buyers: Huawei's own chairman says so while reporting a million-unit year.
- AI's gains are becoming a **labour issue** in public: a vice president tells CEOs to share them, and nurses set a strike date over AI rules.
- Platform pricing and agent features are converging on the same patterns: paid cache writes as Claude already has, and agents that act on whatever is on screen.

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (19 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (36 stories)
- github: ok (5 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 5 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its clusters were mostly Hacker News discussion of earlier stories (open-weight bills) and a resurfaced 8 December blog post on agents that bias their own searches; the stories here were found through news feeds, a Hacker News scan of the window and web reads, then checked against primary sources where they exist.
- Window widened: it starts at 00:00 Paris time on Friday 11 December rather than at the morning edition (05:37 on Saturday), to carry Friday's Huawei, Senate, Kaiser, Gemini API and Grok Bot news that neither the 11 December afternoon edition nor this morning's edition ran. Nothing those editions carried is repeated.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: 5 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches (Vance, Huawei Ascend, the Copyright Office bill, a resurfaced blog post); two posts are quoted as community reaction in the Huawei story and the others only helped date when the news became public.
- Read through a non-direct route: Axios refused plain requests (HTTP 403) and was read through a web-extraction tool. Not read: the South China Morning Post (HTTP 403 on every request), Bloomberg's Huawei article, Huawei's internal posting of the speech, the funding bill's text and Kaiser's response to the strike notice.
- Considered and not carried: Jaan Tallinn's new call in the Financial Times for a pause on training (FT paywalled; his BBC call ran on 7 December), David Sacks's podcast accusation that Anthropic has captured Washington (commentary), Daniela Amodei's interview with The Atlantic (published 10 December), a study mapping AI labs' shared data suppliers (posted 9 December, outside the window), MiniMax's limited tests of a stronger internal model (its access limits ran on 8 December) and Nasdaq's index reshuffle confirming Anthropic's entry on 21 December (announced 3 December).
- Newsletter leads from the Iris mail bot (12 December file, 6 leads after her 15:00 update): TIME's Person of the Year, Claude Duet and GPT-6.3 Astra were carried by earlier editions; Anthropic's agent-harness anti-patterns (8 December) and the US sale of Google's Gemini glasses (10 December, whose announcement an earlier edition carried) fall outside the 48-hour newsletter window; Beijing's digital-artist card for an AI idol could not be checked against a primary source and is left out.
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 19 threads │ 330 upvotes │ 4,089 comments
├─ 🟡 HN: 36 stories │ 4,722 points │ 1,576 comments
├─ 👩‍💻 dev.to: 12 articles │ 186 reactions │ 148 comments
├─ 🐙 GitHub: 5 items │ 15 reactions │ 45 comments
├─ 🗣️ Top voices: r/technology, r/artificial, r/OpenAI
---
```
