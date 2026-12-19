# mir — using the openmirlab toolbox

User-facing capability map for openmirlab's publicly available packages. This file is a
ROUTER and a CACHE: it maps "what you want to do with audio/music" to the
right package, but ground truth lives in each repo's own README — read those
at answer time, never answer from this file alone. Entries reflect the state
at the last-verified date below; treat older claims as hints to re-check.

Last verified: 2026-09-15 for madmom-infer's internal v0.3.0 tag; the pcunwa
RoFormer inventory was refreshed 2026-07-31, and other package publish status
remains from the 2026-07-15 README/CLAUDE.md sweep. pytimestretch's public-source
entry was updated for `time_scrub` on 2026-09-25; it has no PyPI release.
pyqmdsp was added on 2026-09-28 as a public native DSP package, also without a PyPI release.
demucs-infer's published/API version split was verified on 2026-10-05.
SheetSage's unauthenticated checkpoint URLs were checked on 2026-10-03.
SheetSage2 and the shared transcription API were checked on 2026-10-13; the remote Git integration baseline is `7f90ab3433f3934926b6c5c9eab81206aa9faf6e`.
FineLAP, MS-CLAP 2023, and TP-CLAP GitHub inference packages were checked on 2026-11-13; none has a PyPI release yet. Their research accuracy and downstream adoption are separate decisions.
WSTAG's small-checkpoint inference package was published on GitHub and its source installation and offline CPU inference were checked on 2026-11-13; it has no PyPI release.
EfficientAT mn04/mn10 and PANNs CNN14 public source installs and inference APIs were checked against their package READMEs on 2026-11-13; neither has a PyPI release.
FIGMA's public source install, 10-second 24 kHz audio input, 512-dimensional
audio/text embeddings and CC BY-NC 4.0 checkpoint were checked on 2026-11-14.
FIGMA has no PyPI release and has no OpenMIRLab checkpoint mirror.

## Capability map

The Python map lists public GitHub installations. The browser map also includes DDC's optional sanitized source archive. Historical PyPI versions receive no further updates. A separate set of research/derivative
packages exists but stays private for now (no license clearance to
redistribute, or a pending user call) — those aren't listed, since pointing
someone at a repo they can't reach isn't a real recommendation.

| You want to… | Package | Install | Notes |
|---|---|---|---|
| Stretch duration, shift pitch, or warp audio to frame markers | `pytimestretch` | uv source install or Actions wheel; follow its README | Public GitHub source install. GPL-2.0-only combined distribution; `time_stretch`/`pitch_shift` default to Rubber Band, while `time_warp` defaults to Bungee Basic for measured marker placement. NumPy frame-major arrays; `duration_ratio` is output/input. Output frame counts are exact. Explicit `backend="rubberband"` or `"signalsmith"` on `time_warp` retains their sound and broader options, with approximate transient placement at abrupt ratio changes. No inference lifecycle or weights. |
| Align audio to abrupt frame markers, or hold/reverse a source playhead | `pytimestretch.time_warp` / `time_scrub` | uv source install or Actions wheel; follow its README | `time_warp` accepts forward `(source_frame, output_frame)` markers and defaults to Bungee; `time_scrub` takes `(output_frame, source_frame)` points and also allows holds/reversals. A measured 4× local warp placed clicks within 2 ms. Bungee is limited to mono/stereo NumPy audio at 8–192 kHz and ±24 semitones, with no formant preservation or balanced quality preset. Dense transients and stationary grains have documented artifacts. GPL-2.0-only combined distribution. |
| Make long, smeared spectral textures or compress with PaulStretch's sound | `pytimestretch.extreme_stretch` | uv source install or Actions wheel; follow its README | Direct libpaulstretch binding, separate from the precise backends. Mono/stereo NumPy audio needs at least 81,920 frames; `duration_ratio >= 1e-5` is passed through unchanged, and values below 1 shorten audio. Output length is approximate and spectral phase changes across calls. Combined distribution is GPL-2.0-only. |
| Direct non-neural beat/onset/downbeat, spectral/tonal analysis, segmentation and DSP primitives | `pyqmdsp` | uv recursive source checkout or matching Actions wheel; follow its [README](https://github.com/openmirlab/pyqmdsp) | GPL-2.0-or-later; nanobind + bundled qm-dsp, no Vamp SDK/host/plugin or model weights. `beats(audio, sample_rate)` returns NumPy beat times and tempo; lower-level algorithms live in `rhythm`, `spectral`, `utilities`, `statistics`. Beats need roughly 7.45 seconds of active context. Downbeats/onsets retain upstream accuracy limitations; API availability is not a quality ranking. Source builds require C/C++17. |
| Analyze song structure (tempo/BPM, beats, downbeats, segments like verse/chorus) | `all-in-one-infer` | `pip install git+https://github.com/openmirlab/all-in-one-infer.git` | Includes built-in source separation (demucs-infer) and beat tracking (madmom-infer); `AllInOneSession` reuses Harmonix plus a lazy session-owned HTDemucs separator for mixed input, while `analyze()` remains the lazy one-shot API and direct stems input never loads Demucs |
| Beat/downbeat/onset DSP primitives (modernized madmom) | `madmom-infer` | `pip install git+https://github.com/openmirlab/madmom-infer.git` | The PyPI release is frozen at 0.2.0. Git tag `v0.3.0` provides newer APIs; install `"madmom-infer[numba] @ git+https://github.com/openmirlab/madmom-infer@v0.3.0"` for exact compiled Viterbi, or add `[torch]` for the optional neural frontend. Use `MadmomAnalyzer` for reusable lifecycle; checkpoint metadata is package-owned. |
| Separate a song into music, vocal/instrumental, cinematic, or drum-kit stems | `demucs-infer` | `pip install git+https://github.com/openmirlab/demucs-infer.git` for the current API, including `DemucsSession` | The Git source adds a reusable lifecycle, package-owned checkpoint metadata, and UVR, CDX23, MSST, and DrumSep recipes; historical PyPI v4.2.2 lacks these APIs. |
| Separate a mix into 12 instrument-family stems (drums, bass, vocals, piano, acoustic/electric guitar, wind, pitched percussion, keys, sitar, sfx, strings) | `deformer-infer` | `pip install git+https://github.com/openmirlab/deformer-infer.git` | Meta's DeFormer-S/M. Code and weights are CC BY-NC 4.0 (non-commercial); the weights are gated on Hugging Face, so accept the access form and `hf auth login` first. `DeFormerSession` loads once; the default `exact` profile needs about 5 GB of GPU memory for DeFormer-M with outputs bit-identical to upstream, and `stems=[...]` decodes only the requested stems. For long inputs (DJ mixes, live sets) use `separate_to_files()` or the CLI, which stream stems to disk so host RAM stays flat; `infer()` holds every stem in memory (~0.25 GB per minute). CPU works but is slow. |
| Separate vocals with SOTA community models | `bs-roformer-infer` / `melband-roformer-infer` | `pip install git+https://github.com/openmirlab/bs-roformer-infer.git` · `pip install git+https://github.com/openmirlab/melband-roformer-infer.git` | BS covers 16 direct `pcunwa` checkpoints across standard/Xe, Siamese, HyperACE v1/v2, FNO, Large-Inst, Resurrection, Revive, and Value Residual; MelBand covers 20 direct `pcunwa` checkpoints across Big, Small, Instrumental, Kim FT, and InstVoc Duality families. Read each README for exact names and the unresolved weight-license gate. |
| Separate a mix with an alternative multi-stem / drum-focused model | `mdxnet-infer` | `pip install git+https://github.com/openmirlab/mdxnet-infer.git` | Public GitHub source install. MDX23C TFC-TDF registry: DrumSep, vocals/instrumental, dereverb, 4-stem, and SFX recipes. `MDXNetSession` owns explicit lifecycle and package-local checkpoint metadata; see its README for names and license caveats. |
| Tag audio with compact AudioSet models | `efficientat-infer` | `pip install 'efficientat-infer @ git+https://github.com/openmirlab/efficientat-infer.git'` | Public GitHub source install, no PyPI release. `EfficientATSession` supports mn04/mn10 and returns 527 clip scores with MIDs plus native pooled embeddings. Supply and combine 10-second windows in the caller; scores are uncalibrated. Author checkpoints download after SHA-256 verification; see its README for weight rights. |
| Tag audio with PANNs CNN14 or obtain its native clip embedding | `panns-infer` | `pip install 'panns-infer @ git+https://github.com/openmirlab/panns-infer.git'` | Public GitHub source install, no PyPI release. `PANNsSession` supports the original 32 kHz CNN14 checkpoint, returning 527 clip scores with MIDs and an unnormalized 2,048-dimensional embedding. `load()` explicitly fetches and verifies the official Zenodo checkpoint; see its README for CC BY 4.0 weight terms. This package entry is not an accuracy recommendation. |
| Transcribe music to MIDI (multi-instrument) | `mt3-infer` | `pip install git+https://github.com/openmirlab/mt3-infer.git` | Wraps 3 independent MT3 ports (MR-MT3/MT3-PyTorch/YourMT3) behind one API — see README for which backend fits |
| Transcribe to lead sheet (melody + chords) | `sheetsage-infer` | `pip install git+https://github.com/openmirlab/sheetsage-infer.git` | `SheetSageSession` provides explicit load/infer/release lifecycle; `sheetsage()` remains the lazy one-shot API. As of 2026-10-03, all seven handcrafted-model S3 URLs return 403 and their Hugging Face fallbacks return 401 without credentials; a fresh installation needs separately available, checksum-verified model files to run inference. See the package README for cache location and current access status. |
| Recognize chords (large vocabulary) | `lv-chordia` | `pip install git+https://github.com/openmirlab/lv-chordia.git` | Bundles its own ~28MB weight ensemble in the wheel (documented size-based exception — no separate download step) |
| Locate text-described sounds within audio | `finelap-infer` | `pip install 'finelap-infer[model] @ git+https://github.com/openmirlab/finelap-infer.git'` | `FineLAPSession` uses locally extracted inference model code, maps frame scores to input time, and supports longer files by windows. Its author code came from an MIT-tagged HF snapshot; rights clarification is pending before a PyPI release. Read its README for frontend and output meanings. |
| Locate text-described sounds within audio with small WSTAG | `wstag-infer` | `pip install 'wstag-infer[model] @ git+https://github.com/openmirlab/wstag-infer.git'` | `WSTAGSession` returns nominal 40 ms phrase-score bins and optional caller-thresholded intervals on the input-file clock. It verifies the author's fixed small checkpoint and supports long files through overlapping windows; scores are uncalibrated and are not directly comparable with FineLAP scores. See its [usage guide](https://github.com/openmirlab/wstag-infer/blob/main/docs/usage.zh-TW.md). |
| Embed audio and text with Microsoft CLAP 2023 | `msclap-infer` | `pip install 'msclap-infer @ git+https://github.com/openmirlab/msclap-infer.git'` | `MSClapSession` provides 1024-D embeddings from exact 7 s, 44.1 kHz mono windows. The caller handles slicing and resampling. Author weights are fetched and verified; compare the model on your own retrieval task before adoption. |
| Try prompt-conditioned audio-to-audio retrieval | `tpclap-infer` | `pip install 'tpclap-infer[audio] @ git+https://github.com/openmirlab/tpclap-infer.git'` | `TPClapSession` has separate `nsynth` 4 s and `mtt` 10 s, 16 kHz profiles, plain/conditioned audio and text embeddings. Conditioned queries compare against plain audio candidates. Package parity passed; prompt value on Rytho loops remains pending. `torchaudio` must match Torch. |
| Rank music by fine-grained text descriptions | `figma-infer` | Clone `https://github.com/openmirlab/figma-infer.git`, then `uv pip install -e .` from the checkout | `FigmaSession` encodes exact mono 24 kHz, 10-second audio windows and English text into normalized 512-D vectors. Callers cut long audio, retain offsets and build the search index. The author checkpoint is 3.84 GB and CC BY-NC 4.0; source is MIT. No PyPI release or org-hosted weight fallback. Retrieval quality should be judged on the user's own corpus; vectors are not calibrated probabilities. |
| Rank music genre/subgenre labels | `maest-infer` | `pip install git+https://github.com/openmirlab/maest-infer.git`; use the repository revision for the additive genre task API | Discogs genre affinities, not mood, energy or instrument measurements. The task API supports whole tracks, explicit start/end segments, and curves; see its README. Scores are independent sigmoid activations, not calibrated probabilities. AGPL-3.0 — check license fit |
| Synthesize guitar audio from control signals (DDSP) | `ddsp-guitar-infer` | `pip install git+https://github.com/openmirlab/ddsp-guitar-infer.git` | Public GitHub source install. String-wise DDSP synth |
| Generate audio continuations (research) | `jukebox-infer` | `pip install git+https://github.com/openmirlab/jukebox-infer.git` | `JukeboxSession` provides explicit load/infer/release lifecycle; large checkpoints (~6.2GB) remain lazy and package-owned |

## Browser JavaScript / ONNX routes

Browser route APIs checked against delivery-source JS guides on 2026-12-04.
Final source/artifact pins belong to the corresponding delivery handoff.

For browser tasks, read the linked **JS guide**, select the reviewed source commit
from its model-card/delivery handoff, and copy its runtime modules and notices.
These are source entries, not published npm modules. Python installation does not
install them. The application supplies `onnxruntime-web@1.23.2`, its matching
served runtime/WASM files, and finite mono Float32Array PCM at the stated rate.
Decode/downmix/resample in the host; changing a sample-rate label does not resample.

| Task | Factory and PCM rate | Installation / native result boundary |
| --- | --- | --- |
| Musical key | [`createSKey`](https://github.com/openmirlab/skey-infer/blob/main/js/README.md), 22050 Hz | Public source copy; 24 key probabilities and the package's own key map. Keep its ordinary-music acceptance and synthetic-input limits. |
| Beats and downbeats | [`createBeatThis`](https://github.com/openmirlab/beat-this-infer/blob/main/js/README.md), 22050 Hz | Public source copy; small0/final0. Existing default `postprocessing: 'minimal'` stays; choose `'dbn'` explicitly or override per call. Preserve beat/downbeat logits. |
| Music onsets | [`createDDCOnset`](https://github.com/openmirlab/ddc-onset-infer/blob/main/js/README.md), 44100 Hz | Public Git source copy; the model card's SHA-256-verified source archive remains an alternative. CHALLENGE graph, threshold 0.20; onset salience/times, not beat tracking. |
| AudioSet tags | [`createEfficientAT`](https://github.com/openmirlab/efficientat-infer/blob/main/js/README.md), 32000 Hz | Public source copy; JS mn04 only. Whole-input 527 independent sigmoid scores plus native 384-D embedding; no event times or text-aligned embedding. Padding is explicit; no implicit ten-second windows. |
| Rich chords | [`createLVChordia`](https://github.com/openmirlab/lv-chordia/blob/master/js/README.md), 22050 Hz | Public source copy plus separately installed `wasm-audio-resampler@2.0.0`; run `js/tools/prepare-assets.mjs` per guide. Package owns tuning/CQT, five-model graph and HMM; 301-state submission dictionary. Raw native frame endpoints and rounded public intervals differ; preserve both. Silence/very quiet numerical parity and synthetic impulse tuning remain known limits. |
| Noncommercial key, onsets, basic chords or downbeats | [`createMadmom`](https://github.com/openmirlab/madmom-infer/blob/main/js/README.md), 44100 Hz, at least 6 s | Public source copy; `task: 'key'`, `'onsets'`, `'chords'` or `'downbeats'`. Chords: 25 labels on a 100 ms grid, with native tail endpoints. Downbeats: native eight-model ensemble/DBN. Neural and learned CRF assets are CC BY-NC-SA 4.0; source is separately BSD/MIT. |

The four new artifact families live at
[DDC](https://huggingface.co/openmirlab/ddc-onset-onnx),
[EfficientAT](https://huggingface.co/openmirlab/efficientat-onnx),
[LV-Chordia](https://huggingface.co/openmirlab/lv-chordia-onnx), and
[madmom](https://huggingface.co/openmirlab/madmom-onnx).
Their **source package metadata** owns immutable resolve revisions and hashes;
use factory defaults after installing the reviewed source. Read the model card
for any source-archive pin. A URL override must retain the package's required
hash verification. Keep hashes out of this routing cache.

HF serves downloadable files. The browser executes locally through ORT; this
delivery does not create a hosted HTTP inference endpoint. Model entries own DSP,
post-processing, sessions and integrity checks; consumer adapters only decode audio,
select options and map results. Preserve Python workflows and defaults separately,
including LV's existing bundled-weight exception.

Read each JS guide's cancellation/lifecycle and tested-platform limits. Serialize
analysis/disposal per instance. AbortSignal is cooperative around work; synchronous
DSP and running ORT calls are not preempted. For the four new entries, Chromium/WASM evidence does not imply
Worker, mobile, Safari, Firefox, streaming or arbitrary-chunk equivalence.
For rights, retain DDC's MIT notices; EfficientAT's repository MIT plus the actual
author checkpoint clarification; LV's MIT/ISC notices and separate LGPL Soxr
source/rebuild/replacement route; and madmom's noncommercial weight terms. The
complete stack does not inherit one blanket license from the JS entry.

## SheetSage2 and shared transcription

Install the remote source; both backends are included by default:
`pip install "sheetsage-infer @ git+https://github.com/openmirlab/sheetsage-infer.git@master"`.
Applications should lock the resolved Git commit. Historical PyPI versions do
not provide these APIs. The former `[sheetsage2]` extra is a compatibility alias;
model imports and loading remain lazy.

Read the package's [shared API documentation](https://github.com/openmirlab/sheetsage-infer/blob/master/README.md#shared-transcription-and-song-structure)
for field mapping, task selection and exports. Prefer
`SheetSageTranscriber` for interchangeable V1/V2 results and timed song structure.
The lower-level `SheetSage2Session` returns native ABC/MIDI/annotation dictionaries;
the legacy `SheetSageSession` returns its original LeadSheet tuple.

```python
from sheetsage import SheetSageTranscriber, SheetSage2Options

options = SheetSage2Options(prompts=("timestamp", "structure"))
with SheetSageTranscriber("sheetsage2", options=options,
                         require_structure=True) as model:
    result = model.infer("song.wav")
print(result.structure)
result.to_json("structure.json")
```

Omit the restricted prompts for melody/chords/beats/keys/meters alongside
structure. SheetSage1 has no verse/chorus detector: its structure field is None
with unsupported status; requiring structure raises before model load. Check
`result.statuses` to distinguish unsupported/not-requested/failed from a valid
empty list. Shared times are supplied-audio seconds and note pitch is MIDI.
`result.native` preserves all original capabilities, including V1 LilyPond and
V2 ABC/LAB/tensors. Shared MIDI exports notes by role plus annotation text;
upstream accompaniment remains in native MIDI. Structure-only calls export JSON.
Typed `SheetSage1Options`/`SheetSage2Options` hold backend-specific parameters;
one-shot `transcribe` creates a fresh session each time. See the package README for
cache/offline settings and input types. Real/quiet fixtures, full natural songs and a 315-second
music-plus-silence stitching check establish integration parity, not annotated
transcription or song-structure accuracy.

First load fetches about 2.76 GB of weights plus checksum-verified upstream
code; `cache_dir`/`SHEETSAGE2_CACHE_DIR`, local model/base directories, and
`local_files_only=True` support controlled/offline use. FFmpeg decodes files.
V2 requires Transformers 4.x because 5.19 fails on upstream
BART construction. The weights are labeled CC BY-NC 4.0; upstream source
redistribution terms remain unresolved, so the adapter downloads the upstream
implementation at runtime. Use the existing SheetSage1 instructions for users
using only the original backend; its old checkpoint availability caveat
remains applicable to that backend only.

## Ground rules for helping users

- **Weights normally download at first use:** expect network and cache space
  unless the package documents a bundled-weight exception. `lv-chordia`
  includes its approximately 28 MB ensemble for offline installation. Read
  each package README for acquisition, cache location and weight licensing;
  avoid blanket claims that every package downloads or bundles weights.
- **Independent lifecycle:** the inference packages own their model session,
  cache, checkpoint verification, and release; callers may wrap them in a
  higher-level manager without a shared runtime dependency. Read the package
  README for the exact session class and override parameters.
- **Package-owned checkpoint source:** each package reads its release-pinned
  checkpoint metadata from its own config file. The skills router is guidance,
  not a live checkpoint catalog; verify URLs and digests against the package
  at answer time.
- **License layering**: inspect both package code and any weights.
  pytimestretch's combined distribution is GPL-2.0-only; some model weights carry non-commercial
  licenses. Check the relevant package's README/NOTICE before recommending
  a use with licensing constraints.
- **Pipelines compose**: common chains — separate first, then analyze
  (demucs-infer → all-in-one-infer does this internally); separate → transcribe
  per-stem (demucs-infer → mt3-infer) improves transcription of dense mixes.
- **Version floors matter**: recommend the latest release; known-broken floors
  are listed in the map above.
