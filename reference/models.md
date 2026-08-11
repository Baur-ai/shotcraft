# ShotCraft Model Formats

How to compose the final prompt per model family. Capabilities move fast —
when unsure of a limit, say so instead of guessing. Formats below are shapes,
not incantations: the Shot Spec content is what matters.

## Universal cinematic paragraph (default, works everywhere)

One dense paragraph, camera-first, present tense:

```
Medium close-up, slow dolly-in, 50mm at f/1.8. A woman in her late 20s in a
soaked trench coat walks toward camera through night rain, weary defiance on
her face. Sodium streetlights and neon spill from wet asphalt behind her,
heavy rim light separating her from the dark street. Teal-and-orange grade,
CineStill 800T texture with red halation on the lights, fine grain.
Neo-noir mood. Rain on metal awnings, distant traffic, a low synth drone.
8 seconds, 24fps, 2.39:1.
```

Order: camera → subject → action → setting → light → color/texture → mood →
sound → format. No keyword lists, no "masterpiece" fillers.

## Veo (Google) — audio-native, follows structure well

- Rich paragraph as above, PLUS explicit audio direction — Veo generates
  sound and dialogue.
- Dialogue: write the line in quotes: `The guard mutters: "Not again."`
  Mark `(no subtitles)` — Veo tends to burn captions otherwise.
- Veo respects negative phrasing at the end: `No text overlays, no captions,
  no watermark.`
- Supports JSON-style structured prompts; use them when the user iterates on
  single fields: keys `shot`, `subject`, `action`, `scene`, `lighting`,
  `style`, `audio`, `negative`.

## Sora (OpenAI) — world-simulation bias

- Loves physical causality: describe how things interact ("rain beads on the
  wax jacket and slides off"), it rewards material detail.
- Keep ONE continuous camera instruction; Sora resists mid-shot cut syntax in
  a single generation. Sequences = separate generations with verbatim
  continuity blocks.
- Understated style words work better than genre jargon: "shot on 35mm film,
  shallow focus" beats "cinematic masterpiece hyper-detailed".

## Kling (Kuaishou) — motion strength, image-to-video champion

- Shorter prompts than Veo/Sora: 1–3 tight sentences. Camera + subject +
  action + style.
- Excels at image-to-video: when the user has a reference frame, spec the
  MOTION only ("camera slowly orbits 90° left, her hair moves in the wind,
  embers rise") — do not re-describe what the image already shows.
- State motion intensity explicitly: subtle / moderate / strong. Default
  drifts toward over-animation.

## Runway (Gen-4 family) — director's shorthand

- Concise, comma-separated direction reads best: `slow dolly-in, medium
  close-up, woman in soaked trench coat walking toward camera, night rain,
  neon reflections, neo-noir, film grain`.
- Camera control belongs at the START of the prompt.
- For image-to-video, same rule as Kling: prompt the change, not the frame.

## Seedance (ByteDance) — structured ACT format

- Use the ACT block structure (LOCATION / REFERENCE ASSIGNMENT / camera /
  action / style). If the local skill `seedance-prompt-engineer` is installed,
  defer to it — it carries the full Seedance ruleset including reference-image
  identity preservation (`@Image1`, strict no-morphing).
- English only. Anti-slop tokens matter here: physical fabric/light detail
  instead of quality adjectives.

## Hailuo / MiniMax — camera-command syntax

- Supports bracketed camera ops inline: `[Push in]`, `[Pan left]`,
  `[Tracking shot]`. One or two ops max; chain reads as `[Push in, Pan left]`.
- Otherwise: short paragraph, subject-first.

## WAN (Alibaba) — open-weights workhorse

- Handles both paragraph and tag-style prompts; paragraph preferred.
- Weak audio story — treat as mute: skip the sound layer, put mood into light
  and motion instead.

## Luma Dream Machine — smooth motion, loop-friendly

- Conversational paragraph, emphasize motion continuity.
- Native loop support: say "seamless loop" when the user wants one.

## Mute vs audio-capable

Audio-native: Veo, Sora (limited), Kling (2.1+, limited).
Treat as mute unless verified: Runway, WAN, Luma, Hailuo, Seedance lite tiers.
For mute models: never write dialogue lines; convert sound ideas into visible
cues (a phone buzzing on the table, a scream implied by a recoiling crowd).

## Duration honesty

Typical ceilings (verify per release): Veo ~8s · Sora 5–20s · Kling 5–10s ·
Runway 5–10s · Seedance 5–10s · Luma ~5s extendable. A 30-second idea is a
multi-shot sequence — split it, keep continuity blocks verbatim.
