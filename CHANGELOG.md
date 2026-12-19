# Changelog

## Unreleased — 2026-12-18

- Route 12-stem separation to the public `deformer-infer` package (Meta DeFormer-S/M),
  with its non-commercial, gated-weight licence note and memory profile.
- Point long deformer-infer inputs to `separate_to_files()` / the CLI, which stream stems
  to disk with flat host RAM.

## 0.2.1 — 2026-12-04

- Route DDC to its newly public GitHub source and installation guide; keep its
  earlier pinned HF source archive as an alternative. Runtime/model pins are unchanged.

## 0.2.0 — 2026-12-04

- Add source-copy browser ONNX routes for DDC onset, EfficientAT mn04,
  LV-Chordia and madmom, alongside the existing S-KEY and Beat This! entries.
- Teach platform-specific installation, model-owned DSP, immutable HF asset
  metadata, canonical PCM, cancellation boundaries and layered weight licenses.
- Preserve Python installs/defaults and LV's bundled-weight exception; no npm
  model publication or hosted inference endpoint is introduced.

## Unreleased — 2026-11-14

- Route fine-grained music/text retrieval to the public `figma-infer` source
  package, with its input, checkpoint-license and install limits.
