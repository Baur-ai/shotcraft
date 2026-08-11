# 🎬 ShotCraft — Cinematic Shot Builder for AI Video

**An open Claude skill by [Baurai](https://baurai.com).**

Turn a one-line idea into a production-ready prompt for any AI video model —
Veo, Sora, Kling, Runway, Seedance, Hailuo, WAN, Luma.

ShotCraft thinks like a director of photography: every shot is a stack of
deliberate decisions — subject, camera, optics, light, color, motion, sound.
The skill fills the full **Shot Spec**, shows you the card, and composes the
prompt in the exact shape your target model wants.

```
you:        cyberpunk chase, girl on a motorbike
shotcraft:  SHOT SPEC ─ tracking shot, 35mm, neon-soaked rain,
            CineStill halation, speed ramp… → prompt for Veo / Kling / Sora
```

## Install

```bash
git clone https://github.com/Baur-ai/shotcraft ~/.claude/skills/shotcraft
```

Then in Claude Code: `/shotcraft your idea` — or just describe a shot.

## What's inside

| File | Purpose |
|---|---|
| `SKILL.md` | The workflow: silent pre-production pass → Shot Spec card → per-model prompt → director's tip |
| `reference/taxonomy.md` | The menus: shot sizes, camera moves, lenses, lighting, film stocks, genres, moods, sound layers |
| `reference/models.md` | Prompt shapes per model family, audio capability map, duration honesty table |

## Why a Shot Spec instead of "a good prompt"

- **Editable.** Change one line («make it 85mm at dawn») — the prompt
  recomposes. No re-explaining the whole idea.
- **Portable.** One spec → correctly shaped prompts for every model.
- **Cinematic by construction.** One shot = one idea, one movement, one light
  logic. That's what separates film from prompt roulette.
- **Continuity for sequences.** Character, wardrobe and grade declared once,
  repeated verbatim — because video models have no memory between generations.

---

## 🇷🇺 По-русски

ShotCraft — открытый навык для Claude от [Baurai](https://baurai.com):
превращает идею в один абзац («девушка под дождём, нео-нуар») в готовый
промпт для любой видео-модели.

Навык работает как кинооператор: молча заполняет **карточку кадра** (план,
движение камеры, оптика, свет, плёнка, цвет, звук), показывает её тебе и
собирает промпт под конкретную модель — Veo, Sora, Kling, Runway, Seedance.
Правишь одну строчку в карточке — промпт пересобирается.

Установка: `git clone https://github.com/Baur-ai/shotcraft
~/.claude/skills/shotcraft`, дальше просто опиши кадр в Claude Code.

---

MIT License · Made by [Baurai](https://baurai.com) — AI-integration studio,
Kazakhstan · office@baurai.com
