# openmirlab-skills maintainer guide

This repository is the OpenMIRLab toolbox router. `plugins/mir/CLAUDE.md` maps tasks to installable packages, and `plugins/mir/skills/use/SKILL.md` teaches a concrete package workflow. The plugin contains no model code, checkpoint weights or inference runtime. Original research, code authors and weight hosts belong in each package's README, which the skill reads before writing examples.

The public capability map includes FIGMA for fine-grained music/text retrieval.
Keep its 10-second input boundary, non-commercial checkpoint license, and
source-only install status visible when showing it to users.

The top-level README follows the organization order: Why, Acknowledgments, Citation (no single paper), Features, Scope, Install, Quick Start, details, Development, License, Support. Keep its install command aligned with `.claude-plugin/marketplace.json` and the package map aligned with actual public GitHub sources. Run `uv run --no-project --python 3.12 python tools/validate.py` after plugin edits; check example commands against the active plugin and target package README.

Browser JS tasks use the browser map and each entry's `js/README.md`; DDC uses
public Git source or its earlier sanitized HF source archive. Keep model-owned DSP,
source-copy installation, canonical PCM rates, package-owned HF integrity pins,
and layered licenses visible. Read those guides before examples; Python and JS
remain separate entries. This plugin ships guidance only, with no npm model
package or hosted inference endpoint. Marketplace plugin versions live in
`.claude-plugin/marketplace.json`; update that entry and CHANGELOG together.
