---
name: youtube-creator
description: YouTube creator workflow for The Money Future (@MoneyFutureUS) — US finance education, faceless long-form 8–12 min 2x/week + Shorts. Channel context file, 14-command router adapted to this channel, retention scripting, SEO/metadata package, thumbnail brief, Shorts package, upload via YouTube Studio browser, analytics interpretation, monetization rules. Use whenever planning, scripting, packaging, uploading, auditing or analysing videos for this channel.
---

# YouTube Creator — The Money Future

## Channel context (the file every other step reads)

Keep this file current at `~/workspace/muse-produktif/youtube/youtube-context.md` (adapted from the thecraighewitt `youtube-context` template — the single playbook file every YouTube skill reads first). Update it quarterly, or whenever subs, cadence or goals change. Never overwrite a section Reza hasn't mentioned changing.

```markdown
# YouTube Context — The Money Future
> Last updated: 2026-12-08. Read by all YouTube work. Keep it current.

## Channel Overview
- **Channel Name:** The Money Future
- **Handle:** @MoneyFutureUS — https://www.youtube.com/@MoneyFutureUS
- **Channel ID:** UCN4b9l1bAMeCkQRoZryMWFg
- **Niche:** Money and finance, explained simply, for ordinary Americans. General education only.
- **Subscribers:** 2,050 (8 Dec 2026; was 2,055 on 16 Nov 2026 — down 5 in 28 days)
- **Publishing Cadence:** Long-form Tue + Fri 12:00 WIB; Shorts cuts Mon + Thu
- **History:** Rebranded 8 Dec 2026 from "CariNama" (cat/DJ channel). All 157 Shorts privated, 3 long-form deleted. 526,412 lifetime views carried over. Banner still the old mountain banner — replace when Reza decides.

## Target Audience
- **Primary Viewer:** Ordinary American adult, 25–44, who feels money is confusing and wants plain-English explanations with real numbers. Beginner to intermediate.
- **What They Want:** To understand how money actually works — crisis, interest, housing, retirement — without jargon and without being sold something.
- **Why They'd Subscribe:** Every video makes one money idea finally make sense, in ~10 minutes, with numbers from public sources.
- **Pain Points:** Jargon, get-rich-quick hype, advice that assumes they are already rich.
- **Aspirations:** Financial confidence; making better decisions with the money they have.

## Positioning
- **Unique Angle:** Faceless 3D-animated explainers (Remotion, frame-by-frame animation) + "Explained Like You're 5" simplicity + one big analogy per video + one concrete number per chapter. No face, no hype, no luxury flex.
- **Panutan (ATM-studied, structure only — never copy sentences/titles/thumbnails):**
  - Magnates Media (1.86M subs) — business-documentary story, hook = strongest claim + one big metaphor, camera never still.
  - Alux (5.1M subs) — listicle discipline (numbered items, one number + one lesson each), NOT its luxury/get-rich-fast tone.
  - Casual Finance, Crayon Capital ("X Explained Like You're 5"), Uncle John Financial — direct finance-explainer references.
- **Competitive gap:** Magnates is 20–40 min, 1/month; Alux is luxury-toned. The Money Future is 8–12 min, 2x/week, ordinary-person viewpoint, plain English.

## Content Pillars
| Pillar | % | Description | Example topics |
|---|---|---|---|
| Money crises & systems | 40% | How the system broke or works | 2008 crisis, banks, inflation |
| Everyday money math | 35% | Decisions ordinary people face | Rent vs buy, compound interest, 401(k) |
| Wealth-building basics | 25% | Slow, boring, real | Roth IRA, index habits, debt payoff |

## Video Format
- **Primary Format:** Faceless 3D animation (Remotion + three.js), whiteboard/line-diagram house style, navy + gold.
- **Target Length:** Long-form 8–12 min; Shorts 30–60 s (1 number + 1 lesson each).
- **Style:** Calm plain-English narration (~135 wpm), Magnates-style hook, Alux-style numbered beats.
- **Voice:** Kokoro local TTS (testing) or human — see `voiceover` skill. Never ElevenLabs (parked) or paid TTS without Reza approval.

## Goals
- **Watch hours:** 4,000 hours before 31 Jan 2027 (YPP threshold rises to 8,000 hours for new applicants from 1 Feb 2027). Current: ~1 hour in the last 365 days. This is aggressive, not guaranteed.
- **Subscribers:** threshold already met (1,000+). Grow steadily; no subscriber target promised.
- **CTR:** target 5–8% on long-form (benchmark range, not a promise). **AVD:** target 40–50% average view duration.
- **Primary CTA:** Subscribe + watch the next video (end screen). **Secondary CTA:** comment with a money question.

## Current State
- **What's Working:** Channel cleaned and rebranded; video #1 script + storyboard approved; production running on InstaBox + SimularBox.
- **What's Not Working:** 0 uploads in 90 days; watch time ~1 hour; banner is stale; 2FA not enabled (Studio shows promotions unavailable — do not change without Reza).
- **Open Questions:** Voiceover final choice (Kokoro test pending); banner design; thumbnail A/B process once videos exist.

## Constraints
- **Time:** Studio is Davina + boxes; Reza is phone-only, approves exact video/title/description/thumbnail before upload.
- **Budget:** $0 additional spend. No paid subscriptions, APIs, TTS, assets, or cloud render.
- **Rules:** General education only; "not financial advice" disclaimer in video + description; figures sourced (IRS/Fed/BLS/Treasury); no crypto, no get-rich-quick, no personal financial advice; never present another creator's analytics as ours.
```

## Command router (adapted from AgriciDaniel `claude-youtube`, 14 commands)

Run the router, not the raw skill: before ANY command, read `youtube-context.md` above. If the request spans commands, run them in order and pass outputs along.

| Command | What it does here | Applies? |
|---|---|---|
| `/youtube audit` | Full channel health check (SEO, performance, content, monetisation) | YES — quarterly, or when growth stalls. 4 parallel checks; report in one page. |
| `/youtube seo` | SEO package: 3 title variants, description, tags, chapters, hashtags, VideoObject schema | YES — every video. |
| `/youtube script` | Retention-engineered script: hook/intro/blocks, pattern interrupt every 60–90 s, CTA placement | YES — but the studio's own script format (script + storyboard PDF, EN + ID) is the deliverable; this command supplies the retention structure inside it. |
| `/youtube hook` | 5 hook variants (shock, problem-agitation, story, curiosity-gap, social proof) with drop-off risk ratings | YES — hook is written first and tested in the 20 s preview. |
| `/youtube thumbnail` | Thumbnail brief: 3 A/B variants, colour hex codes, composition specs, title-thumbnail synergy check | YES — brief only; thumbnails are generated with the studio image tool in navy + gold house style (never NanoBanana/Gemini image gen without Reza's say-so). |
| `/youtube strategy` | Channel strategy, positioning, niche | YES — on rebrand or quarterly. The context file IS the strategy record. |
| `/youtube calendar` | Content calendar, upload schedule | YES — Tue/Fri long-form + Mon/Thu Shorts; keep the 10-idea list (video #1 = 2008 crisis) as the backlog. |
| `/youtube shorts` | Shorts package: hook in 1 s, 1 number + 1 lesson, loop-friendly ending | YES — via `remotion-shorts` skill for production; this command supplies the package (title, caption, hashtags). |
| `/youtube analyze` | Interpret Studio analytics: CTR, AVD, retention curve, traffic sources | YES — only with the channel's OWN Studio numbers. Never another creator's analytics presented as ours. |
| `/youtube repurpose` | Long-form → Shorts cuts, cross-platform | YES — 3 Shorts per long-form (from the script's 3 strongest number-beats). No cross-posting to other platforms without Reza's decision. |
| `/youtube monetize` | Monetisation plan | YES, narrowly — YPP watch-hour math only (see below). No brand deals, memberships or sponsorships without Reza. |
| `/youtube competitor` | Competitor research (ATM method) | YES — via `atm-research` skill (Amati, Tiru, Modifikasi). Public text/web only; no login, subscribe, contact, or pirated downloads. Never copy sentences, titles, thumbnails or voice. |
| `/youtube metadata` | Upload metadata package + pre-publish checklist | YES — every upload. Reza approves the exact package first. |
| `/youtube ideate` | Ranked video ideas from audience gaps, SERP, trends | YES — ideas are scored against pillars + evergreen value + production cost; top 10 list lives in the context file's backlog. |

**Not adopted from claude-youtube:** DataForSEO MCP (paid API — $0 rule), NanoBanana thumbnail generation (Gemini image gen — not the studio route), the 6 Python execution scripts as-is (they need `YOUTUBE_API_KEY` + OAuth — see "API keys" below; the quota math is still useful: Data API v3 daily quota 10,000 units; `fetch_channel_data.py` ~16 units; competitor search 100 units/search), and the 4-parallel-agent audit pattern as a literal spawn (run the 4 checks sequentially in one pass unless the parent agent explicitly wants parallel agents).

**Not adopted from thecraighewitt suite:** the interactive 4-round question flow (the context file is already filled in from Reza's decisions — do not re-interrogate him). Adopted: the context-file-as-single-source-of-truth pattern, the red-flags diagnostic (too many pillars, vague audience, unrealistic cadence, copying a big channel's strategy), and the "strategy evolves — update quarterly" rule.

## Retention scripting (the house formula)

1. **Hook, first 5 seconds:** the strongest claim in the video, in plain words, plus one visual metaphor already moving. No channel intro, no "welcome back", no logo sting. (Video #1: "In 2008, the entire world economy almost stopped — because of houses.")
2. **Pattern interrupt every 60–90 seconds:** a new visual, a new number on screen, a question to the viewer, or a scene change. Never 90 seconds of the same shot.
3. **One big analogy, used consistently** (video #1: the rotten-fruit box). One concrete number + one lesson per chapter. Numbers appear large on screen when spoken; freeze frame only on big numbers.
4. **Chapters:** every video has named chapters (also used as YouTube chapters in the description). Each chapter ends with a one-line payoff that makes the viewer stay for the next.
5. **CTA placement:** one soft CTA mid-video ("if this finally makes sense, subscribe"), one end-screen CTA (next video by title). Never a CTA in the first 60 seconds.
6. **Viewer test (Reza's rule):** before ACC, watch the 20 s preview and ask: would a random scroller keep watching or skip? If skip, revise the shot. Frame-by-frame animation only — no static image with zoom in/out (see `remotion-video-production`, "Arah animasi").

## SEO / metadata package template (per video)

Deliver this as a one-page package for Reza's approval, then use it verbatim at upload:

- **Title (3 variants, pick 1):** [A] plain + curiosity, [B] number-led, [C] "Explained Like You're 5" format. Max 70 chars, keyword in the first 40. No clickbait that the video doesn't deliver; no "INSANE"/"SHOCKING" (Magnates-style hype words are not ours).
- **Description:** first 2 lines = the hook + what the viewer learns (visible before "more"). Then chapters with timestamps, then sources (IRS/Fed/BLS/Treasury links or names), then the disclaimer: "This channel is for general education only and is not financial advice." Then subscribe line + upload schedule.
- **Tags (10–15):** 3 exact-topic, 5 adjacent, 2 channel-brand (`The Money Future`, `MoneyFutureUS`), rest long-tail. No tag stuffing, no misleading tags.
- **Chapters:** from the script scenes, timestamps after the final render (never guess timestamps before the render exists).
- **Hashtags (max 3, in description):** e.g. `#MoneyExplained #PersonalFinance #2008Crisis`.
- **Thumbnail brief:** 3 A/B variants (see below), navy + gold, one focal image + max 4 words, face-free (faceless channel — no stock face, no fake person).
- **End screen:** next video by title + subscribe element, last 20 s.

## Thumbnail brief template (house style)

- **Canvas:** 1280×720, 16:9. **Palette:** navy `#0B1F3A` background, gold `#D4A017` accent, white text. One focal image (the video's core metaphor — e.g. the rotten-fruit box), max 4 words, high contrast, readable at 120 px wide.
- **Variant A:** metaphor + number ("$700 BILLION"). **Variant B:** metaphor + question ("WHO PAID FOR IT?"). **Variant C:** metaphor only, no text (for A/B test once data exists).
- **Title–thumbnail synergy check:** the thumbnail must not promise what the title doesn't, and vice versa. If they disagree, fix the weaker one.
- Generate with the studio image tool; keep the brief + the 3 variants in `~/workspace/muse-produktif/youtube/thumbnails/<video-slug>/`.

## Shorts package (per long-form video)

- 3 cuts per long-form, from the script's 3 strongest number-beats. 30–60 s, 9:16, stick-figure / whiteboard grammar (`remotion-shorts` skill).
- Each Short: hook in 1 s (number or question on screen), 1 number + 1 lesson, loop-friendly ending (last line echoes the first).
- Package per Short: title (≤60 chars), caption (≤100 chars), 3 hashtags, link to the long-form in the description/pinned comment.
- Schedule: Mon + Thu (the 3rd cut floats to the next free slot — never bundle two Shorts on one day without Reza's say-so).

## Upload + scheduling (browser route only)

- **vidIQ CANNOT upload, edit, or publish videos** — research/analytics only, and its connect flow is broken (aap.vidiq.com NXDOMAIN, 8 Dec 2026). Do not re-ask Reza about vidIQ unless he raises it.
- Upload/schedule/clean/tidy goes via **YouTube Studio in the browser**, same pattern as Facebook: Davina prepares the exact video + title + description + thumbnail, Reza approves that exact version first, then Davina uploads/schedules and checks the live link.
- **Upload checklist (pre-publish, every video):** video file verified (ffprobe + watched start/middle/end) → title/description/tags/chapters from the approved package → thumbnail uploaded → "not financial advice" in description → visibility Scheduled (Tue/Fri 12:00 WIB) or Private for Reza's final check → end screen + cards set → live link checked after publish.
- **Never:** upload without Reza's approval of the exact package; change monetisation settings; touch the banner unless Reza asks; delete or private a published video without Reza's explicit order.

## Analytics interpretation (own numbers only)

- Read metrics only from YouTube Studio for this channel (screenshots Reza shares, or the browser Studio session). **Never present another creator's analytics as The Money Future's.**
- Hierarchy: watch hours (the YPP goal) → average view duration % → CTR → views → subs gained per video. A video with high CTR but low AVD is a packaging win and a content miss — say so.
- Benchmarks (ranges, not promises; cite the source file when used): long-form CTR 5–8%, AVD 40–50%, Shorts view-through is not comparable to long-form AVD — never compare them directly.
- Report format: one line per video (views, AVD, CTR, watch hours added), then one sentence on what to repeat and one on what to fix. No vanity reporting.

## Monetization rules

- **YPP:** 1,000 subs (met) + 4,000 watch hours. Deadline: **4,000 hours before 31 Jan 2027** — from 1 Feb 2027 the threshold for new applicants rises to 8,000 hours. Current: ~1 hour in the last 365 days. Aggressive, not guaranteed; never promise a monetisation date.
- **RPM context (benchmarks, not promises):** US finance RPM roughly $8–$20 per 1,000 views (CPM $15–$50) vs tech $4–$12 — ranges from 2026 benchmarks, recorded in the finance-vs-tech research. Never quote a revenue forecast as fact.
- **Forbidden:** get-rich-quick promises, crypto promotion, personal financial advice, "guaranteed returns", luxury flex as aspiration. Any brand deal, sponsorship, membership or affiliate offer needs Reza's explicit approval before even a reply.
- **API keys (needs Reza decision, do not proceed alone):** YouTube Data API v3 key (`YOUTUBE_API_KEY`) for channel/video fetching (~16 units per channel fetch, 10,000 units/day quota) and OAuth for private Analytics API access. The channel can be run entirely without them (manual Studio data) — the key is an efficiency upgrade, not a blocker. No key is stored anywhere until Reza approves it.

## Sources (studied as text only, 8 Dec 2026)

- AgriciDaniel/claude-youtube (MIT, 513 stars, Beta, 39 files, 5,300+ lines md, 1,300+ lines Python, 14 sub-skills, 9 reference guides, 9 channel templates, 6 execution scripts) — command router, context-gathering protocol, reference-file map, execution-script quota table, quality gates. DataForSEO, NanoBanana, and the API scripts NOT adopted (paid / needs keys).
- thecraighewitt/skills, `youtube-context` (MIT, repo ~175–185 stars, 15 YouTube skills in the suite) — the context-file pattern, 4-round questions (adapted, not re-asked), red-flags diagnostic, output template. Related suite skills noted, not copied: channel-audit, hook-writing, retention-editing, thumbnail-design, script-structure, video-analysis, idea-generation, audience-research, end-screen-cta.
- Studio rules it plugs into: `atm-research` (competitor study), `remotion-video-production` + `remotion-shorts` (production), `voiceover` (narration), `social-content-performance` (analytics discipline — own numbers only), `copywriting` (titles/hooks).
