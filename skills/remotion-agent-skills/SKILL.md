# Remotion Agent Skills Companion

## What this skill adds

- Use this skill for the parts of the official Remotion agent skills that the studio skills do not cover yet.
- Use `remotion-video-production` for scaffolding, the deterministic contract, compositions, audio-first timing, TikTok-style captions, transitions, effects, 3D scenes, render flags, and QC.
- Use `remotion-distributed-render` for box lifecycle, frame splitting across machines, credit accounting, and the `ws` security fix.
- Use `cinematic-3d-camera` for camera work and `professional-lighting-materials` for lighting and grading.
- Treat everything below as adapted from the official Remotion agent skills for version 4.0.548, read as text only and not live-tested on the studio machines. Verified against upstream 4.0.549 on 8 Dec 2026 (report: `~/workspace/muse-produktif/studi-remotion-official-skills-2026-12-08.md`) — no material changes found in interactivity/elements/maps/captions/render/docs/upgrade/license; new findings (photo grading, Track timelines, per-source captions) went into `remotion-video-production` instead.
- Skip the upstream SaaS guidance here, since Lambda, Vercel, and Cloudflare rendering are paid or hosted and the studio renders locally or on its own boxes.

## Make markup editable in Studio

- Structure markup around what the user should select, move, trim, or style in Studio, and keep a part programmatic only when it comes from external data or is computed per frame.
- Tell the user when a part stays programmatic, since text you write yourself is not external data.
- Wrap editable text and graphics in `Interactive` components from `remotion`, and give each one a hardcoded descriptive name.
- Keep layout-only containers and decorative internals as plain HTML, since an interactive component already provides controls for its own root.
- Write fixed copy directly inside the interactive element instead of extracting it into a constant, and use a prop or variable only when the text is dynamic or reused.
- Keep every style inline as a plain object on the element, and never spread a constant, refer to a constant, or compute values outside the style prop.
- Write animations as inline `interpolate` calls on the property that changes, with hardcoded output ranges, easing, and extrapolation.
- Limit `interpolate` input ranges to `frame`, `fps`, `durationInFrames`, `width`, and `height`, with only simple arithmetic on those names.
- Use `scale`, `translate`, and `rotate` CSS properties instead of the `transform` property, since only the separate properties stay editable in Studio.
- Make a custom component interactive with `Interactive.create`, pass a schema that describes its editable props, and give every schema field a default and a description.
- Skip schema fields for `style.translate`, `style.scale`, `style.rotate`, `style.transformOrigin`, and `style.opacity`, since `Interactive.create` adds them automatically.
- Spread the built-in schema fragments for per-instance controls, such as `Interactive.textSchema` for typography, `Interactive.backgroundSchema` for fill, and `Interactive.borderRadiusSchema` for corners.
- Keep the composition `id`, dimensions, `fps`, `durationInFrames`, and `defaultProps` inline on the `Composition` element, and use `calculateMetadata` only for values that truly change per render.
- Use `Interactive.Path` inside `Interactive.Svg` for editable SVG paths, and call `interpolatePaths` from `@remotion/paths` inline in the `d` prop for morphing paths.
- Keep effect arrays and their parameters inline too, so their shape and keyframes stay editable.
- Use a connected composition when a scene or reusable group needs its own timeline, and validate it in both its standalone view and the full parent timeline.

## Install ready-made Elements

- Install an Element library first with `npx remotion elements add-library` plus the library URL, so Studio lists it under Browse Elements.
- Fetch the current library list from the Remotion elements libraries page, and find an Element page URL from a library Markdown index, usually at `llms.txt` or by appending `.md` to a page.
- Dry run first with `npx remotion elements use` plus the Element page URL, the composition id, and `--dry-run`, and fix every error it reports before installing.
- Install with the same command and `--yes` instead of `--dry-run`, which copies the Element source into the project, saves assets to `public`, and inserts the Element at frame 0.
- Add `--overwrite` only when the user agrees, since the command fails when the `.element.tsx` file already exists with different contents.
- Install Elements only from page URLs the user gave or libraries the user trusts, because the Element source code runs in the project.
- Adapt text, colors, and props after install, adjust the wrapping `Sequence` for timing and placement, then check the Element in Studio.

## Animate maps

- Choose exactly one technique per shot from the five upstream options, which are a static plate, MapLibre, Mapbox, MapTiler, and Cesium.
- Prefer the static plate when the map only gives location context, since it is the smallest, fastest, and most deterministic technique.
- Export the static map image at the final aspect ratio and at least the final pixel size, store it in `public`, render it with `CanvasImage` and `staticFile`, then add fixed labels and markers as ordinary Remotion elements.
- Prefer MapLibre when the route must animate and no budget exists for a key, since it needs no API key.
- Treat Mapbox, MapTiler, and Cesium as keyed routes, since Mapbox needs an access token, MapTiler needs a key, and Cesium flyovers need MapTiler and Google 3D Tiles keys, so ask the user before creating any account or spending anything.
- Use Turf for great-circle routes, distances, route slicing, and positions along a route, and never hand-roll that math.
- Build routes as GeoJSON sources with map layers for lines, markers, and labels, and avoid DOM marker elements unless the user asks for HTML markers.
- Keep coordinates in longitude latitude order in MapLibre, Turf, and GeoJSON.
- Disable non-deterministic map behavior with `interactive` set to false and `fadeDuration` set to 0, and drive every animation from `useCurrentFrame`.
- Gate map loading with `delayRender` and `continueRender`, apply the frame 0 camera with `jumpTo`, and wait for `idle` before continuing.
- Set `preserveDrawingBuffer` to true for WebGL map renders.
- Keep the live camera static by default, and move it per frame only after a short MP4 render shows no shimmer.
- Keep required provider attribution visible, and record the source and effective date of custom or disputed geography.
- Check rendered pixels at every required aspect ratio, not only Studio playback.
- Self-host the MapLibre worker script and the style JSON and tiles before rendering, since the upstream example fetches the worker from a CDN and the style from a demo server, and a network fetch during render breaks the studio deterministic contract.
- Test the GL flag on the render box first, since upstream renders maps with `--gl=angle` while the studio verified flags are swiftshader on the VM and swangle on SimularBox.

## Handle captions beyond the TikTok pattern

- Keep every caption in the `Caption` JSON shape with `text`, `startMs`, `endMs`, `timestampMs`, and `confidence`.
- Import an existing `.srt` file with `parseSrt` from `@remotion/captions`, fetch the file from `public` through `staticFile`, and gate the load with `delayRender`.
- Display captions with the Basic Captions Element, install it with `npx remotion elements use` plus the Basic Captions page URL, then move the inserted component into the `Sequence` of its clip and replace the sample captions.
- Build one component per captioned source with `Interactive.create` and an absolute-fill layout, so cuts, trims, speed changes, and repeats all share one caption source.
- Keep caption timestamps relative to the start of the source file, and never add composition offsets or flatten several transcripts into composition-wide timestamps.
- Keep the leading space in each word text, since captions are whitespace sensitive.
- Skip `@remotion/whisper-webgpu` on the studio machines, since it needs a compatible GPU and the VM and both boxes render without one, and keep the local whisper.cpp route from `remotion-video-production`.

## Use the render extras

- Pass input props inline as JSON or as a path to a JSON file with `--props`, since Remotion shallow-merges them over the composition `defaultProps`.
- List composition ids with `npx remotion compositions` before rendering, and always pass the composition id, since a missing id opens an interactive picker or fails in a non-interactive terminal.
- Pass `--license-key` only when a key exists, and pass `free-license` when the project qualifies for the free license.
- Add `--is-production=false` to test renders so Remotion does not bill them.
- Render several frames as images in one call with `render --frames` and `--image-format=png`, and list the output folder instead of guessing filenames, since Remotion pads frame numbers with zeros to the width of the highest rendered frame.
- Add an overlay at a cut point with `TransitionSeries.Overlay`, which renders an effect such as a light leak on top of the cut without shortening the timeline, unlike a transition.
- Separate overlays and transitions with a scene, and use `clockWipe` or a directed `slide` when the cut needs a stronger shape than a fade.
- Compute the total duration as the sum of the sequence durations minus each transition duration, and read each timing duration with `getDurationInFrames` when the timing is spring based.

## Look up docs, handle licenses, and upgrade

- Search current Remotion docs through the Algolia search API before implementing an API you have not used, and implement from the returned docs rather than from memory.
- Fetch any docs page as Markdown by appending `.md` to its URL, which saves tokens over the HTML page.
- Treat the studio as unlicensed and zero budget, so never buy a license, never pass a license key, and never render on Lambda.
- Point license questions at the Remotion license docs, FAQ, terms, and pricing pages, and let the user decide if a license ever becomes relevant.
- Ask the user before upgrading, since an upgrade changes installed versions and the lockfile.
- Run `npx remotion upgrade` when `@remotion/cli` is available locally, which also updates project-local Remotion skills.
- Upgrade manually when the CLI is unavailable by reading the latest stable version with `npm view remotion version`, moving every `remotion` and `@remotion` package to that exact version, aligning `zod`, `mediabunny`, and `@huggingface/transformers` with the versions listed in `@remotion/studio` dependencies, and then updating the lockfile.
- Update installed Remotion skills with `npx skills update` plus the skill names and `--yes`.
- Review the manifest and lockfile diff after upgrading, confirm all Remotion packages share one version, and run `npx remotion versions` as a final check.
- Re-apply the `ws` override after upgrading, since the studio pins `ws` to 8.23.1 against the memory exhaustion advisory, and never run `npm audit fix --force`, since it downgrades Remotion to 3.0.23.

## Available connectors

- [SimularBox](~/workspace/custom-connectors/custom.simularbox/CONNECTOR.md) for running heavy map and caption renders on the `main` box instead of the VM.
- [InstaBox](~/workspace/custom-connectors/custom.instabox/CONNECTOR.md) for running heavy renders on the `openclaw-hq` machine instead of the VM.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Remotion docs](https://www.remotion.dev/docs/) for current API references, component props, and package guides, fetched as Markdown by appending `.md` to any docs URL.
- [Remotion Elements](https://www.remotion.dev/elements/) for ready-made video components and the current list of Element libraries.
- [Remotion license and pricing](https://www.remotion.dev/docs/license/pricing) for license questions and where to buy a license.
- [Mediabunny llms.txt](https://mediabunny.dev/llms.txt) for a compact overview of Mediabunny audio and video capabilities in the browser.

## Alternatives for better results

- Use a static map plate instead of a live map whenever the camera and the geography stay still, since it renders faster, needs no key, and stays fully deterministic.
- Build a caption component by hand with `@remotion/captions` instead of installing the Basic Captions Element when the studio already owns a caption style.
- Hand-roll a small overlay with `@remotion/effects` instead of installing a whole Element when only a light leak or vignette is needed.
- Transcribe with the local whisper.cpp route from `remotion-video-production` instead of the GPU based Whisper route, since the studio machines have no GPU.
- Ask the user for a map key decision before starting a Mapbox, MapTiler, or Cesium shot, since the key choice decides the whole technique and any cost.
