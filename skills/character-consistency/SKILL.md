---
name: character-consistency
description: 人物一致性/锁人术 — Keep the same person recognizable across AI-generated images when changing outfit, pose, background, or scene. Use when the user generates AI portraits/写真， outfit changes （换装）, pose changes, background swaps, ID photos （证件照）, or photo restoration and complains the face drifted / 不像了 / 换了个人. Works with web image tools (Gemini/Nano Banana, ChatGPT, 即梦， 可灵， Midjourney) via reference images and prompt discipline; no local Stable Diffusion required. The agent picks references, writes prompts, and checks every result against the anchor.
---

# 人物一致性（锁人术）Character Consistency

Changing the pose changes the face. Changing the outfit changes the person.
This is the single most common failure in AI portrait generation, and it is
not fixed by longer prompts, fixed seeds, or uploading more photos. It is
fixed by operating discipline: an anchor, a character card, role-separated
references, one variable at a time, and a hard self-check after every shot.

Your job as the agent: run that discipline for the user. Pick the references,
write the prompt, inspect the result against the anchor, and call drift
before the user has to.

## Core principle

**Identity lives in the anchor, not in the prompt.** Words describe a type
of person; only a reference image describes *this* person. Every generation
in a series derives from the same anchor set — never from the previous
output. Chaining output → output compounds drift until the person is gone.

## Step 1 — Build the anchor set （定版图）

Before any creative shot, establish 2–4 anchor images of the character:

1. **Front full-body, neutral pose, plain background** — locks body
   proportions, height impression, build.
2. **Face close-up, front, neutral expression, even light** — locks face
   shape, eye spacing, jawline, hairstyle.
3. Optional: **three-quarter view** and **side profile** (turnaround) if the
   series needs turned heads or profile shots.

Rules for anchors:

- Plain background (white wall / studio), no props, no dramatic lighting,
  no heavy filter or beauty smoothing. Anchors are measuring instruments,
  not artwork.
- If starting from real photos, pick the clearest front-facing shots; blurry
  or heavily filtered sources poison everything downstream.
- If starting from a generated character, generate candidates first, let the
  user pick ONE, then freeze that as the anchor. Do not keep "improving"
  the anchor mid-series — a moving anchor is no anchor.
- Face must be large enough in frame. If the face is a small patch of
  pixels, no tool can lock it: get or make a closer source first
  (stop-loss rule, see below).

## Step 2 — Write the character card （人物卡）

One short document the agent re-reads before every shot. Two columns:

**Must not change （锁死项）**
- Face: shape （鹅蛋脸/方脸…), eye shape and spacing, brow shape, nose,
  lips, jawline, skin tone, distinguishing marks (mole, scar — position!)
- Hair: color, length anchor (e.g. "to collarbone, never to waist"),
  parting, signature styling (e.g. side-swept fringe)
- Body: height impression, build, waist/leg proportions, signature traits
- Overall read: age impression, temperament (cold / gentle / sharp…)

**May change （可变项）**
- Outfit, pose, background, lighting, expression (within a stated range),
  camera distance, props

Template: `templates/character-card.md` in this repo. Fill it once, reuse
forever. When a generation drifts, the card tells you exactly which locked
item broke.

## Step 3 — Separate reference roles （参考图分工）

The counter-intuitive finding from practice: **fewer, role-separated
references beat many mixed ones.** Uploading ten photos "so it knows her"
gives the model ten slightly different people to average.

Per shot, upload only what that shot uses, each with one job:

| Reference | Job | When |
|---|---|---|
| Face anchor (close-up) | Identity | Almost always |
| Full-body anchor | Proportions | Full-body / outfit shots |
| Outfit reference | The clothes | Only when copying a specific outfit |
| Scene/pose reference | Composition | Only when copying a pose or scene |

- State each reference's job in the prompt: "Image 1 is the person — keep
  her face and body exactly. Image 2 is only the outfit. Image 3 is only
  the background."
- Do not upload an outfit reference for a shot that doesn't wear it; the
  model will borrow from it anyway.
- Keep the reference set identical across a series unless the shot's needs
  change. Consistency of inputs is half of consistency of outputs.

## Step 4 — Prompt discipline

- **Name what stays, then what changes.** Structure: identity lock first
  ("same person as image 1, same face, same hairstyle, same body
  proportions"), then the single change ("only change the outfit to…"),
  then scene/light.
- **One variable at a time.** New outfit OR new pose OR new background per
  generation. Changing three things at once triples drift and makes the
  failure impossible to attribute. Once each variable is proven separately,
  combine.
- Describe the character from the card, briefly, every time — do not assume
  the tool remembers. Web tools have no memory across sessions; the card is
  the memory.
- Avoid words that fight the anchor: superlatives ("stunning model face"),
  ethnicity/age descriptors that differ from the card, heavy makeup terms
  when the anchor is bare-faced. The prompt must agree with the anchor, or
  the model splits the difference.
- Expression range: state it ("neutral to faint smile"). Unstated, models
  default to a wide grin that reshapes the whole face.

## Step 5 — Self-check every result （对照自查）

Never present a result unchecked. Compare side by side with the anchor:

- [ ] Eye spacing and eye shape
- [ ] Jawline and face width (smiling must not widen the face)
- [ ] Hairstyle: parting, length, fringe position
- [ ] Skin tone and age impression
- [ ] Body proportions: waist, leg length, shoulder width
- [ ] Signature marks present, in the right place
- [ ] Hands natural (extra/fused fingers = redo or local fix)

**Any locked item differs = it is wrong.** Not "close enough". Regenerate
or fix; do not ask the user "does this look right?" — checking is your job,
the user judges the final effect.

## Step 6 — Drift rescue （漂移急救）

In order of preference:

1. **Local fix first.** Small drift (hairstyle length, one hand, background
   artifact) → inpaint/edit that region only, keeping the rest untouched.
2. **Regenerate from the anchor** with the failed variable simplified
   (plainer pose, closer crop, fewer scene elements). Never regenerate
   from the drifted output — that bakes the drift in as the new identity.
3. **Shrink the change.** If outfit+pose together keep breaking the face,
   do outfit on a proven pose first, then pose in a proven outfit.
4. **Stop-loss.** If the face is too small in the source or output frame,
   stop and get a closer source. If three attempts drift the same way, the
   reference set or card is wrong — fix the inputs, don't roll the dice a
   fourth time.

## Scenario recipe cards

**换装 (outfit change)** — Face anchor + full-body anchor + outfit reference.
Prompt: identity lock, "only change the clothes to image 3". Keep pose and
background from the anchor for the first attempt; vary them after the
outfit is proven. Watch: body proportions silently changing to fit the
outfit reference's model.

**换姿势 (pose change)** — Face anchor + pose reference (or precise pose
description). Start from a proven outfit. Turned/profile poses drift most;
use the three-quarter anchor if you have one. Watch: hairstyle length and
jawline.

**换背景 (background swap)** — Easiest variable; still one at a time.
Identity lock + "keep the person pixel-identical, replace only the
background". Watch: lighting mismatch making the face look like a different
person; ask for matched light direction.

**证件照 (ID photo)** — Face anchor only, front, neutral expression, plain
background color stated exactly, shoulders-up crop. No smile beyond faint,
no beauty filter, hair not covering ears/forehead if the use case requires.
Check the issuing authority's size/background rules before generating;
this skill does not know your local spec.

**老照片修复 (photo restoration)** — The source photo IS the anchor; the
job is repair, not reinterpretation. Prompt: "restore damage, keep the
same person, same face, same expression; do not beautify, do not
modernize." Watch: models "improving" faces into strangers. Compare
feature by feature; any identity change = redo with stronger lock wording.

**系列写真 (series/lookbook)** — Freeze anchor + card + reference set for
the whole series. Shoot list first, generate in batches, self-check each,
keep a log of which prompt produced each accepted shot so the recipe is
reproducible.

## Per-tool notes

All major web tools now accept reference images; the discipline above is
tool-agnostic. Tool-specific handles (verify current limits in each tool's
own docs — caps change often and are not stated precisely here):

| Tool | Reference mechanism | Notes |
|---|---|---|
| Gemini / Nano Banana | Upload reference images in chat | Strong at outfit/scene edits from references; state each image's role explicitly |
| ChatGPT (image) | Upload reference images | Good instruction following; tends to beautify — add "do not beautify, keep natural skin texture" |
| 即梦 (Jimeng) | 参考图 / 角色一致性 features | Chinese prompts fine; use its character/reference modes when available |
| 可灵 (Kling) | 参考图 / 主体库 | Subject library helps for repeated characters, esp. video |
| Midjourney | `--cref` (character ref), `--oref` (omni ref), `--cw` weight | `--cw` high = face+hair+clothes locked; lower it when outfit must change |

Seed/parameter locking alone does not hold identity across pose and outfit
changes in any of these; references + discipline do.

## Anti-patterns

- Uploading a pile of mixed photos hoping quantity = consistency.
- Chaining generations (output of shot N as reference for shot N+1).
- Changing outfit, pose, and background in one leap, then debugging blind.
- Prompting a different person than the anchor ("European features" over an
  East Asian anchor) and blaming the tool.
- Accepting "close enough" drift early in a series — it compounds.
- Asking the user to verify identity. Check against the anchor yourself.
