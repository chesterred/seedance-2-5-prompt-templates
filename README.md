# Seedance 2.5 Prompt Templates, 30s Timeline Formulas & API JSON Guide (2026)

A practical reference sheet for structuring **Seedance 2.5** prompts (30-second single-pass generation, native 4K output, up to 50 multimodal reference files, and synchronized native audio).

- **Interactive Prompt Builder & Cost Calculator (Free, no login):** https://seeddance2.app/seedance-2-5-prompt-generator
- **Seedance 2.5 Live Web Generator:** https://seeddance2.app/seedance-2-5
- **Seedance 2.5 Pricing & API Breakdown (2026):** https://seeddance2.app/blog/seedance-2-5-pricing-api-guide

---

## 1. The 5-Layer Seedance 2.5 Prompt Structure

For 15s–30s continuous takes, flat single-sentence prompts drift mid-clip. Use a structured 5-layer format:

```text
[Scene & Subject] Who/what is on screen and their primary action.
[Camera & Motion] Lens, framing, and exact camera path.
[Lighting & Atmosphere] Key light, rim light, reflections, weather.
[Timeline Beats (30s)]
  0s-10s: Opening establishing beat
  10s-20s: Mid-clip transition or camera arc
  20s-30s: Climax / hero closing beat
[Multimodal References] Lock identity using @img1, @img2 (character sheets), @vid1 (motion), @aud1 (BGM).
[Native Audio] Dialogue (lip-synced) + ambient SFX cues.
```

---

## 2. Ready-to-Use Prompt Templates

### Template A: Cinematic 20s Neo-Noir Tracking Shot (4K, 2.39:1)

```text
[Scene & Subject] A detective in a weathered trench coat walks across a rain-slicked neon intersection in Neo-Tokyo, glancing up at towering holographic billboards.
[Camera & Motion] Slow tracking dolly-in with subtle 35mm handheld breathing.
[Lighting & Atmosphere] Cyberpunk neon rim lighting with wet asphalt specular reflections.
[Visual Style] 35mm anamorphic cinema film, shallow depth of field, natural film grain.
[Timeline Beats (20s single-pass)]
  0s-7s: Wide establishing shot from behind as he steps off the curb through mist.
  7s-14s: Camera arcs smoothly to a medium side profile as a passing cab splashes water.
  14s-20s: Tight close-up on his face illuminated by cyan hologram light as he spots a clue.
[Native Audio] Dialogue: "He was supposed to meet me before the midnight train." | Ambience: Steady rainfall on pavement, distant siren hum, muffled neon buzz.
```

### Template B: High-Budget Anime Action Clash (15s, 1080p, 16:9)

```text
[Scene & Subject] Two rival cyber-samurai clash atop a speeding maglev train under a stormy crimson sky, sparks erupting from every katana strike.
[Camera & Motion] Dynamic FPV whip-pan orbit with high-speed impact push-ins.
[Lighting & Atmosphere] Dramatic lightning flashes and glowing blade trails against dark clouds.
[Visual Style] High-budget Japanese theatrical anime, sakuga fluidity, crisp cel shading.
[Timeline Beats (15s single-pass)]
  0s-5s: Both fighters lock eyes across the train roof as wind whips their cloaks.
  5s-10s: Explosive mid-air clash with rapid camera orbit and glowing shockwave sparks.
  10s-15s: Slow-motion parry landing on the front car as lightning illuminates the skyline.
[Native Audio] SFX: Metallic blade clangs, rushing wind roar, crackling electric arcs, taiko percussion.
```

---

## 3. Standard Seedance 2.5 API JSON Payload

```json
{
  "model": "bytedance/seedance-2.5",
  "prompt": "[Scene & Subject] Rain-lit Tokyo alley at dusk... [Camera & Motion] Slow tracking dolly-in...",
  "duration_seconds": 15,
  "resolution": "1080p",
  "aspect_ratio": "16:9",
  "generate_audio": true,
  "references": {
    "images": 3,
    "videos": 1,
    "audio": 1
  }
}
```

---

## 4. Draft-First Cost Optimization Workflow

Rendering straight at 4K 30s wastes credits on camera-blocking mistakes:

1. **Block at 480p on Seedance 2.0 Fast** (~$0.05/sec) to verify framing and pacing.
2. **Attach character & motion references** (`@img1`, `@vid1`) to lock consistency.
3. **Render the final master on Seedance 2.5** at 1080p or native 4K.

Build prompts and calculate exact credit/API costs interactively at: https://seeddance2.app/seedance-2-5-prompt-generator
