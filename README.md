# visual-dna

Extract a visual identity from screenshots, images, or URLs, turn it into structured Design DNA JSON, then reuse that DNA to generate matching UI.

The skill captures three layers:

| Layer | What it records |
| --- | --- |
| `design_system` | Colour, typography, spacing, layout, shape, elevation, motion, and component rules |
| `design_style` | Mood, composition, visual language, brand voice, and interaction personality |
| `visual_effects` | Canvas, WebGL, particles, shaders, scroll effects, SVG animation, and other rendering details |

Inspired by [zanwei/design-dna](https://github.com/zanwei/design-dna), adapted as an OpenClaw/Codex-friendly skill workflow.

## Install

### OpenClaw / ClawHub

```bash
openclaw skills install visual-dna
```

### Manual

```bash
git clone https://github.com/LeoStehlik/visual-dna.git ~/.openclaw/workspace/skills/visual-dna
```

For Claude Code, Codex, or other agent harnesses, copy this folder into the harness skill directory and load `SKILL.md`.

## Use

```text
Analyse this website and extract its Design DNA: https://example.com
```

```text
I have this Design DNA JSON. Build a dashboard for this content in the same style.
```

```text
Extract the design DNA from this screenshot and generate a matching landing page.
```

## Why It Exists

"Make it look like this" is not a stable spec. Design DNA turns a reference into a reusable, reviewable JSON asset.

Once extracted, the DNA can be:

- committed to version control
- reused across prompts, agents, and projects
- refined as the brand evolves
- paired with [no-slop-ui](https://github.com/LeoStehlik/no-slop-ui) so the generated UI stays faithful without drifting into generic AI defaults

## Repository

```text
visual-dna/
├── SKILL.md
├── references/
│   ├── generation-guide.md
│   └── schema.md
└── README.md
```

## Status

Public skill bundle, published on ClawHub as `visual-dna@0.1.0`.

## License

MIT. See [LICENSE](LICENSE).
