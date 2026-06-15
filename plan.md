# podcasttranscript.io — Product Plan

A podcast transcript product. Same shape as the Whisper-based competitors (SpotScribe,
podcasttranscript.ai), but **more generous**: unlimited free extraction, more credits per
tier, higher caps, lower price. Built by cloning the youtubetranscriptdownload.com stack via
the `scraper-saas-starter` skill.

## Positioning

- **The wedge (margin, not free):** competitors Whisper _everything_ (even YouTube — SpotScribe
  caps free YouTube at 10 min, proving they pay compute for it). We **extract** existing
  transcripts (YouTube captions + RSS transcript tag) at ~$0 cost but charge the same 1 credit —
  so our margin on the high-traffic content is ~100% where they pay Whisper for it. That funds
  more generous credit caps + lower prices than they can afford. Whisper only for the long tail.
- **SEO comes from intent pages, NOT scraped transcripts.** Like YTD, episode transcript pages
  are `noindex, follow` (third-party content = legal/quality grey area). Indexed pages are our
  OWN intent/tool pages: home, show landing pages, format pages, how-to guides, comparisons,
  "transcribe a spotify/apple podcast" pages. Transcript pages can still be free to *read* (no
  login to view) — free-to-read and indexed are separate; the credit gates the *actions*
  (download, copy, formats, AI), not viewing.
- **Brand on podcasts**, but the engine also takes any YouTube URL (free spillover intent). Do
  not market as a generalist transcriber — that's the crowded, moat-less lane.
- Demand is validated: a thin competitor (spotscribe.io) sits at ~118K monthly visits, growing.

## User journey

1. **Discover** — user searches "[show] transcript" / "transcribe a spotify podcast" / "podcast
   to text" and lands on one of our indexed intent pages (home, show landing, how-to, format).
2. **Input** — they **search by show/episode name** or **paste a link** (Spotify / Apple /
   YouTube / RSS). Search hits iTunes Search API → show → episode picker. (Most podcast users
   don't have a URL handy — search is the primary path, paste is secondary.)
3. **Resolve + transcribe** — the waterfall runs (below): existing transcript extracted (free
   to us) or, for audio-only shows, queued for Whisper.
4. **View** — transcript renders on a public, free-to-read page (no login to read, `noindex`):
   player + metadata, timestamped + speaker-labelled lines, search, Summary tab. This is the
   top-of-funnel hook.
5. **Act → gate** — the moment they try to **download / copy / pick a format / run AI**, we
   require **login** (Google), then deduct **credits** (1 for extraction; scaled by length for
   Whisper + AI). Cost is shown on the button before they click.
6. **Convert** — free tier = 10 credits/mo. When they run out or want bulk/API/translation/
   precise mode, they hit the **paywall → subscribe** (Starter/Pro/Business).
7. **Return** — signed-in users get **history** (re-open past transcripts free), saved AI
   outputs, and (paid) bulk + API for repeat/programmatic use.

Monetization moments: the action gate (step 5) and the credit ceiling (step 6). Everything
before step 5 is free and ungated to maximise traffic and trial.

## How we get a transcript (the waterfall)

User pastes a Spotify / Apple / YouTube / RSS link. We resolve, then try sources cheapest-first:

```
1. YouTube + has captions?        → extract captions (FREE, our existing engine)
2. RSS feed has podcast:transcript tag? → use that file (FREE)
3. [optional later] Apple amp-api / Spotify spclient native transcript (cheap, fragile)
4. None of the above?             → resolve RSS MP3 + WHISPER it (credit-gated, async)
```

### Key mechanics

- **Spotify/Apple don't host audio for normal shows** — they're directories over open RSS
  feeds. Resolve any link to the show's RSS `feedUrl` + episode `episodeUrl` (the real MP3 on
  the publisher's CDN, e.g. Megaphone) via the **free iTunes Search API** (the resolver
  SpotScribe uses — confirmed in network trace). Then extract-or-Whisper that MP3.
- **YouTube is its own silo** (not RSS) — already handled by the existing InnerTube engine.
- **Whisper is the LAST resort**, only for audio-only shows with no existing transcript
  anywhere. Big podcasts (JRE, Lex, etc.) are on YouTube → free for us, paid for competitors.
- **Spotify Exclusives/Originals** (no RSS, locked audio) — skip for v1. Even Whisper
  competitors can't get their audio.

## Pricing (subscription + monthly credit cap)

Every transcript costs a credit (same as competitor), but **credit cost scales with length**
for anything compute-proportional (Whisper + AI) — a 3h summary burns ~10× the tokens of a
10-min one, so flat pricing would under-charge long content. Extraction stays flat (cost ~$0
regardless of length). Credits reset monthly; per-tier **duration cap** still bounds the max
Whisper job. Viewing a public transcript page is free (no credit, no login) — the credit is for
download/copy/formats/AI.

**Cost is always shown on the button before the click** (YTD's GemCost pill, e.g. "Chapters
💎3"). Variable-but-shown-upfront is fine; variable-and-surprising is not — keep this pattern.

Length band by duration: **Short ≤20m · Medium 20–60m · Long 1–3h · XL 3h+**

| Action                                   | Short | Medium | Long | XL  |
| ---------------------------------------- | ----- | ------ | ---- | --- |
| Extract transcript (YouTube/RSS)         | 1     | 1      | 1    | 1   |
| Whisper transcript                       | 1     | 2      | 4    | 6   |
| AI summary / chapters / polish / blog    | 1     | 2      | 4    | 6   |

Chat-with-episode is **deprioritized** (low utility for the extract/repurpose job, high cost on
long transcripts). Not in v1; if added later, price by length + gate well, never a headline.

**Single source of truth: one central credit-config file.** All credit costs (the band
thresholds + per-action costs above, plus tier credit caps and prices) live in **one
client-safe config module** (mirror YTD's `lib/summary-config.ts` pattern — no DB/OpenAI
imports so it's importable everywhere). Both the **server** (credit deduction / gating) and the
**UI labels** read from it: the GemCost button pills, the **pricing page** tier table, and the
**landing page** copy ("from N credits", "X transcripts/mo"). Change a number once → every label
and the billing logic update together. Never hardcode a credit cost or price in a page/component.

|                                              | Free     | Starter  | Pro       | Business    |
| -------------------------------------------- | -------- | -------- | --------- | ----------- |
| Price                                        | $0       | $7.99/mo | $14.99/mo | $29.99/mo   |
| Login                                        | required | ✅       | ✅        | ✅          |
| View public transcript pages                 | free     | free     | free      | free        |
| Credits/mo (transcripts + AI, any source)    | 10       | 300      | 1,000     | 3,000       |
| Whisper max episode                          | 30 min   | 2 hr     | 4 hr      | 6 hr        |
| AI summaries · chat · chapters               | trial    | ✅       | ✅        | ✅          |
| Translation                                  | ❌       | ✅       | ✅        | ✅          |
| Bulk extraction                              | ❌       | ✅       | ✅        | ✅          |
| API access                                   | ❌       | ❌       | ✅        | ✅ (higher) |
| Precise mode                                 | ❌       | ❌       | ✅        | ✅          |
| Export formats                               | all      | all      | all       | all         |
| Support                                      | —        | email    | priority  | priority    |

- **Margin:** most transcripts are extracted (~$0 cost) → ~100% margin; only the Whisper
  minority costs us (~$0.36/audio-hour). Starter loses money only if a user Whispers ~22+
  hours/mo (breakage-safe). Duration cap stops one 6h episode wrecking a cheap tier.
- **More generous than competitor** ($6.99/$9.99/$19.99, 5 free credits): more credits per
  tier, cheaper top tier, and free-to-read public transcript pages (no login wall to view).

## Database

- **Own database** (don't share YTD's) — separate product, separate users/billing; sharing
  couples two deployments for no upside.
- **Reuse schema/patterns** via `scraper-saas-starter`: `users`, `apiKeys`,
  `user_transcript_meta`, `transcript_analytics`, credit logic, Stripe — all source-agnostic.
- **One `transcripts` collection with a `source` discriminator** (not separate podcast/youtube
  tables — YouTube podcasts _are_ videos, want one code path):

```ts
{
  source: "youtube" | "podcast",
  sourceId: string,            // videoId OR episode GUID
  captionKind: "youtube" | "rss" | "whisper",  // how we got it → drives free vs credit
  // podcast-only:
  showName?, publisher?, feedUrl?, audioUrl?, episodeUrl?,
  // shared:
  title, duration, transcript: TranscriptLine[], language: string[], ...
}
```

One `getTranscript()` waterfall branches on `source`; `captionKind` records the path.

## Languages

- Extraction returns whatever language the source is in (free non-English transcripts).
- Whisper transcribes 90+ languages natively → non-English shows "just work" on the paid path.
- **Translation** (e.g. Spanish → English) = paid AI feature, credit-gated, cheap LLM pass.
  Fast-follow, not v1. Could backfill into the YouTube product later.

## UI / UX

Port the YTD UI — it's a stronger fit than the competitor's for the extract/repurpose job:
9 export formats (vs their 4), transcript search, click-to-seek timestamps, filename
customization, and the "Create from this video" action ladder (Summary · Polish · Chapters ·
Blog Post). Competitor optimizes for *consuming* (a big permanent chat pane); we optimize for
*extracting + repurposing*, which is what the search intent actually wants. Keep the GemCost
pill so scaled credit costs stay predictable.

## Build scope

- **v1 (mostly a wrapper on the existing app):** clone YTD stack. Add iTunes-Search resolver +
  RSS feed parsing. Serve **extraction-only** (YouTube captions + RSS transcript tag) — no
  Whisper yet. Audio-only-no-transcript episodes show "generate transcript" (not wired). Ship
  fast, validate SEO/traffic thesis. Subscription + signup gating from day one.
- **v2 (the real new system):** Whisper fallback as async background job (NOT a Vercel request
  — long audio times out): queue/worker, temp audio storage, chunking, duration caps, credit
  deduction. The expensive subsystem — build only after v1 proves traffic.
- **Later/optional:** Apple `amp-api` + Spotify `spclient` native extraction (cheap but
  fragile/gray-ToS), translation, bulk, public API.

## Open probes (upside above the free YouTube floor — not blockers)

- Apple `amp-api`: does a captured signature work server-side + stay stable? % coverage on a
  sample. (Biggest coverage, no per-user account farm — probe first.)
- RSS `podcast:transcript` tag: real coverage % across top-N target shows.
- Spotify `spclient`: with an `sp_dc` cookie, % of N popular episodes returning native
  transcript + how fast it rate-limits/bans. (Only if worth the babysitting.)
