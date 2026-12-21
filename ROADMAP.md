# ROADMAP

## Phase 1: Foundation (2022-2023 Season) - COMPLETED
- [x] Symbolic MIDI extraction logic.
- [x] Psytrance & House algorithmic sequencers (TS Unified).
- [x] Vocal isolation and harmonic alignment.
- [x] Advanced harmonic analysis using `music21`.
- [x] Multi-stage audio pipeline (FluidSynth + Pedalboard).
- [x] Automated publishing registry and manifest management.
- [x] Master Pipeline orchestration and Web UI with live monitoring.

## Phase 2: Neural Overhaul (2023-2024 Season) - COMPLETED
- [x] **MusicGen Local Inference Layer**.
- [x] **Automated Prompt Engineering** (Mood & DNA-driven).
- [x] **Psy-Mono Pipeline**: Hybrid algorithmic + neural sound design workflow.
- [x] **REST API for Remote Orchestration**.
- [x] **Automated Streaming Publishing** (YouTube/Soundcloud Sync).

## Phase 3: Content Delivery & Global Scale - ACTIVE (1.18.7 live-verified 2026-12-21: tsc clean, jest 11/11, canary FULL-AUDIO; Edge route sweep still pending — server start needs approval)
- [x] **Audio-reactive music video generation** (FFmpeg/Vectorscope).
- [x] **Neural Mastering Engine** (Matchering/Mel-Roformer).
- [x] **Suno Studio v5.5 / Udio Pro CDP Automation** (Headless Sound Design).
- [x] Real-time "Psy-Hymn" radio streaming engine.
- [x] YouTube/Social Media ingestion pipeline (Automated Shorts/Reels).

## Verification ledger (1.18.7, live 2026-12-21 after shell recovery)
- Route + UI-control inventory: verified by reading (see HANDOFF matrix); per-route console/network results: unknown (server start denied headless approval, no CDP drive).
- Edge CDP list reachable by fetch (verified); Muse.ai tab present, no post made (verified, external-send gate), debate unknown; hymnmania tab absent in observed portion.
- `tsc` EXIT:0 (verified); `jest` 11/11 pass (verified, after jest29 alignment); canary EXIT:0 FULL-AUDIO with VERSION.md at 1.18.7 (verified, after bump-gate fix). Commit/push held: detached HEAD, origin ahead, untracked debris needs Robert's triage.

## Tier 2/3 gap extraction (verified by reading)
- Tier 2: code applied in `public/index.html` (execution verification blocked) — genre→BPM auto-sync with manual override, feedback modal replacing `prompt()`, PAT-`localStorage` trade-off note, empty-manifest radio/tracks copy. Live behavior unknown until CDP drive returns.
- Tier 3 (baseline spike extended, execution verification pending): `src/sequencer/markov_harmony.ts` adds opt-in `MarkovHarmony` (pitch-class transitions trained from hymn melody DNA) + `MusicalStateMachine` (IDLE→ANALYZING→SEQUENCING→NEURAL→RENDERING→PUBLISHED hook); `PsyConfig.markovHook` wires it into `PsyGenerator` only when no styleModel is present (default output unchanged); `PipelineOptions.stateMachine` drives the lifecycle best-effort in `src/pipeline.ts` (undefined by default). Still open: `udioRemix` stub (now explicitly warns instead of silently passing through), direct Suno/Udio API integration (bridge + HeadlessSuno fallback only; needs Robert: credentials/third-party rights).
- Input-truthfulness pass (code applied, execution verification pending): BPM override now flows dashboard → `production.yml` → `--bpm` (previously silently dropped on the GitHub path); POST `/generate` rejects unknown genres and non-numeric BPM with 400s; CLI `src/pipeline.ts` guards `--bpm` NaN (warn + keep default) and rejects unknown `--genre` (exit 1). Live dispatch + validation behavior unknown until shell/CDP legs recover.
- Tier-1 BPM range truthfulness (code applied 2026-12-21, verification blocked): POST `/generate` now 400s on `bpm` outside 80-180 (matches the documented range; was silently accepted); CLI `--bpm` warns + keeps default on out-of-range. [verified] by reading both files; [unknown] live 400/202 responses until shell recovers. No version bump.
- Shell-free inventory 2026-12-21: [verified] IDEAS.md triage (Markov/state-machine baseline present, direct Suno/Udio API still open), full route/control manifest by reading (`server.ts` + `radio_server.ts` + dashboard + `production.yml` bpm passthrough), CDP list 200 OK with Muse tab present and no hymnmania tab (no navigation/post); [verified] `:3000/status` refused (server down); [unknown] live checks; [blocked] shell-gated legs.
- Tier-1 tuning-flag truthfulness (code applied 2026-12-21, verification blocked): CLI `--density`/`--octaves`/`--variant` now warn + keep defaults on out-of-range/unknown (were silently accepted); matches dashboard ranges/selects and `--bpm` pattern. [verified] by reading `src/pipeline.ts:364-387`; [unknown] live CLI probes until shell recovers. No version bump.
