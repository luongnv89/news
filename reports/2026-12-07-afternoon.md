# The AI Gazette — Afternoon edition, Monday 7 December 2026

*Models, machines, and matters of consequence*

- Issue: 2026-12-07-afternoon
- Issued: 7 Dec 2026, 16:08 CET (Paris)
- Reporting window: 7 Dec 2026, 05:37 CET to 7 Dec 2026, 16:05 CET
- Timezone: Europe/Paris
- Previous issue: 2026-12-07-morning
- Price: Complimentary

## Editor's note

This edition covers the **ten and a half hours** since this morning's edition. There is **no new frontier model**. The pause debate moved to Congress: Senator Elissa Slotkin called for an **immediate pause on frontier AI**, new data centres and top chip sales to China, hours after Dario Amodei said Anthropic would back a pause only if China joined. Britain agreed to buy **£146.8 million** of hardware from three home-grown AI chip start-ups; Meta brought its Muse agent to the EU; Cohere released Transcribe 2 and a 450-million-parameter Nano version; DatologyAI raised $100 million; and Bloomsbury received the first payment from Anthropic's book-piracy settlement. In research, Vitalik Buterin took apart one of this autumn's AI-found algorithms and argued that most such results are too costly to use.

## The News

### Cohere releases Transcribe 2, an open 2-billion-parameter speech model with word timestamps, and a 450-million-parameter Nano for consumer devices

*Models · New*

**Published:** 7 Dec 2026, 15:00 CET

Cohere released **Cohere Transcribe 2** on Monday, an open-weight, 2-billion-parameter speech recognition model for 14 languages under the **Apache 2.0 licence**, and a smaller **Transcribe 2 Nano** with 450 million parameters that TechCrunch says can run on consumer devices.

Both add word-level timestamps, automatic language detection and a choice of verbatim or clean transcripts. On the Open ASR leaderboard's nine sets, Cohere's model card reports an average English word error rate of 4.97% for Transcribe 2 and 5.77% for Nano, against 6.72% for its March model.

Cohere also claims Transcribe 2 is the highest-ranked open model on Hugging Face's Open ASR leaderboard and beats closed models such as ElevenLabs Scribe v3, TechCrunch reports.

**Analysis — why it matters:** *Analysis: a speech model small enough for a laptop or phone, under a permissive licence, lets dictation and note-taking apps keep audio on the device instead of sending it to a cloud service.*

**Caveat:** The error rates are **Cohere's own measurements**; the leaderboard ranking claim was not independently checked here. The model repositories were created on 4 December and updated on 7 December.

**Sources:**

1. [Hugging Face: CohereLabs/cohere-transcribe-2.0 model card](<https://huggingface.co/CohereLabs/cohere-transcribe-2.0>) — primary source. Checked: 7 Dec 2026, 16:05 CET
2. [Hugging Face: CohereLabs/cohere-transcribe-2.0-nano](<https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano>) — primary source. Checked: 7 Dec 2026, 16:05 CET
3. [TechCrunch: Cohere updates its open-source transcription model, launches a nano version](<https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/>) — reporting. Checked: 7 Dec 2026, 16:05 CET

### UPDATE: Meta launches its Muse agent in the European Union, two weeks after Britain, for adults on iOS, Android and the web

*Coding & agents · Updated*

**Published:** 7 Dec 2026

Meta launched its **Muse personal AI agent in the European Union** on Monday, Reuters reports, for people aged 18 and over on iOS, Android and muse.ai. It is free, with paid plans for heavier use, and Meta said Muse will reach its AI glasses in the EU 'in the months ahead'.

Update to this journal's 24 November afternoon edition, which reported Muse's UK launch. The new development is the EU rollout: the apps appeared in EU stores before Meta confirmed the launch, and The Verge noted on Monday that Meta had not yet named countries or prices. Meta told Reuters that **Muse conversations are not shared with its advertising systems**.

Muse handles tasks such as booking travel and sending emails. Meta launched it in the US on 8 September and last week began a limited run of the $299 Muse Charm device.

**Analysis — why it matters:** *Analysis: an agent that acts on users' email, purchases and bookings is now live in the market with the strictest data rules, so how it handles EU privacy and consumer law becomes a test for every agent maker.*

**Caveat:** Country list and euro prices were not published by the time of checking; the advertising statement is Meta's claim.

**Community reaction (opinion, not verified fact):**

> “Muse AI agent is now available in EU, including its mobile apps for iOS and Android!” — [AI News \| TestingCatalog (@testingcatalog)](<https://x.com/testingcatalog/status/2129849096051601865>)

**Sources:**

1. [Reuters (via Euronext): Meta launches Muse AI agent in EU](<https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu>) — reporting. Checked: 7 Dec 2026, 16:05 CET
2. [The Verge: Meta Muse arrives in the EU](<https://theverge.com/ai-artificial-intelligence/1051155/meta-muse-arrives-in-the-eu>) — reporting. Checked: 7 Dec 2026, 16:05 CET
3. [TestingCatalog (@testingcatalog) on X](<https://x.com/testingcatalog/status/2129849096051601865>) — community. Checked: 7 Dec 2026, 16:02 CET

### Vitalik Buterin takes apart an AI-found multiplication algorithm and argues most AI maths results are too costly to use, with elliptic-curve attacks a likely exception

*Research · New*

**Published:** 7 Dec 2026

In an essay posted on Monday, Ethereum co-founder Vitalik Buterin walks through how an **AI-found sub-n-log-n integer multiplication algorithm** works, one of the results in OpenAI's openai/math repository, which dates the preprint 23 September 2026.

His conclusion is that most such results are **"galactic"**: faster in theory, but with overheads so large that they do not matter at any practical size. 'AI math is the same, using the same basic Lego bricks, but keeping 6089 objects in its head at once instead,' he writes, and he predicts **diminishing returns from greater complexity**.

He makes an exception for the rumoured elliptic-curve attack behind this month's encryption warnings: there, he argues, it is 'very plausible that the break will be "meaningful" and non-galactic', because better exponential-time attacks overcome large constant factors more easily, as happened with factoring.

**Analysis — why it matters:** *Analysis: a widely read explanation that separates AI maths results that matter in practice from those that only improve theory, published as governments and labs argue over the cryptography findings.*

**Caveat:** This is **an opinion essay**, not peer-reviewed research; the elliptic-curve attack it discusses has not been published.

**Community reaction (opinion, not verified fact):**

> “The explanation of the proof is dense and only worth skimming, unless you’re a math PhD I guess. But the opinion piece afterward is definitely worth reading and I largely agree with it.” — [jkhdigital](<https://news.ycombinator.com/item?id=50793760>)

**Sources:**

1. [Vitalik Buterin: What AI math is like: a look into the sub-n-log-n multiplication algorithm](<https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html>) — primary source. Checked: 7 Dec 2026, 16:05 CET
2. [GitHub: openai/math preprint, Integer multiplication below n log n](<https://github.com/openai/math/tree/main/preprints/Integer-multiplication-below-n-log-n-September-23-2026>) — primary source. Checked: 7 Dec 2026, 16:05 CET
3. [Hacker News discussion of the essay](<https://news.ycombinator.com/item?id=50792109>) — community. Checked: 7 Dec 2026, 16:05 CET

### Senator Slotkin calls for an immediate pause on frontier AI, new data centres and top chip sales to China, as Amodei says Anthropic would join only a pause that includes China

*Industry & policy · New*

**Published:** 7 Dec 2026, 12:00 CET

In an interview with TIME published at 12:00 Paris time on Monday, Senator Elissa Slotkin, a Michigan Democrat, called for the first time for an **immediate, temporary pause** on three things: the development of frontier AI models and so-called recursive self-improvement, the construction of new data centres until states set their own safeguards, and the export of the highest-capacity US AI chips to China.

She also proposed a **joint House-Senate committee on AI safety**, modelled on the Joint Committee on Atomic Energy of 1946, an independent AI Safety Agency that would test new models before release, and an 'AI Bill of Rights', TIME reports. 'If you care about AI competition with China, the single most profound and important thing we can do to preserve American safety and preserve American advantage in the AI competition is to immediately—and with force—shut down the export of Nvidia chips to the Chinese government,' she told the magazine.

TIME notes that her agenda is not the consensus position among Democrats, who take control of both chambers in January, and that President Trump has encouraged the industry to police itself. No bill text or pause length has been published.

Earlier on Monday, at 04:31 Paris time, an hour before this journal's morning window closed, Anthropic's chief executive Dario Amodei restated his position on X: Anthropic and the US industry 'should not unilaterally pause', but 'if there was a truly global, verifiable pause that included China, then yes, we should do it.' Background: his two 'pacing' letters were covered in the weekly edition of 6 December.

**Analysis — why it matters:** *Analysis: a pause on frontier AI has moved from lab letters and activists to a senator who expects to help write the rules in the next Congress. The chip-export part has the clearest legal route, since exports are already controlled; a pause on private model training has no existing mechanism.*

**Caveat:** This is **a proposal in an interview**, not legislation. The pause's length and how 'frontier' would be defined are not given. Amodei's post came before this edition's window and is included as context.

**Community reaction (opinion, not verified fact):**

> “It's frustrating that Dario treats this as some exogenous fact, instead of a near-direct result of his rhetoric and policies he has been promoting.” — [David Manheim (@davidmanheim)](<https://x.com/davidmanheim/status/2129829015074857181>)

**Sources:**

1. [TIME: Exclusive: Slotkin Calls for Pause on Advanced AI Development, Chip Sales to China](<https://time.com/article/2026/12/07/slotkin-calls-for-pause-on-advanced-ai-development-chip-sales-to-china>) — reporting. Checked: 7 Dec 2026, 16:05 CET
2. [Dario Amodei (@DarioAmodei) on X, 04:31 Paris time, 7 December](<https://x.com/DarioAmodei/status/2129780817027379486>) — primary source. Checked: 7 Dec 2026, 16:02 CET
3. [David Manheim (@davidmanheim) on X](<https://x.com/davidmanheim/status/2129829015074857181>) — community. Checked: 7 Dec 2026, 16:02 CET

### Britain will buy £146.8 million of hardware from AI chip start-ups Fractile, OLIX and Lumai for its national AI supercomputer

*Industry & policy · New*

**Published:** 7 Dec 2026, 10:15 CET

The UK government said on Monday it will act as an early customer for three British AI chip start-ups, with contracts worth **£146.8 million** for **Fractile, OLIX and Lumai** under what it calls a first-of-its-kind Advanced Market Commitment. GOV.UK published the release at 10:15 Paris time; the text itself is dated 6 December.

The hardware will go into the UK's **£750 million AI supercomputing system**, the AI Research Resource, which is based in Bristol and Cambridge and open to academics, researchers and businesses. Lumai's chief executive said the government had selected its Iris servers, and Fractile's said it would help give UK researchers and public bodies such as the AI Security Institute access to frontier AI processing.

The government says the commitment will create more than 450 jobs. It does not give each company's share, the number of units or a delivery date. Business Secretary Jonathan Reynolds called it 'buying from UK companies building one of the most advanced technologies on the planet'. Background: Fractile's state-backed funding round was covered in this journal's 11 November afternoon edition.

**Analysis — why it matters:** *Analysis: the state is buying unproven chips rather than only funding research, the approach governments have used for vaccines. Whether it works depends on terms that have not been published.*

**Caveat:** Government claims: **the split, volumes and timetable are unpublished**, and the 450-jobs figure has no deadline.

**Sources:**

1. [GOV.UK: British AI hardware pioneers backed with over £140 million in further support for industries of the future](<https://www.gov.uk/government/news/british-ai-hardware-pioneers-backed-with-over-140-million-in-further-support-for-industries-of-the-future>) — primary source. Checked: 7 Dec 2026, 16:05 CET

### DatologyAI raises $100 million at a $1 billion valuation to help companies train their own models instead of renting OpenAI's or Anthropic's

*Industry & policy · New*

**Published:** 7 Dec 2026

DatologyAI, a start-up that selects and generates training data inside a customer's own cloud, has raised **$100 million at a $1 billion valuation**, the company said on Monday, Reuters reports. Bain Capital Ventures and New Enterprise Associates co-led the Series B.

Chief executive Ari Morcos told Reuters that recurring revenue was **just under $3 million at the start of 2026**, that two of the 'Magnificent Seven' tech companies are customers, and that its methods cut the computing needed to train a model by 10 to 150 times depending on the case. It curated the data for Thomson Reuters' Thomson-1 legal model.

The money will pay for computing, hiring and expansion into video, audio and robotics, Morcos said. Datology was founded in 2023 by former Meta and DeepMind researchers and had raised about $57.7 million before this round.

**Analysis — why it matters:** *Analysis: investors are betting that more companies will build their own models; the valuation is large next to the revenue figure Datology gave.*

**Caveat:** The compute savings are **company claims**. Thomson Reuters, a customer, owns Reuters.

**Sources:**

1. [Reuters (via PiQ Markets): AI data startup Datology raises $100 million at $1 billion valuation](<https://piqmarkets.com/reuters/ai-data-startup-datology-raises-100-million-at-1-billion-valuation-2026-12-07-10-23-19>) — reporting. Checked: 7 Dec 2026, 16:05 CET

### Harry Potter publisher Bloomsbury receives £7.2 million, the first payment it has had from Anthropic's $1.5 billion book-piracy settlement

*Industry & policy · New*

**Published:** 7 Dec 2026

Bloomsbury said on Monday it has received **£7.2 million** as the first payment from the settlement of the US class action against Anthropic over pirated books, the Independent reports, and that it continues to take part in the process for future instalments.

The **$1.5 billion settlement**, said to be the largest known copyright payout in US history, followed a suit by authors led by Andrea Bartz alleging that Anthropic downloaded pirated books to train its models. About 91% of the 482,000 works covered have been claimed, the report says.

**Analysis — why it matters:** *Analysis: money from the first big AI copyright settlement is now reaching rights holders, a reference point for the dozens of similar suits still in court.*

**Caveat:** Bloomsbury has not said how much more it expects or when; its own statement was not read here, only the Independent's report of it.

**Sources:**

1. [The Independent (via Yahoo Finance UK): Bloomsbury nets initial £7.2m payout from Anthropic in US copyright settlement](<https://uk.finance.yahoo.com/news/bloomsbury-nets-initial-7-2m-091046354.html>) — reporting. Checked: 7 Dec 2026, 16:05 CET

## Key patterns (editorial analysis)

- Calls to slow frontier AI now come from a US senator as well as lab chiefs, but both tie a pause to **controls on China** (slotkin-ai-pause-proposal).
- Governments and investors are backing alternatives to the dominant suppliers: British chips for a national supercomputer, and data tools for firms that want **their own models** (uk-ai-chip-advanced-market-commitment, datologyai-series-b).
- Open models keep shrinking to fit users' own devices, as Cohere's **450-million-parameter** speech model shows (cohere-transcribe-2).

## Source coverage

- Engine version: 4.6.0
- Engine ran this edition: yes
- Engine look-back: 2 days

### Source status

- reddit: ok, partial (19 threads; Reddit blocked direct requests with HTTP 403; the Arctic Shift archive supplied posts)
- hackernews: ok (28 stories)
- github: ok (2 items)
- devto: ok (12 articles; tags ai and llm)
- youtube: not searched (yt-dlp not available on this machine)
- polymarket: not used: blocked in France (ANJ)
- x: 5 posts read via web search + public oEmbed (partial; not a full X search)

### Notes

- The installed last30days engine (4.6.0) finished (exit 0) with evidence from Reddit, Hacker News, dev.to and GitHub. Its top cluster was Vitalik Buterin's essay; its other clusters were stories earlier editions carried. The other stories here were found through news feeds, a Hacker News scan of the window and web searches, then checked against primary sources.
- Window: from 05:37 Paris time on Monday 7 December (the morning edition) to 16:05 the same day.
- Polymarket not used: blocked in France (ANJ). YouTube not searched (not available on this machine). Reddit returned results only through the Arctic Shift archive, because Reddit blocked direct requests (HTTP 403), so Reddit coverage was partial.
- X: 5 posts read via web search + public oEmbed (partial; not a full X search). Four site:x.com searches; Dario Amodei's own post gives the time of his statement. No X login, cookies or key was used.
- Not read: the Lansing State Journal's copy of the Detroit Free Press report on Slotkin answered HTTP 402 (paywalled) and was not used; Reuters' own site (the Muse and Datology reports are cited from Euronext and PiQ Markets copies); The Bookseller returned no article text; Bloomsbury's own trading statement.
- Newsletter leads from the Iris mail bot (file for 7 December, three leads without source links): YouTube's payout change for fully AI-generated tracks (posted 4 December), Sabi's EEG-to-language-model result and Sundar Pichai's 100-trillion-token figure for Gemini 4 Neon (posted 4 December). The two dated leads fall outside the 48-hour limit; the Sabi lead could not be tied to a dated primary source in this window. None was carried.
- Considered and not carried: Tesla and SpaceX ending merger talks (8-K filings at 12:45 and 13:28 Paris time; earlier editions judged the merger talks not an AI development), F5's purchase of Zenity (announced 3 December), Tidal's AI-music removal (announced 24 November and carried then) and Sam Altman's podcast remarks on government oversight of cryptography (posted 6 December).
- No browser-cookie access, optional service or credential signup, paid enrichment, TLS bypass, Job Alerts edits or schedule changes were used. Research logs and full provenance remain private.

### Engine footer (verbatim)

```text
---
✅ All agents reported back!
├─ 🟠 Reddit: 19 threads │ 3,229 upvotes │ 3,686 comments
├─ 🟡 HN: 28 stories │ 2,350 points │ 1,107 comments
├─ 👩‍💻 dev.to: 12 articles │ 158 reactions │ 89 comments
├─ 🐙 GitHub: 2 items │ 9 reactions │ 9 comments
├─ 🗣️ Top voices: r/singularity, r/artificial, r/technology
---
```
