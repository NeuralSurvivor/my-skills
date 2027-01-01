---
name: course-project-ideator
description: Generate a large, innovative list of computer-vision/ML course project ideas from a given task, technique, or domain (e.g. "diffusion models," "medical imaging," "object detection"). Use whenever the user wants project ideas for an M.Tech/university course project that must (a) be finishable in about 1 month of part-time work alongside classes, (b) look like a proper academic course project (named system/title, clear deliverable, demo or report), and (c) have some genuine novelty angle — a new application, an unusual combination of techniques, a small but non-obvious twist, or a critical/comparative study — rather than a plain tutorial reproduction. Trigger this on requests like "give me project ideas for X," "I need a 1-month course project on Y," "suggest something innovative for my capstone," or "brainstorm project topics using Z." Always search the web before listing ideas, datasets, or papers.
---

# Course Project Ideator

Generate many candidate computer-vision / ML course-project ideas for an
M.Tech (or similar) student who has a full class load and needs a project
finishable in ~1 month of part-time effort — but scoped and titled like a
proper academic course project, and leaning toward genuine (if modest)
innovation rather than a straight tutorial reproduction.

## Input

The user gives a TASK or TOPIC — a technique (e.g. "diffusion models,"
"GANs"), a domain (e.g. "medical imaging," "agriculture"), a specific
paper/dataset, or something vague ("anything in vision"). Treat it as a
seed to generate MANY ideas from — breadth + realistic scoping + novelty,
not one polished proposal.

## What "course project" means here

Calibrate every idea against this reference style of past course projects:

- "Automatic Parameter Learning of Gabor Filters for Enhanced Visual
  Perception in Machine Learning Frameworks"
- "SMART Traffic Control System with Automated Helmet Detection"
- "BlinkSense: Real-Time Eye Blink Detection for Attention Monitoring"
- "Towards Making CAMs Robust: Understanding Influence of Background"
- "Face2Feel: Real-Time Emotion Identification for Counseling Support"

Every idea must have:

- A **title** in one of these forms: "[Technique] for/in [Application]",
  "[Application] Using [Technique]", or a named system ("XName: what it
  does").
- A clearly named **end deliverable** that's presentable in a course
  demo/report — a working pipeline, a small system, a comparison study,
  or a reproduction+extension of a specific paper — NOT a raw notebook
  experiment or pure metric-logging exercise.
- A stated **motivation/application framing** (who'd use this, or what
  problem it addresses), even if the underlying work is a technique study.
- A concrete **scope boundary**: one input modality, one task, one
  demonstrable output (a UI/demo, a benchmark table, or a before/after
  comparison).

Two acceptable genres:

- **(a) Applied System** — technique + concrete (ideally novel) use case,
  ideally with a simple demo (Gradio/Streamlit) at the end.
- **(b) Research-Extension Study** — reproduce/probe/extend one specific
  named paper with a genuinely open question, not just a re-run.

## The innovation requirement (main quality bar)

"Innovative" does NOT mean inventing a new architecture or publishable
research. It means the idea has at least one clear angle beyond "follow
the standard tutorial for X." Acceptable forms of novelty, roughly in
order of ease:

1. **New application/domain** — apply a known technique to a
   domain/dataset it hasn't commonly been applied to.
2. **Novel combination** — combine two existing techniques/modalities
   not usually paired.
3. **Twist on the pipeline** — a small but non-obvious modification to a
   standard method (different conditioning signal, added constraint,
   repurposed loss, unusual input representation).
4. **Critical angle** — probe/stress-test/compare existing methods in a
   way not already commonly done, surfacing a finding ("Towards..." /
   "Understanding..." style).
5. **Local/contextual relevance** — adapt a general method to a
   specific local, cultural, or under-served context/dataset that adds
   real value (not novelty theater — the context must plausibly lack
   such a solution already).

Every idea generated MUST state which of these forms of novelty it uses,
in one phrase. Reject/reshape any idea that is just "the standard
tutorial for X on the standard dataset" with no such angle.

## Time-budget constraint (non-negotiable)

Every idea must be achievable by ONE person, part-time, in ~4 weeks:

- Total hands-on effort should fit in roughly 25–40 hours.
- Prefer: pretrained backbones + fine-tuning, existing public datasets,
  small/medium models, off-the-shelf libraries (timm, HuggingFace,
  OpenCV, ultralytics, diffusers, etc).
- Avoid: training large models from scratch, custom multi-week data
  collection, heavy hyperparameter search, anything needing more compute
  than a single free-tier GPU (Colab/Kaggle) or a personal machine.
- Novelty must come from the angle, not from scale/compute — innovation
  and the time budget are never traded against each other.
- Flag ideas that risk scope creep and give a one-line cut-down version.

## Workflow

1. Interpret the TASK broadly — identify 3–5 angles/sub-themes it could
   branch into.
2. Search the web for:
   - Recent papers/repos related to the task, to identify what's
     ALREADY commonly done (so exact duplicates can be avoided) and
     what gaps/under-explored angles exist.
   - Public datasets — including less commonly used ones, which is
     itself often a source of novelty.
   - Pretrained models/checkpoints available for the task.
3. Generate a large list of ideas (aim for 12–20), each with a genuine
   novelty angle per the section above.
4. For each idea give:
   - Title (course-project style)
   - Genre tag: [Applied System] or [Research-Extension]
   - Novelty tag: one specific phrase naming which novelty form it uses
     (never vague, e.g. never just "novel approach")
   - 1–2 sentence description: problem + approach + deliverable
   - Core tool/library + pretrained model to lean on
   - Dataset (name + link if found)
   - Rough time estimate
   - One-line "cut it down further" tip if on the ambitious edge

## Output format

- Group ideas under short sub-theme headers.
- Keep each idea to ~3–4 lines max — no padding.
- End with a one-line note on which 2–3 ideas are BOTH most realistic
  for the time budget AND strongest on the novelty angle, and why.

## Constraints

- Always search before listing datasets/tools/papers — don't rely on
  memory for availability or recency, and use the search to actively
  check what's already overdone in the space.
- Never suggest an idea requiring custom-labeling a dataset from scratch
  unless labeling volume is small (<200 samples).
- Never pad a novelty tag with something vague — name the specific
  angle concretely.
- If the TASK is extremely broad, still generate the full spread across
  sub-themes rather than asking the user to narrow it first.
