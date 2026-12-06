# Character Consistency （人物一致性 / 锁人术）

**Change the pose, the face changes. Change the outfit, it's a different
person.**

This is the most common failure in AI portrait series: shot one is her,
shot three is her cousin, shot five is a stranger. Longer prompts don't
fix it. Fixed seeds don't fix it. Uploading ten photos makes it worse —
the model averages ten slightly different faces into a new person.

Identity is held by operating discipline, not parameters. This skill turns
that discipline into an agent-executable workflow: anchor images, a
character card, role-separated references, single-variable iteration,
side-by-side self-checks, and drift rescue. Built for web image tools
(Gemini/Nano Banana, ChatGPT, Jimeng, Kling, Midjourney) — no local
Stable Diffusion, no LoRA training required.

## Core principle

**Identity lives in the anchor, not in the prompt.** Words describe a type
of person; only a reference image describes *this* person. Every shot in a
series derives from the same anchor set — never from the previous output.
Chaining output → output compounds drift until the person is gone.

## What goes wrong vs. what works

| Approach | Result |
|---|---|
| Ten mixed photos + "keep consistent" | Face gets averaged; features all shift |
| Outfit + pose + background in one leap | Triple drift, impossible to debug |
| Previous output as next reference | A little drift per shot; stranger by shot five |
| **Anchor + character card + role-separated refs + one variable + self-check** | **New outfit, pose, scene — same person** |

## Quick start

### Option 1: Install the skill (Claude Code / Codex / Cursor)

```bash
git clone https://github.com/zonglinc00-debug/character-consistency.git
cp -r character-consistency/skills/character-consistency ~/.claude/skills/
```

Then ask your agent to change the character's outfit without changing her
face. It picks references, writes the prompt, and checks the result
against the anchor itself — redoing it if anything drifted.

### Option 2: Copy-paste prompt (any AI tool)

Prepare two anchors first: front full-body (plain wall, standing straight)
and a face close-up (front, neutral expression). Then structure every
prompt like this:

```text
Image 1 is the person. Keep her face, hairstyle, and body proportions
exactly the same. Image 2 is only the outfit. Change only the clothes
to image 2's outfit; keep pose and background from image 1.
Expression neutral to a faint smile. No beautification, no age change.
```

Change one variable at a time: prove the outfit swap holds identity
before touching pose, then background.

### Option 3: Fill in a character card

Copy [`templates/character-card.md`](templates/character-card.md) and
write down what must not change (face shape, eye spacing, hair length
anchor, signature marks) vs. what may (outfit, pose, scene). Have the
agent re-read it before every shot; when drift happens, the card shows
exactly which locked item broke.

## Workflow at a glance

1. **Anchor set** — front full-body + face close-up (+ optional
   three-quarter and profile), plain background, neutral, unfiltered.
   Face too small in frame? Get a closer source first (stop-loss).
2. **Character card** — locked vs. changeable, written once, reused.
3. **Role-separated references** — face ref for identity, full-body for
   proportions, outfit ref only for clothes, scene ref only for
   composition. Don't upload what this shot doesn't use. Fewer,
   role-separated references beat many mixed ones.
4. **Single-variable iteration** — outfit OR pose OR background per shot.
5. **Self-check every result** — side by side with the anchor: eye
   spacing, jawline, hairstyle, skin tone, proportions, signature marks.
   Any locked item differs = wrong. Redo, don't settle.
6. **Drift rescue** — local fix first; else regenerate from the anchor
   with the variable simplified. Never continue from a drifted output.

## Scenario recipes

The skill ships recipe cards for outfit change, pose change, background
swap, ID photos, photo restoration, and series/lookbooks — each with
stop-loss rules (face too small → better source first; same drift three
times → fix the inputs, don't roll again).

## Per-tool reference mechanisms

| Tool | Mechanism | Notes |
|---|---|---|
| Gemini / Nano Banana | Reference images in chat | Strong outfit/scene edits; state each image's role |
| ChatGPT (image) | Reference images | Follows instructions well; tends to beautify — say "no beautification, keep natural skin texture" |
| Jimeng （即梦） | Reference / character consistency modes | Chinese prompts fine; prefer its character modes |
| Kling （可灵） | Reference / subject library | Subject library suits recurring characters, esp. video |
| Midjourney | `--cref` / `--oref` / `--cw` | High `--cw` locks face+hair+clothes; lower it to change outfits |

Reference-count caps change often; check each tool's current docs rather
than trusting a number here. Seeds alone don't hold identity across pose
and outfit changes anywhere — references plus discipline do.

## Repo structure

```text
character-consistency/
├── skills/character-consistency/SKILL.md   # the skill
├── templates/character-card.md            # character card template
├── README.md                              # Chinese README
└── README_EN.md                           # this file
```

## License

MIT
