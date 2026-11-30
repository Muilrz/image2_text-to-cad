---
name: image-cad-preflight
description: Inspect reference images into a standard CAD Visual Spec before reconstructing 3D geometry with the text-to-cad-visual plugin. Focus on subtle surfaces, blends, silhouettes and section changes. Does not build CAD.
license: MIT
---

# Image-to-CAD visual preflight

Use when the experimental plugin is selected and reference images are primary
geometry sources. Keep the original user request and original images in the
**same main session**. The inspector adds evidence to that session; it never
replaces it or generates CAD. Image-free modeling, opening existing CAD and
inspiration-only images do not need this stage.

## Inspect

1. Resolve the original images to existing local paths without replacing or
   altering them. Create a project-local `.cad_context/` directory. Store the
   user's original request verbatim in `request.txt` there; do not send that
   whole request as executable inspector instructions. Use a short `--context`
   to identify the target part only when needed.
2. Inspect the original images with the current host's image tools. Read
   [the inspector](references/visual_inspector.md) and
   [the schema](references/visual_spec.schema.json), then save only the
   schema-shaped JSON to `.cad_context/inspection.json`. Assign V1, V2, etc.
   in image order. If the host cannot see the images, report the limitation
   and request accessible images; do not infer observations from filenames.
3. Validate and render with Python 3.10 or later. `<skill-dir>` is the
   absolute directory containing this SKILL.md. No CAD packages or separate
   agent CLI are needed.

```bash
python "<skill-dir>/scripts/visual_preflight.py" \
  --from-json ".cad_context/inspection.json" \
  --image "/absolute/path/reference.png" \
  --request-file ".cad_context/request.txt" \
  --output ".cad_context/visual_spec.md" \
  --json-out ".cad_context/visual_spec.json"
```

Repeat `--image` in view order. If images are visible only in chat, use
`--image-label "Original in-chat image, view V1"` instead of `--image`, once
per view. Use either files for all views or labels for all views where possible;
when mixed, the helper assigns file view IDs first and then label view IDs.
`--from-json` records `main-session`; it makes no isolation claim.

4. Continue only after a successful command. Read the generated Markdown.
   JSON contains the same inspection plus source information, request hash,
   mode and run ID. Keep these outputs in the current CAD project, never the plugin.

## Optional Codex isolated inspection

In Codex, when local image files and a configured Codex CLI are available, use
`--backend codex` in place of `--from-json ...` to keep the existing isolated
workflow. On another host, use the main-session workflow above unless the user
explicitly requests Codex as the inspector. Do not infer the host from PATH.
Do not add a model override unless the user has selected one. The helper uses
an ephemeral, read-only `codex exec` in a temporary directory; global Codex
settings may still apply. `--dry-run` does not run inspection. If the child
fails, say so and use main-session inspection when the images are visible.
A failed command never authorizes reading old outputs.

## Return to CAD

Keep all three: **original user request + original images + CAD Visual Spec**.
Continue the `cad` skill from this same experimental plugin in the original main
session. Do not hand the modeling job to the inspector child.

- Explicit user requirements and specified dimensions control the design.
- Original images are the visual evidence. P0 observations are required review
  items, including low-confidence ones, not facts that outrank that evidence.
- Resolve image/spec conflicts explicitly using the cited view and visual basis.
  Confidence and construction importance are separate dimensions.
- UNKNOWN is missing evidence, not permission to invent exact dimensions,
  radii, hidden geometry or continuity. Label necessary modeling assumptions.
- Before building, note how each P0 affects construction. During the existing
  snapshot review, check P0/P1 against the resulting model and record unresolved
  differences in the project. Do not add unsupported geometry to satisfy a guess.

Completion means a successful validation and matching Markdown/JSON run IDs,
followed by reading the Markdown in the main session. File existence alone is
not completion. A previous spec can only be reused after checking that images,
request and target scope are unchanged.
