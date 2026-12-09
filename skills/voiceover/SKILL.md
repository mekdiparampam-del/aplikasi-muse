---
name: voiceover
description: Script-to-voiceover workflow for The Money Future (US finance explainer channel, English, long-form 8–12 min + Shorts). Free/local-first TTS ladder (Kokoro local first), audio-first timing for Remotion, VO direction, word timings for captions, and QC. Use whenever a video needs narration, a voice is chosen or tested, VO audio is generated, or VO timing drives a Remotion composition.
---

# Voiceover — The Money Future

## Channel voice (locked direction)

- **One narrator voice for the whole channel.** Calm, plain American English, warm but authoritative — a teacher explaining to a smart friend, never a hype salesman, never a whisper-ASMR voice.
- **Pace: ~135 words/minute** (video #1: ~1,420 words ≈ 10:30). Numbers are spoken slowly, one beat per number, because a number the viewer misses is a number wasted.
- **Pronunciation rules:** write numbers as they should sound in the script ("seven hundred billion dollars", "two thousand one hundred dollars per person"), never as bare digits the engine has to guess. Expand every abbreviation on first use in the VO text: "C-D-O" (spell it), "M-B-S" (spell it), "TARP" → "the Troubled Asset Relief Program, known as TARP".
- **Freeze-frame beats:** when a big number appears on screen ($700B, $2,100/person), the VO pauses ~0.8 s after speaking it so the number lands. The freeze is a VO decision, not just a visual one — mark it in the script as `[beat]`.
- **No vocal gimmicks:** no character voices, no accents for effect, no laughing/crying tags in the narration. The story carries the emotion; the voice stays steady.

## Free/local-first ladder (use in this order)

### 1. Kokoro TTS — local (PRIMARY, being tested)

- **Status: TEST IN PROGRESS on a box (SimularBox/InstaBox), 8 Dec 2026.** Do not claim it works until the test report says so. Until then, videos ship silent + SFX + music.
- What it is: Kokoro-82M, open-weight TTS by hexgrad, Apache 2.0 licence (free for personal and commercial use), 82M parameters, runs on CPU, 54 voices in 8 languages.
- Install (on a box, never on the Muse VM for production): `pip install torch --index-url https://download.pytorch.org/whl/cpu` (CPU build, ~1.5 GB — the default pip install pulls ~5.9 GB of CUDA libraries, avoid it), then `pip install "kokoro>=0.9.4" soundfile`, plus system package `espeak-ng`. Python 3.10–3.12 only — pip on 3.13 fails to find a matching distribution.
- Minimal use:
  ```python
  from kokoro import KPipeline
  import soundfile as sf
  pipeline = KPipeline(lang_code='a')  # 'a' = American English
  for i, (gs, ps, audio) in enumerate(pipeline(text, voice='af_heart', speed=1)):
      sf.write(f'scene1_{i}.wav', audio, 24000)
  ```
  Output is 24 kHz WAV. Upsample/resample to 48 kHz only at the final mix if the Remotion composition needs it — never claim the VO is "48 kHz native".
- Voice shortlist for The Money Future (American English, female first — the channel's narrator is a calm female voice; test male only if Reza asks):
  - `af_heart` (grade A, warm) — **first choice to test**
  - `af_bella` (grade A-, clear) — second choice
  - `af_nicole` (B-) — fallback
  - Male fallbacks: `am_adam`, `am_michael`
  - Voice blending is supported (`voice='af_heart,af_bella'`) — do not blend until a single voice has been tested and rejected, and never blend two voices to imitate a real person.
- Test protocol (one box, one scene): synthesise Scene 1 hook (~30 s, ~70 words) with `af_heart` at speed 1.0. Listen to the whole clip. Score: (a) naturalness 1–5, (b) US accent correct, (c) no robotic artefacts on "2008", "mortgage", "billion", (d) measured wpm. Record the result in the video's production notes. If it fails, try `af_bella` once, then stop and report — do not burn the box trying every voice.
- Limits to respect: Kokoro does not clone voices. It has no SSML. Long text must be split per scene (never one 1,400-word call — split by scene, then concat with ffmpeg). Speed parameter changes pacing, not pitch; keep speed 1.0 unless the listen-through says otherwise.

### 2. oma-voice pattern — local backend (SECOND, pattern only)

- Source studied: first-fluke/oh-my-agent, `oma-voice` (MIT, repo ~1.3K stars, SKILL.md 196 lines, 8 Dec 2026). Local-first TTS/STT via a Voicebox desktop app + MCP server (`http://127.0.0.1:17493/mcp`, tools `voicebox_speak`, `voicebox_transcribe`, `voicebox_list_profiles`).
- What was adopted: the **pattern**, not the dependency — intent routing (notify / asset / transcribe), voice-profile resolution from config, output layout (`output.{wav|mp3}` + `manifest.json` per generation), guardrails (TTS cap 5,000 chars per call, warn at 2,000; STT cap 30 min; never auto-chunk without asking; manifest required for every persisted output).
- What was NOT adopted: the Voicebox desktop app itself (needs a desktop install + MCP server Reza has not approved; the studio's render machines are headless boxes, not a desktop). Do not install Voicebox, do not register its MCP server, until Reza explicitly asks for it.
- Useful even without Voicebox: its manifest shape — record for every VO file: `skill`, `mode`, `text`, `profile`/`voice`, `engine`, `language`, `format`, `created_at`, plus measured duration and wpm. Copy this manifest habit into Kokoro runs.

### 3. Human voiceover (THIRD — needs Reza's decision)

- A human narrator (Reza himself, or a hired voice actor) is the quality ceiling Kokoro is measured against, not a fallback to assume. Hiring, recording, and payment all need Reza's explicit approval first — never contact a voice actor or spend anything on his behalf.
- If Reza records himself: record in a quiet room, phone mic at ~15 cm, one scene per take, clap once at the start of each take for sync. Deliver WAV 48 kHz mono. The studio then runs the same QC + loudness chain as TTS audio.

## Audio-first timing (Remotion contract)

- **Order of work: VO first, video follows the VO — never the reverse.** (From `remotion-video-production` §5.)
- Measure every VO file with `getAudioDurationInSeconds` (`@remotion/media-utils`) or mediabunny `computeDuration()`; write the duration to the video manifest JSON. Then:
  ```
  durationInFrames = ceil((voSeconds + 0.5) * fps)
  ```
  The +0.5 s buffer is breathing room at the end of each scene, not dead air mid-sentence.
- **Word timings for captions:** run faster-whisper locally on the finished VO (same box that rendered the VO) to get word-level timestamps, save as `public/captions.json`, and drive `@remotion/captions` (`createTikTokStyleCaptions`, one page per word). Do not hand-type timings, do not guess them from wpm. If faster-whisper is not installed, install it on the box alongside Kokoro (free, local) — record the install in the production notes.
- **Mix levels:** VO is the lead. Music 0.2 under VO, 0.34 after VO ends. Ambience 0.5–0.7. SFX 0.25–0.6, only in VO gaps except deliberate hits. Final master **−14 LUFS** (ffmpeg `loudnorm` at the end; long-form target −14, 30 s Shorts −16 per the stick-figure grammar).
- **Ducking:** BGM ducks 0.16 → 0.06 while VO is speaking. Never let music fight the narrator.
- **Chunking:** one WAV per scene, named `vo_s01_hook.wav`, `vo_s02_family.wav`, etc. Never one giant file for a 10-minute video — a bad take in scene 6 must not force a re-render of scenes 1–5.

## VO direction per scene — video #1 (from the approved script)

| Scene | Time | Words | Direction note |
|---|---|---|---|
| 1 Hook | 0:00–0:30 | ~70 | Slow, grave. "In 2008…" lands like a headline. Pause after "Houses." |
| 2 Family | 0:30–2:00 | ~150 | Warm, everyday. "$200,000" spoken as "two hundred thousand dollars". |
| 3 Banks change rules | 2:00–3:30 | ~130 | Slightly faster, incredulous on "even people with no job". Bakery line is dry, not funny. |
| 4 Rotten fruit box | 3:30–5:00 | ~130 | The core metaphor — slow down. "Premium fruit" with a beat of irony, then flat. |
| 5 AAA stamp | 5:00–6:30 | ~130 | "The same rating as the United States government." — flat, let the fact do the work. |
| 6 Bubble pops | 6:30–8:00 | ~150 | Cold. "Ten million families" — slow, one beat per word. |
| 7 Bailout | 8:00–9:30 | ~130 | The most important sentence ("the people who caused the crisis got rescued…") — slowest in the video. `[beat]` after "$2,100 per person". |
| 8 Lessons + outro | 9:30–10:30 | ~130 | Lighter, forward-looking. Energy rises slightly on the subscribe line, then settles. |

## QC checklist (listen-through before ANY render)

1. Full listen-through of every scene WAV, start to finish, with the script in front of you. Tick each sentence as heard.
2. Mispronunciation watchlist: "2008" (twenty-oh-eight, not two-zero-zero-eight), "mortgage" (MOR-gij), "CDO" (spell letters), "MBS" (spell letters), "bailout" (one word), "trillion" vs "billion" (never swapped), "foreclosure".
3. No clipped starts/ends — 0.15 s of silence before the first word and after the last word of each scene file.
4. No pops at chunk joins: crossfade 10 ms where two Kokoro segments join; listen to every join.
5. Measured wpm per scene recorded in the manifest; any scene outside 120–150 wpm gets re-generated or re-paced, not hand-stretched.
6. Loudness: every scene file normalised before the mix; final master verified at −14 LUFS with `ffmpeg volumedetect`/`loudnorm` stats in the QC log.
7. Word timings exist (`captions.json`) and the first caption word lands within 2–3 frames of the first spoken word.
8. **Viewer test:** play the 20 s preview with VO. Would a random scroller keep watching? If the voice is the reason they'd leave, the voice is wrong — say so plainly and re-test another voice before rendering further.

## NOT available — hard table

| Option | Status | Why / what unblocks it |
|---|---|---|
| ElevenLabs TTS (official skill, MIT, 482 stars; models `eleven_v4`, `eleven_flash_v2_5`, `eleven_multilingual_v2`; 90+ languages; request stitching via `previous_text`/`next_text`) | **PARKED — do not use** | Sign-up failed 6 Dec 2026. Patterns adopted only: model/quality-vs-latency table, voice-settings shape (stability/similarity_boost), text normalisation rules, request stitching for long audio, character-usage tracking via `x-character-count`. Needs Reza's explicit resume + a working account + API key. |
| OpenAI TTS (official skill, repo 29.3k stars; `gpt-4o-mini-tts-2025-12-15`, voices `cedar` default / `marin` brighter; bundled CLI `scripts/text_to_speech.py`; ≤4096 chars/request; 50 req/min cap) | **NOT available — paid API** | Needs `OPENAI_API_KEY` + billing. Patterns adopted only: instruction-augmentation template (affect → tone → pacing → emotion → pronunciation/pauses → emphasis), single-vs-batch decision tree, temp/output conventions (`tmp/speech/`, `output/speech/`). Needs Reza's approval + key. |
| ChatCut voice (Apache-2.0; providers doubao / elevenlabs / fish-audio; `submit_voice`, `manage_voice`, `pull_asset`, `submit_sound`) | **NOT available** | Needs a ChatCut account + credits + provider access. Patterns adopted only: provider-per-voice catalog (`manage_voice` as single entry), fix-spoken-mistakes workflow (re-generate one line, don't re-record the scene), narration-to-timeline sync discipline. Voice cloning in it needs Reza approval + the speaker's consent — never clone a real person's voice without both. |
| Google / Azure TTS | **NOT available — paid** | Same rule as OpenAI: Reza approval + key/billing first. |
| Voice cloning (any provider, any voice) | **NOT available without Reza approval + consent** | Cloning a real person's voice needs that person's explicit consent and Reza's explicit approval. Kokoro cannot clone; that is a feature, not a gap, for this channel. |

## Sources (studied as text only, 8 Dec 2026)

- first-fluke/oh-my-agent, `oma-voice` (MIT, repo ~1.3K stars) — local Voicebox/MCP pattern, manifest shape.
- elevenlabs/skills, `text-to-speech` (MIT, 482 stars, pin 1d08a4a) — model table, voice settings, stitching, normalisation. PARKED for this studio.
- openai/skills, `speech` (repo 29.3k stars; licence not stated on the listing) — `gpt-4o-mini-tts`, `cedar`/`marin`, CLI pattern, instruction augmentation. Paid, not available.
- ChatCut-Inc/agent-plugin, `voice` (Apache-2.0, 874 lines codex / 269 lines antigravity) — provider catalog, fix-mistakes workflow, video sync. Needs account + credits.
- hexgrad Kokoro-82M (Apache 2.0) — primary local engine. `pip install "kokoro>=0.9.4" soundfile` + `espeak-ng`; `KPipeline(lang_code='a')`; voices `af_heart` (A), `af_bella` (A-), `af_nicole`, `am_adam`, `am_michael`.
- Studio rules it plugs into: `remotion-video-production` §5 (audio-first timing, −14 LUFS), `remotion-shorts` (Shorts VO formula), `generate_podcast` / `spoken-audio` (existing Muse TTS for chat voice notes — NOT for channel VO; channel VO is Kokoro/human only, so the channel voice stays consistent and owned).
