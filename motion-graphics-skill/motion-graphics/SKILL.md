---
name: motion-graphics
description: Make a Remotion motion-graphics video (bar-chart ad, vertical Reels/TikTok ad, animated product ad) from a single sentence. Covers setup, style, YouTube and phone sizes, common fixes, and rendering to MP4.
---

# Motion graphics

Use this when the user asks for an animated ad, chart, or short video. The project is a Remotion 4 app (React + TypeScript).

`src/Root.tsx` registers every composition. Each new video gets its own file and its own `<Composition>` entry; never delete the existing ones. If the project already has finished videos in `src/`, read one first and follow its patterns.

## 1. Setup

Check first, do not assume:

```bash
node --version      # needs ^20.19, ^22.13 or >=24
```

If `package.json` is missing, scaffold the project in an empty folder:

```bash
npx create-video@latest --yes --blank --skills .
```

Then:

1. Run `npm install` if `node_modules` is missing.
2. Start Studio in a terminal tab so the user can watch the preview: `npx remotion studio --no-open`. Open the printed URL, or use the `run_in_terminal` tool with title "Remotion Studio".
3. Typecheck after every change: `npx tsc --noEmit`.
4. Read `.agents/skills/remotion-best-practices/SKILL.md` if you need Remotion API details (the router for all Remotion skills).

**Do not render unless the user explicitly asks for an MP4.** Preview with still frames while building.

## 2. Style

If the user has brand colours or fonts, use those. Otherwise start from one of these two palettes, made for a bakery and coffee brand:

**Bakery (light, warm):** cream `#FBF3E8` background, espresso `#3B2418` text, caramel `#B9642B` and terracotta `#D9893F` accents, wheat `#E9C9A0` gridlines, muted `#8A6A55` labels. Serif headline (Georgia), sans labels (Helvetica Neue / Arial). Soft radial vignette for depth.

**Coffee (dark, energetic):** espresso gradient `#1A0F09` → `#5A3118`, gold `#E8B06A`, caramel `#C8772E`, cream `#FBF3E8`, latte `#D9A56B`. Heavy display type (Arial Black, weight 900) with a soft gold glow. Slowly rotating conic-gradient light rays for energy. Gold pill CTA button.

Rules that apply to both:
- Premium means restraint: one hero element at a time, generous whitespace, no redundant decoration.
- Put nothing decorative that could be read as data (for example, a rule line sitting above a bar reads like part of the chart).
- Use the same ease for everything: a spring for pops and a `Easing.out(Easing.cubic)` interpolation for reveals.
- Headlines: 84 px minimum at 1080 wide. Supporting text: 44 px minimum at 1080 wide.

## 3. Sizes

**YouTube / landscape:** 1920×1080, 30 fps. Keep key text at least 80 px from the sides and 100 px from the top and bottom.

**Reels, TikTok, Shorts (vertical):** 1080×1920, 30 fps. Platform UI covers the top ~250 px and the bottom ~340 px, so keep the brand, headline, price, and CTA between y ≈ 250 and y ≈ 1580. Keep side margins at 80 px.

Duration and frames at 30 fps: 8 s = 240 frames, 15 s = 450 frames. Convert seconds to frames with `Math.round(seconds * fps)`.

## 4. Building a new video from one sentence

Work out these from the sentence, and state any assumption in the final message:

1. **Format:** horizontal (1920×1080) or vertical (1080×1920), and duration.
2. **Hero message and data:** if the user did not give numbers, use plausible placeholder numbers that match the headline, and say they are placeholders. Do not invent a source line.
3. **Timeline:** write the start frame of every beat in a constants block at the top of the file (for example `FIRST_BAR_START`, `PRICE_IN`, `CTA_IN`). Keep every beat inside the duration.
4. **Register it:** create `src/<Name>.tsx` with an exported component and a `<Composition>` in `src/Root.tsx` with a unique `id`, the exact width, height, fps, and `durationInFrames`.

### Motion patterns that worked

- **Pop-in word or badge:** `spring({frame: frame - start, fps, config: {damping: 11, stiffness: 240, mass: 0.7}})`, scale from `0.35` to `1`, opacity clamp `[0,4]` frames.
- **Bar landing with a little bounce:** `spring({frame: frame - start, fps, config: {damping: 15, stiffness: 190, mass: 0.6}, durationInFrames: 30})`. This overshoots by about 5% and settles. Use lower damping (about 9) only if the user wants a bigger bounce; it overshoots about 23%.
- **Clamp displayed values to the target** (`Math.min(landing, 1)`), so an overshoot never shows a number above the target.
- **Counter:** `interpolate(frame, [start, end], [0, target], {clamp, easing: Easing.out(Easing.cubic)})`, then `Math.round`.
- **Staggered bars or items:** `start = FIRST + i * STAGGER`, with a stagger of about 0.9 s for four bars.
- **Rounded bars:** draw a `<path>` with only the top corners rounded. Do not stack a flat rect over a rounded rect, because it leaves a visible seam.
- **Drawing lines:** set `pathLength={1}`, `strokeDasharray={1}`, and animate `strokeDashoffset` from 1 to 0.
- **Persistent text:** once a word or name is on screen, keep it there. Build a name up by popping in each word in its own `<span>` inside a stable block.

### Sound

Generate short effects with ffmpeg, then play them with `<Sequence from={frame}><Audio src={staticFile("sfx/pop.wav")} volume={0.7} /></Sequence>`. A soft pop:

```bash
ffmpeg -y -v error -f lavfi -i "aevalsrc='sin(2*PI*(380*t+260*t*t))*exp(-22*t)*0.6':d=0.28:s=44100" -af "afade=t=in:st=0:d=0.005,lowpass=f=2600" -ac 1 public/sfx/pop.wav
```

Place one `<Sequence>` at the start frame of every word that pops in.

## 5. Common fixes (apply them by default)

These came from real feedback on real videos, so build them in from the start:

- **Text should not vanish:** if a word is important at the end (like the product name), keep it on screen after it pops in. Do not replace it with the next word.
- **All words must show:** check the final frame for every word. A word was lost once because each word replaced the one before.
- **Make charts fill the frame:** chart area roughly 60% of the width and 60% of the height. Do not leave a small chart with empty space.
- **Bounce:** a little overshoot on landing (see the spring above), not a large one.
- **Sound:** if the user wants sound, one pop per word appearance.
- **Layout collisions:** check that no text overlaps the brand line or the steam or other elements. Move blocks until they clear.

## 6. Checking your work

Render still frames at several points and read them:

```bash
npx remotion still src/index.ts <CompositionId> /tmp/<name>-<frame>.png --frame=<frame>
```

Check the start, a mid-animation frame for each beat, and the last frame. Look for clipped text, overlaps, empty space, and anything outside the safe zone. Fix problems and re-check before rendering.

## 7. Rendering to MP4

Only when the user explicitly asks (for example "render it" or "give me the MP4"):

```bash
npx remotion render src/index.ts <CompositionId> out/<name>.mp4
```

Verify the output:

```bash
ffprobe -v error -select_streams v -show_entries stream=width,height,r_frame_rate -of default=nw=1 out/<name>.mp4
ffprobe -v error -show_entries format=duration -of default=nw=1 out/<name>.mp4
```

Expected: the right width and height, `30/1` fps, and the right duration. Tell the user the output path as a markdown link (for example `[out/<name>.mp4](out/<name>.mp4)`).

## 8. Things that went wrong before (avoid repeating them)

- **Overwriting edited files:** Studio and the user can edit `src/` files. Before a bulk rewrite, read the file. If it changed since you last read it, tell the user and do not overwrite it silently.
- **Not checking the final frame:** the mid-animation frames looked right, but the final frame hid a missing word. Always check the last frame.
- **Decorative lines that look like data:** a rule above the top bar looked like part of the chart. Remove it.
- **Wrapping captions:** a caption that wraps to leave one word alone on a line looks unprofessional. Widen its box or shrink the font.
- **Unverified motion:** the stills show each frame, not how it moves. Say so in the final message, and ask the user to watch the video.
- **Placeholder content:** if you invent numbers, prices, or CTA wording, say so explicitly in the final message.

## 9. Finishing

Tell the user, in plain words:
- which composition and file were added or changed
- the output path, as a link
- which numbers, prices, or CTA text are placeholders
- what was checked (stills, file streams) and what was not (watching the motion)
